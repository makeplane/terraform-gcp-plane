# Architecture

What the module creates, its defaults, and how search, email, the cache and file storage work.

## What it creates

| Layer | Resources | Defaults |
|---|---|---|
| Project | Enables the APIs the module needs (Compute, GKE, Service Networking, Cloud SQL Admin, Memorystore, Secret Manager, IAM, Cloud Storage); left on at destroy | `enable_apis = true` |
| Network | VPC, one subnet with GKE's pods and services ranges, Cloud Router + Cloud NAT, private services access (Cloud SQL, Memorystore), flow logs | All ranges in 10.60.0.0/15; no firewall rules of its own (GKE creates what it needs) |
| Cluster | GKE Standard, regional, private nodes, Workload Identity, Dataplane V2, shielded nodes, release channel, maintenance window; one node pool with the cluster autoscaler; a node service account with `roles/container.defaultNodeServiceAccount` only | REGULAR channel, `n2d-standard-4`, 3 zones × 1–2 nodes, 50 GB pd-balanced |
| PostgreSQL | Cloud SQL for PostgreSQL, databases `plane` and `plane_pi`, user `plane` | 15, `db-custom-2-8192`, regional HA, 100 GB SSD (autoresize), private IP only, TLS required, backups 14 + PITR, final backup on delete (30 days), deletion protection |
| Cache | Memorystore for Redis | 7.2, STANDARD_HA, 4 GB, AUTH, TLS (port 6378), daily RDB snapshots (`redis.persistence`) |
| Queue | RabbitMQ, run in the cluster by the chart (GCP has no managed RabbitMQ) | One node, 10 GiB `standard-rwo` disk (size set at install, `rabbitmq.volume_size_gb`); generated credentials in Secret Manager |
| Search | OpenSearch, run in the cluster by the chart, `opensearch.enabled` | On: one node, 50 GiB `standard-rwo` disk (size set at install, `opensearch.volume_size_gb`); generated credentials in Secret Manager |
| Email | Plane's email service (inbound email to work items) on its own passthrough load balancer on a reserved static IP | On by default: ports 25/465/587, sender IP preserved, receiving mail for `intake.<domain>`; you create the A and MX records |
| Storage | GCS uploads bucket | Uniform access, public access prevention, versioning, CORS for your domain |
| Secrets | Secret Manager: database, Redis AUTH, RabbitMQ, OpenSearch, app keys | Replicated in `region` only; values never pass through Terraform variables |
| Edge | **Option A** (`ingress.mode = "automated"`): Traefik behind a passthrough load balancer on a reserved static IP, Plane's routes, certificates (Let's Encrypt HTTP-01 or yours from Secret Manager). **Option B** (default): none; you bring your ingress | The module configures no DNS: you create the records (`dns_records` output) |
| In cluster (Helm) | External Secrets, Reloader, **plane-enterprise**; option A also Traefik and (with Let's Encrypt) cert-manager | Pods reach GCS and Secret Manager through **GKE Workload Identity**: no service-account keys |
| Plane workloads | web, space, admin, api, worker, beat-worker, live, live-exporter, silo, drawio, plus the services paid features need: outbox-poller, automation-consumer, runner (Automations), agent-consumer, webhook-consumer, iframely (link previews), worker-importers (imports, on their own queue), email | api, worker, web and live run 2 replicas spread across nodes, with PodDisruptionBudgets; the rest 1. Plane AI (pi) off by default (`enable_components.pi`, see [Plane AI](plane-ai.md)). Any attachment type can be uploaded |

## Search (OpenSearch)

GCP has no managed OpenSearch, so the chart runs a single OpenSearch node in the cluster (on by default), on a 50 GiB
persistent disk. Its credentials are generated, stored in Secret Manager and synced by
External Secrets into the one Secret both OpenSearch and Plane read. Set `opensearch = { enabled = false }` to run
without it: Plane then has search indexing off.

**Search indexes are created automatically:** after every install and upgrade, the chart's `plane-api-search-index`
Job waits for the database migrations and creates any missing index. Index names are
`<opensearch.index_prefix>_<name>` (default prefix `plane`). Changing mappings stays manual, when a
Plane release's notes ask for it:

```bash
kubectl -n plane exec deploy/plane-api-wl -- python manage.py manage_search_index list
kubectl -n plane exec deploy/plane-api-wl -- python manage.py manage_search_index index update --force   # added fields
kubectl -n plane exec deploy/plane-api-wl -- python manage.py manage_search_index index rebuild --force  # changed mappings, then:
kubectl -n plane exec deploy/plane-api-wl -- python manage.py manage_search_index document index --force
```

The in-cluster OpenSearch and RabbitMQ are yours to operate: one node each, backed up by disk snapshots.

## Email

Plane's email service turns inbound email into work items. It's **on by default with its own internet-facing passthrough
load balancer**, receiving mail for **`intake.<domain>`** (set `email.smtp_domain` for another domain):

- **Load balancer:** ports 25 SMTP, 465 SMTPS, 587 submission, on the reserved static IP `<name>-email`, with
  `externalTrafficPolicy: Local`, so the email service sees the sender's real IP (SPF). The IP is the
  `email_load_balancer_ip` output.
- **DNS records:** yours: `<smtp_domain> A <email IP>` and `<smtp_domain> MX 10 <smtp_domain>` (see `dns_records`).
  The default is a subdomain so it never collides with a record on `domain`.
- **Certificate** (STARTTLS/SMTPS): yours from Secret Manager (`email.certificate_secret`, see the
  [deployment guide](deployment-guide.md#storing-a-certificate-in-secret-manager-a2-and-email)); otherwise the
  email service generates a self-signed one at startup. Mail servers delivering on port 25 use opportunistic TLS and
  accept it; mail clients on 465/587 will warn. In option A with the email load balancer on, the module shows a warning
  (not an error) when it's missing.

The email load balancer is always internet-facing and open to all senders on its three ports.
`email = { load_balancer = false }` keeps the service running with no load balancer (not reachable from the internet);
`email = { enabled = false }` turns the service and its load balancer off.

**Outgoing email:** the module sets up inbound email (intake) only. Invitations and notifications need an SMTP server,
set in god-mode (Email). Without it, invites are created but no email is sent.

## Cache (Memorystore for Redis)

- **Redis always uses TLS** (port 6378): Memorystore's server CA is passed to every Plane service through the chart's
  `customCA` (plane-enterprise 4.1.0+).
- **Redis persistence** (`redis.persistence`, on by default): Memorystore takes an RDB snapshot every
  `redis.rdb_snapshot_period` (daily by default). STANDARD_HA restores from its replica first, and
  from the snapshot only if that fails; BASIC restores from the snapshot after a restart or failure, so it comes
  back with data up to one period old instead of empty. A snapshot can double memory use in the worst case and adds
  latency: Google recommends keeping 20% of capacity free (`maxmemory-gb`), so raise `redis.memory_size_gb` if memory
  use nears 80%.

## File storage

With `use_storage_proxy = false` (the default), browsers upload to and download from the bucket directly with signed URLs,
and the bucket allows CORS from `domain`. With `true`, work item attachments, editor images and similar go through
Plane's api, which reaches the bucket with its own identity. silo, live and pi don't read this setting, and Plane AI on
GCS keeps direct signed URLs in both modes, so the bucket keeps its CORS configuration either way. Proxied traffic adds
load on the api and is subject to the ingress body limit, so large files need sizing to match.
