# Documentation index (homelab-platform)

This public repository holds sanitized, reusable bases. Names, domains and
addresses in it are examples. The live deployment (private repository
homelab-iac, not public) pins these bases by commit and holds the site-specific
architecture, flows, runbooks with VERIFIED/UNCONFIRMED status, and open items.

| Document | What it covers |
|---|---|
| [Reference architecture](architecture.md) | Three-host layout, ingress, GPU placement, bases vs overlays, observability and backups, limits |
| [Public bases and private overlays](private-overlays.md) | How a private overlay pins and patches these bases |
| [Architecture decisions](architecture-decisions.md) | ADR log (original choices) |
| [Deployment flow](deployment-flow.md) | How a Git change reaches the cluster |
| [Application state and recovery](operations/application-state-recovery.md) | What each app needs restored together |
| [Emby operations](operations/emby.md) | Playback and transcode diagnostics |
| [Publication checklist](operations/publication.md) | Before publishing changes |
| [Backups](../cluster/infrastructure/backups/README.md) | Backup CronJobs, NAS preparation |
| [Observability base](../argocd/observability/README.md) | kube-prometheus-stack registration |
| [Setup toolkit](../bootstrap/README.md) | bootstrap.sh |
| [Case studies](case-studies/), [incidents](incidents/) | Dated records |
| [Archive](archive/) | Superseded documents, each with a dated HISTORICAL header |

App-specific notes live beside each base in `cluster/apps/<app>/`.
