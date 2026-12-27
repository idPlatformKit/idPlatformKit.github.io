---
title: Run it on GCP
description: The same IdPlatformKit platform on one GKE cluster, created and destroyed on demand with OpenTofu and Argo CD. Cloud SQL, Cloud KMS, Let's Encrypt, workload identity. About €0.18 an hour, measured.
---

The platform that runs on kind also runs on Google Cloud, on one GKE cluster created when you need it and destroyed afterwards. Teams keep the same APIs (`Tenant`, `PostgresDatabase`, `App`), the same portal templates and the same instances repository: only what backs them changes.

```sh
export IDPK_ENV=.idpk-gcp.env
make cloud-foundation   # once: DNS zone, OpenBao's KMS key, budget alert
make cloud-up           # GKE, Cloud SQL, entry point (10 minutes)
make cloud-gitops       # Argo CD, then the platform (15 minutes)
make cloud-down         # destroys all of it (10 minutes)
```

The demo installation runs this way at `https://portal.demo.idpk.xyz`, when it's up.

## Local and cloud, side by side

| | On kind | On GKE |
|---|---|---|
| Cluster | `make up` | a zonal GKE cluster on two spot nodes, created by OpenTofu |
| Postgres | a dev server in the cluster | one shared Cloud SQL instance, under the same in-cluster name |
| OpenBao's seal | a key in a Secret | Cloud KMS: the key never leaves it |
| Certificates | a local CA your laptop trusts | Let's Encrypt, one wildcard certificate (DNS-01) |
| Entry point | NodePort on a fixed ClusterIP | a load balancer on a static IP, one wildcard DNS record |
| Cloud credentials | none | workload identity: no key file anywhere |

Everything else is the same Git: the same compositions, the same Argo CD bootstrap with `profile: gcp`, the same SOPS-encrypted installation secrets. Crossplane can't create the cluster it runs on, so the cluster, Cloud SQL and the DNS entry point are OpenTofu. Kept apart from them, a small foundation outlives every `cloud-down`: the DNS zone, which the registrar points at once, and the KMS key, which Cloud KMS never deletes.

## What an hour costs

Measured from the billing report, for a day with two runs, 3 h 44 min of environment in total:

| Service | Cost |
|---|---|
| Compute Engine (spot nodes, disks) | €0.56 |
| Networking (load balancer, static IP) | €0.07 |
| Cloud SQL (`db-f1-micro`) | €0.04 |
| Cloud DNS, Cloud KMS | €0.01 |
| Kubernetes Engine | €0.00: the €0.34 management fee is covered by GKE's free tier |
| **Total** | **€0.67, about €0.18 an hour** |

Nothing runs by default. While the cluster is down, the foundation costs cents a month, and a budget alert watches the project.

## What the first install got wrong

Each of these failed on the first GKE install, and is fixed:

- **OpenBao 2.7 no longer ships its cloud KMS seals.** `unknown wrapper: gcpckms`: they are plugins now, which the configuration declares and OpenBao downloads at start.
- **Argo CD excludes EndpointSlices by default.** The first way of giving Cloud SQL the local server's name was a Service with a hand-written EndpointSlice, which Argo CD never applied: `connection refused`. A private DNS name and an `ExternalName` Service replaced it.
- **Cloud SQL's `postgres` isn't a superuser.** Postgres 16+ wouldn't let it create a database owned by another role. A setting meant to fix that had no effect on Cloud SQL; now each database's role is granted to the admin, in both profiles.
- **Let's Encrypt's staging, to save production's quota, broke sign-in.** OpenBao reaches Dex over HTTPS and doesn't trust staging: its OIDC sign-in was left half configured. Production certificates only now.

## Not there yet

- Nothing destroys a cluster you forgot: run `make cloud-down`, the budget alert is the safety net.
- On kind, people use kubectl as themselves through Dex, and CI through GitHub Actions OIDC. GKE configures its API server's authentication its own way, which isn't wired up yet: on GKE, kubectl is the cluster owner's Google account for now.
- Cloud SQL has no backups, and OpenBao is one replica. A demo, not production.

Reference: [`cloud/gcp/README.md`](https://github.com/idPlatformKit/Orchestrator/blob/main/cloud/gcp/README.md).
