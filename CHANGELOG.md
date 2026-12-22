# Changelog

## 0.1.0-rc.1 (unreleased)

First release candidate.

### Requirements
- plane-enterprise chart 4.1.0 or later. The defaults are chart 4.1.0 and Plane v4.2.0.
- Plane AI needs a Plane release that supports GCS storage. This version of the module refuses
  `enable_components.pi` at plan until that release is out.

### Known issues
- On GCS, copying a work item or page copies none of its files on Plane v4.2.1 and earlier (see README, "Known
  Plane issues").

### Features
- `deployment_mode = "gke"`: an empty GCP project to a running Plane Commercial in one apply. The module enables the
  project APIs it needs (`enable_apis`).
- Network: a VPC with one subnet and GKE's pods and services ranges, Cloud Router and Cloud NAT, private services
  access and flow logs; all ranges configurable (`network`).
- GKE Standard: regional, private nodes, Workload Identity, Dataplane V2, shielded nodes, release channel and
  maintenance window, one node pool with the cluster autoscaler (3 zones × 1–2 `n2d-standard-4`).
- Cloud SQL for PostgreSQL 15: regional HA, private IP, TLS required, backups and point-in-time recovery, a final
  backup on delete kept 30 days, deletion protection, databases `plane` and `plane_pi`.
- `postgres.password_version`: raise it to rotate the Cloud SQL password on the next apply, with a short, planned
  interruption.
- Memorystore for Redis 7.2: STANDARD_HA, AUTH, TLS always on, daily RDB snapshots (`redis.persistence`).
- RabbitMQ and OpenSearch run in the cluster from the chart, on `standard-rwo` persistent disks, with generated
  credentials in Secret Manager synced by External Secrets. OpenSearch can be turned off (`opensearch.enabled`).
- A GCS uploads bucket (uniform access, public access prevention, versioning, CORS for your domain), reached keyless
  through GKE Workload Identity; `use_storage_proxy` sends attachments through Plane's api instead of signed URLs.
- Secret Manager secrets with regional replication; generated values never pass through Terraform variables.
- In-cluster add-ons: External Secrets and Reloader; in path A also Traefik (chart 42.4.0, Traefik v3.7.18) and, with
  Let's Encrypt, cert-manager.
- Two edge paths (`ingress.mode`): **automated** (path A) installs Traefik behind a passthrough network load balancer
  on a reserved static IP (external, or internal with `ingress.scheme = "internal"`), Plane's routes and the
  certificates, from Let's Encrypt over HTTP-01 (`acme_email`) or your own from Secret Manager
  (`ingress.tls_certificate_secret`); **none** (path B, default) leaves the ingress to you.
- `ingress.allowed_cidrs` limits who reaches Plane in path A; path A's Traefik drops client-sent
  `CF-Connecting-IP` and `True-Client-IP` headers, and the api trusts forwarded client IPs only from the pods range.
- No DNS changes: the `dns_records` output lists the records to create.
- Email service on by default, on its own passthrough load balancer on a reserved static IP (ports 25/465/587), with
  the sender's IP preserved, receiving mail for `intake.<domain>`; certificate from Secret Manager
  (`email.certificate_secret`) or self-signed.
- Plane AI (pi), off by default (`enable_components.pi`): chat on a vendor key (`openai`, the default, `anthropic`,
  `xai`, `baseten` or `meta`) or `custom`, your own model on an OpenAI-compatible API; semantic search with Cohere
  embeddings. Keys come from Secret Manager, never through Terraform.
- The search indexes' dimension follows `pi.api_keys.embedding_model`, with Plane AI on or off.
- `terraform plan` stops with a clear error when `gke-gcloud-auth-plugin` isn't on `PATH`.
- `plane_helm_values` output: the chart values the module generates (YAML, no secret values).
- `examples/complete`: `terraform.tfvars` is the one place to configure everything; the example declares every module
  input under the same name.
