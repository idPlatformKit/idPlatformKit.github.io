---
title: Roadmap
description: What IdPlatformKit does today and the milestones ahead, from app services and a cloud target to multi-cluster and AI platform services.
---

Each milestone is a [`roadmap` issue](https://github.com/idPlatformKit/Orchestrator/issues?q=is%3Aissue%20label%3Aroadmap) in the Orchestrator repository, or in the [portal](https://github.com/idPlatformKit/portal/issues?q=is%3Aissue%20label%3Aroadmap) for the portal's own work. A milestone is marked done only once it's implemented and tested end to end.

## Done

- **GitOps and the first golden path.** Argo CD installs the platform from Git (app of apps), claims live in a separate repository validated in CI, the portal's New Tenant template opens the pull request, and each tenant's resources are visible in the portal.
- **Secrets and databases.** Tenant secrets delivered as Kubernetes `Secret`s by External Secrets Operator, the New Postgres database template, and per-tenant database names on the shared server.
- **HTTPS on kind** ([#27](https://github.com/idPlatformKit/Orchestrator/issues/27)). Gateway API with Envoy Gateway, cert-manager and a local CA, `https://<name>.127.0.0.1.nip.io` for the platform's UIs.
- **Install on your own GitHub org** ([#45](https://github.com/idPlatformKit/Orchestrator/issues/45)). `make setup` and `make up`, with the portal running in the cluster. Verified end to end on a second org.
- **Single sign-on with Dex** ([#28](https://github.com/idPlatformKit/Orchestrator/issues/28)). GitHub teams of the installation's org as groups for kubectl, Argo CD and OpenBao. See [Single sign-on](/architecture/sso/).
- **Dedicated identities** ([#29](https://github.com/idPlatformKit/Orchestrator/issues/29)). Read-only, expiring identities for the portal, agents and CI (GitHub Actions OIDC, no stored kubeconfig), and an audited, one-hour break-glass. See [Who can do what](/architecture/access/).
- **The portal, made our own** ([portal#6](https://github.com/idPlatformKit/portal/issues/6), [portal#7](https://github.com/idPlatformKit/portal/issues/7)). The IdPlatformKit theme and logo, light and dark, and an admin page for `platform-admins`: the installation, the tools and how to sign in to each, and every Argo CD Application's health and sync status.
- **Guardrails** ([#8](https://github.com/idPlatformKit/Orchestrator/issues/8)). Pod Security Admission on every tenant namespace, and Kyverno policies: resource requests and limits, an owner label on every pod.
- **Environments** ([#63](https://github.com/idPlatformKit/Orchestrator/issues/63)). Each tenant gets a staging and a prod namespace with their own rules: the team edits staging and only reads prod, prod runs images by digest and at least two replicas, and each environment reads only its own secrets.
- **A configurable domain** ([#71](https://github.com/idPlatformKit/Orchestrator/issues/71)). The installation's domain, not `127.0.0.1.nip.io`, everywhere: platform services, apps, the portal's links. The first step towards a cloud target.
- **OpenBao without a root token** ([#79](https://github.com/idPlatformKit/Orchestrator/issues/79)). OpenBao initializes itself and revokes its root token, unseals itself, and keeps its data across a restart. Crossplane signs in with its ServiceAccount, under a policy kept in Git.
- **The installation's secrets in Git, encrypted** ([#81](https://github.com/idPlatformKit/Orchestrator/issues/81)). OAuth Apps and platform credentials SOPS-encrypted in the installation's instances repository, decrypted in the cluster. One age key to keep, instead of a laptop's configuration.

## In progress

- **The "new app" golden path** ([#24](https://github.com/idPlatformKit/Orchestrator/issues/24)). An app's `app.yaml` is the spec of an `App`: its components (HTTPS services, workers, scheduled tasks), its Postgres database and a migration that must succeed before a new version rolls out. The portal's New app template creates the repository; its CI deploys to staging, then promotes the same image to prod. [`idpk dev`](https://github.com/idPlatformKit/idpk) runs the app locally with the same environment. Next: skeletons in other languages.
- **A cloud target** ([#38](https://github.com/idPlatformKit/Orchestrator/issues/38)). The same platform APIs on one GKE cluster, created and destroyed on demand: Cloud SQL behind the same `PostgresDatabase` API, OpenBao unsealed by Cloud KMS, Let's Encrypt, workload identity, a real domain. It runs end to end, for about €0.18 an hour ([Run it on GCP](/start/run-on-gcp/)). Still to do: destroying a forgotten cluster automatically, and kubectl as yourself on GKE.

## Next

- **App services** ([#56](https://github.com/idPlatformKit/Orchestrator/issues/56)): one pattern for services the platform provides, then a cache ([#57](https://github.com/idPlatformKit/Orchestrator/issues/57)), message queues ([#58](https://github.com/idPlatformKit/Orchestrator/issues/58)), event streaming ([#59](https://github.com/idPlatformKit/Orchestrator/issues/59)), a document database ([#60](https://github.com/idPlatformKit/Orchestrator/issues/60)), object storage ([#61](https://github.com/idPlatformKit/Orchestrator/issues/61)), search ([#62](https://github.com/idPlatformKit/Orchestrator/issues/62)) and vector search with pgvector ([#41](https://github.com/idPlatformKit/Orchestrator/issues/41)).
- **Observability**: a Grafana dashboard per tenant ([#25](https://github.com/idPlatformKit/Orchestrator/issues/25)).
- **The portal reads the org as a GitHub App** instead of the installer's personal token ([portal#19](https://github.com/idPlatformKit/portal/issues/19)).
- **Day-2 operations**: update and delete tenants and databases from the portal, tenant tiers ([#30](https://github.com/idPlatformKit/Orchestrator/issues/30)), and governance on the claims repository ([#31](https://github.com/idPlatformKit/Orchestrator/issues/31)).
- **The composition library as a product**: render tests, packaging and versioned APIs ([#32](https://github.com/idPlatformKit/Orchestrator/issues/32)).

## Later

- **Developer experience**: pull request previews, a fast inner loop against the cluster ([#33](https://github.com/idPlatformKit/Orchestrator/issues/33)).
- **Agentic development**: the platform's golden paths exposed to AI agents over MCP, and agent sandboxes ([#34](https://github.com/idPlatformKit/Orchestrator/issues/34)).
- **Tenancy tiers and multi-cluster**: shared namespace, virtual cluster or dedicated cluster ([#35](https://github.com/idPlatformKit/Orchestrator/issues/35)), regions and placement with Cluster API ([#36](https://github.com/idPlatformKit/Orchestrator/issues/36)).
- **Prod-like services**: highly available OpenBao, CloudNativePG, backups, a self-managed Argo CD ([#37](https://github.com/idPlatformKit/Orchestrator/issues/37)).
- **AI platform services**: LLM access per tenant through an AI gateway ([#39](https://github.com/idPlatformKit/Orchestrator/issues/39)), GPU sharing ([#40](https://github.com/idPlatformKit/Orchestrator/issues/40)).
- **GitLab** as an alternative Git provider ([#46](https://github.com/idPlatformKit/Orchestrator/issues/46)).

## Known issues

- Deleting a namespace that still holds managed resources can hang ([#14](https://github.com/idPlatformKit/Orchestrator/issues/14)). Databases are kept by default when deleted, which avoids it; delete them before their tenant.
- provider-vault occasionally re-creates an OpenBao mount that already exists ([#16](https://github.com/idPlatformKit/Orchestrator/issues/16)).
