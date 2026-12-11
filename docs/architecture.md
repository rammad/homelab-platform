# Reference architecture

How the bases in this repository are deployed, described generically. Names and
addresses here are **examples** (`example.com`, TEST-NET `192.0.2.0/24`,
`host-a`/`host-b`/`host-c`); the live values, IP plan, runbooks and open items
are in the private deployment repository (homelab-iac, not public). Updated
2026-12-10, when the deployment moved from two bare-metal nodes to three
Proxmox hosts. Index: [docs/README.md](README.md).

## Layers

```mermaid
flowchart TB
    subgraph hosts["three hypervisor hosts = three failure domains"]
        subgraph a["host-a (zone a)"]
            cpa["control plane + etcd"]
            wa["general worker"]
        end
        subgraph b["host-b (zone b)"]
            cpb["control plane + etcd"]
            gpua["GPU worker (streaming GPU)"]
            wb["general workers"]
        end
        subgraph c["host-c (zone c)"]
            cpc["control plane + etcd"]
            gpub["GPU worker (batch transcode GPU)"]
        end
    end
    nas[("NAS: NFS for all app state and backups")]
    vip(("ingress VIP 192.0.2.235<br/>MetalLB L2"))
    vip -.- cpa & cpb & cpc
    hosts --- nas
```

- **Hosts:** three standalone Proxmox VE hosts, no shared storage, no hypervisor
  HA. Each host is labelled as a zone on its nodes
  (`topology.kubernetes.io/zone`), so replicas can spread one per machine.
- **Kubernetes:** k3s with embedded etcd, three servers (one per host, so any one
  host can fail with quorum intact), tainted
  `node-role.kubernetes.io/control-plane=true:NoSchedule`. Workers are VMs
  created with Terraform and joined with Ansible.
- **Storage:** static NFS PersistentVolumes on a NAS for every application (see
  [ADR-001](architecture-decisions.md)); the k3s local-path provisioner only for
  monitoring data. The NAS is a single point of failure for stateful apps.

## Ingress

```mermaid
flowchart LR
    client --> dns[Public DNS<br/>cloudflare-ddns] --> nat[Router NAT 80/443] --> vip((VIP))
    vip --> tr[Traefik on the announcing node<br/>externalTrafficPolicy Local] --> app[App Service]
```

- **MetalLB** in L2 mode announces one address for a dedicated Traefik
  LoadBalancer Service (`loadBalancerClass` so k3s ServiceLB leaves it alone).
  The L2Advertisement selects nodes **by label** (control-plane + zone), and a
  node only announces while it has a Ready Traefik pod.
- **Traefik** runs one replica per zone on the control planes
  (`topologySpreadConstraints` on the zone label plus hostname anti-affinity).
  `externalTrafficPolicy: Local` preserves client source IPs; a `preStop` sleep
  lets the VIP move before a terminating Traefik pod stops serving.
- Public routes and TLS (cert-manager) live beside each app in
  `cluster/apps/<app>/`; shared Traefik settings in `cluster/infrastructure/traefik/`.

## GPU placement

Two Intel Arc GPUs, each passed through to its own VM, labelled
`hardware/gpu=<model>` and tainted `dedicated=transcode:NoSchedule`:

| Workload | Placement rule |
|---|---|
| Emby (streaming) | Required: either GPU label; preferred: the streaming GPU. A running fallback pod does not move back by itself, so an alert flags it. |
| Tdarr node (batch transcode) | Required: the batch GPU only; it waits (Pending) rather than competing with playback. An opt-in overlay patch allows the streaming GPU in an emergency. |

Emby's transcode scratch is a hostPath (type `Directory`) on a dedicated local
disk on every GPU node it may run on; alerts fire when that mount is missing.
The bases here use placeholder selectors (`hardware/gpu: intel`,
`kubernetes.io/hostname: control-plane`); overlays patch the site values.

## GitOps: bases and overlays

```mermaid
flowchart LR
    pub["homelab-platform (public)<br/>bases + docs"] -->|"pinned full commit SHA"| priv["private overlays<br/>domains, NFS paths, placement"]
    priv --> argo[Argo CD] --> cluster[k3s]
```

- This repository holds reusable bases. The private repository holds one
  Kustomize overlay per Argo CD Application; each loads a base from here **at a
  pinned commit** and patches site settings ([private overlays](private-overlays.md)).
  A commit here changes nothing until an overlay's pin moves.
- Secrets are created by hand in the cluster and never committed. Infrastructure
  outside Argo (Terraform, k3s config, NAS exports, router) is documented in the
  private repository.

## Observability and backups

- kube-prometheus-stack (base: [argocd/observability](../argocd/observability/README.md))
  with Alertmanager → Discord; kube-state-metrics exports node labels so alerts
  select GPU nodes by label, not hostname.
- Nightly backup CronJobs ([backups README](../cluster/infrastructure/backups/README.md))
  write database dumps and the newest scheduled etcd snapshot to a dedicated NAS
  dataset; they run only on nodes labelled for the NAS export allowlist. There is
  no off-site copy in the reference deployment.

## What this does not give you

- Application high availability: most apps are single-replica with NFS state;
  losing the host that runs them means an outage until they reschedule (if
  capacity elsewhere allows) or the host returns.
- Storage redundancy beyond the NAS itself.
- Tested failover: host-loss drills and restore drills are still open in the
  reference deployment.
