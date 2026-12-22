# Inputs and outputs

Generated with terraform-docs from the module's code.

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
| ---- | ------- |
| terraform | >= 1.10 |
| google | >= 7.10 |
| helm | >= 3.0 |
| local | >= 2.6 |
| random | >= 3.6 |
| time | >= 0.9 |

## Modules

| Name | Source | Version |
| ---- | ------ | ------- |
| addons | ./modules/addons | n/a |
| cluster | ./modules/cluster | n/a |
| data | ./modules/data | n/a |
| edge | ./modules/edge | n/a |
| network | ./modules/network | n/a |
| plane | ./modules/plane | n/a |

## Inputs

| Name | Description | Type | Default | Required |
| ---- | ----------- | ---- | ------- | :------: |
| domain | FQDN Plane is served on. It is also the licence domain and part of the instance identity, so it must never change after install. | `string` | n/a | yes |
| name | Prefix for every resource the module creates. Lowercase letters, digits and hyphens, at most 20 characters. | `string` | n/a | yes |
| project\_id | GCP project to deploy into (billing linked). Give Plane a project of its own: GKE admin roles are project-wide. | `string` | n/a | yes |
| region | GCP region for every regional resource (GKE, Cloud SQL, Memorystore, the bucket, the static IPs and the secrets' replicas). | `string` | n/a | yes |
| acme\_email | Path A (ingress.mode = "automated"), variant A.1: the Let's Encrypt account email. cert-manager issues the web<br/>certificate with HTTP-01 through Traefik: Plane must be public on port 80, and the certificate is issued once your<br/>DNS record for domain points at load\_balancer\_ip. Leave null for your own certificates<br/>(ingress.tls\_certificate\_secret, variant A.2) or for path B. | `string` | `null` | no |
| acme\_server | ACME directory URL. Use the Let's Encrypt staging URL for tests to avoid rate limits. | `string` | `"https://acme-v02.api.letsencrypt.org/directory"` | no |
| bucket\_force\_destroy | Allow terraform destroy to delete the uploads bucket even when it holds objects. | `bool` | `false` | no |
| chart\_name | Chart name in `chart_repository`. | `string` | `"plane-enterprise"` | no |
| chart\_repository | Override to use a mirror or private copy of the chart repository. | `string` | `"https://helm.plane.so/"` | no |
| chart\_version | plane-enterprise Helm chart version. 4.1.0 or later (the bundled RabbitMQ reads its credentials from an External Secrets Secret, and the OpenSearch heap Plane AI needs can be set). | `string` | `"4.1.0"` | no |
| cluster\_admin\_members | IAM members (user:…, group:…, serviceAccount:…) granted roles/container.admin on the project. The identity running Terraform needs it already. | `list(string)` | `[]` | no |
| deployment\_mode | How Plane runs. Only "gke" is available in this release. | `string` | `"gke"` | no |
| email | Plane's email service (inbound email to work items). On by default with its own internet-facing passthrough load<br/>balancer on a reserved static IP (ports 25 SMTP, 465 SMTPS, 587 submission), the sender's IP preserved. smtp\_domain is<br/>the domain that receives mail (default "intake.<domain>"): create an A record for it pointing at the<br/>email\_load\_balancer\_ip output and an MX record naming it (see dns\_records). Certificate: your own via<br/>certificate\_secret (a Secret Manager secret like ingress.tls\_certificate\_secret), else the email app's own<br/>self-signed certificate (fine for receiving mail). load\_balancer = false keeps the service running with no load<br/>balancer (not reachable from the internet); enabled = false turns the service and its load balancer off. | <pre>object({<br/>    enabled            = optional(bool, true)<br/>    smtp_domain        = optional(string)<br/>    load_balancer      = optional(bool, true)<br/>    certificate_secret = optional(string)<br/>  })</pre> | `{}` | no |
| enable\_apis | Enable the project APIs the module needs (Compute, GKE, Service Networking, Cloud SQL Admin, Memorystore, Secret Manager, IAM, Cloud Storage). They are left on at destroy. Set false when your organisation enables APIs centrally. | `bool` | `true` | no |
| enable\_components | Optional Plane workloads. pi (Plane AI) needs both pi.api\_keys secrets, opensearch.enabled and a plane\_version with GCS support in Plane AI. | <pre>object({<br/>    silo   = optional(bool, true)<br/>    drawio = optional(bool, true)<br/>    pi     = optional(bool, false)<br/>  })</pre> | `{}` | no |
| helm\_timeout | Seconds to wait for the Plane Helm release. A fresh install's migrations take about 20 minutes. | `number` | `3600` | no |
| ingress | How traffic reaches Plane. mode = "automated" (path A): the module installs Traefik behind a GCP passthrough<br/>network load balancer on a reserved static IP, Plane's routes and the certificates (Let's Encrypt via acme\_email, or<br/>your own via tls\_certificate\_secret). mode = "none" (path B, default): the module installs no ingress controller or<br/>routes; you bring your controller, routes, certificate and DNS after the apply. The module configures no DNS: the<br/>records are yours in both paths (see the dns\_records output). Path A only: allowed\_cidrs (who can reach Plane),<br/>scheme (internet-facing, or internal: an internal load balancer on an IP in the module's subnet; set at install, as<br/>changing it in place fails: to switch, apply with mode = "none" first, see the deployment guide) and<br/>tls\_certificate\_secret (a Secret Manager secret in project\_id, as "projects/<project\_id>/secrets/<name>", whose<br/>value is JSON with the keys "tls.crt" (full chain) and "tls.key"). | <pre>object({<br/>    mode                   = optional(string, "none")<br/>    allowed_cidrs          = optional(list(string), ["0.0.0.0/0"])<br/>    scheme                 = optional(string, "internet-facing")<br/>    tls_certificate_secret = optional(string)<br/>  })</pre> | `{}` | no |
| labels | Labels applied to every GCP resource that supports them (GCP label rules: lowercase keys and values, digits, hyphens and underscores). | `map(string)` | `{}` | no |
| master\_authorized\_networks | CIDRs allowed to reach the GKE API's public endpoint. Default open; restrict it to your office, VPN or CI ranges (Terraform needs it during the apply). | `list(string)` | <pre>[<br/>  "0.0.0.0/0"<br/>]</pre> | no |
| network | Address ranges of the VPC the module creates: subnet\_cidr (nodes and internal load balancers), pods\_cidr and<br/>services\_cidr (the subnet's secondary ranges for GKE) and private\_service\_cidr (private services access, for Cloud<br/>SQL and Memorystore). They must not overlap each other or networks you will peer or VPN with. The defaults all sit<br/>in 10.60.0.0/15, clear of common default ranges such as 10.0.0.0/16. | <pre>object({<br/>    subnet_cidr          = optional(string, "10.60.0.0/20")<br/>    services_cidr        = optional(string, "10.60.16.0/20")<br/>    private_service_cidr = optional(string, "10.60.32.0/20")<br/>    pods_cidr            = optional(string, "10.61.0.0/16")<br/>  })</pre> | `{}` | no |
| node\_pool | The GKE node pool, in every zone of the cluster (3 by default): min\_per\_zone to max\_per\_zone nodes per zone, scaled<br/>by the GKE cluster autoscaler (1-2 per zone, so 3-6 nodes). The third node gives room for the in-cluster<br/>OpenSearch and RabbitMQ. spot = true uses Spot VMs (cheaper, can be reclaimed: tests only). | <pre>object({<br/>    machine_type = optional(string, "n2d-standard-4")<br/>    min_per_zone = optional(number, 1)<br/>    max_per_zone = optional(number, 2)<br/>    disk_size_gb = optional(number, 50)<br/>    disk_type    = optional(string, "pd-balanced")<br/>    spot         = optional(bool, false)<br/>  })</pre> | `{}` | no |
| opensearch | OpenSearch for Plane's search, run in the cluster by the chart (GCP has no managed OpenSearch), on by default: one<br/>node on a persistent disk of volume\_size\_gb, credentials generated, stored in Secret<br/>Manager and synced by External Secrets. Set volume\_size\_gb before the first install: Kubernetes can't change it<br/>afterwards (to grow the disk, see the deployment guide). The chart's Job creates the search indexes after every<br/>install and upgrade. enabled = false: Plane runs with search indexing off. | <pre>object({<br/>    enabled        = optional(bool, true)<br/>    volume_size_gb = optional(number, 50)<br/>    # Index names are "<index_prefix>_<name>" (default "plane"). Changing it on a running install<br/>    # needs the indexes created again and re-filled (manage_search_index index create + document index).<br/>    index_prefix = optional(string, "plane")<br/>  })</pre> | `{}` | no |
| pi | Plane AI's models, used when enable\_components.pi = true (needs OpenSearch). The module sets up semantic search<br/>(pi creates the embedding model in OpenSearch at startup) and chat. Chat (api\_keys.chat\_provider): a vendor key,<br/>"openai" (default), "anthropic", "xai", "baseten" or "meta", which gives that vendor's built-in models; or "custom":<br/>your own model on any OpenAI-compatible API (pi's custom LLM). "custom" requires an OpenAI-compatible API: the OpenAI<br/>Chat Completions API at api\_keys.chat\_base\_url (e.g. https://host/v1, serving /chat/completions, with a bearer<br/>key); set it with chat\_base\_url and chat\_model (required), chat\_model\_name (default chat\_model) and chat\_max\_tokens<br/>(default 128000), and these four are only for "custom". Embeddings on Cohere (api\_keys.embedding\_model,<br/>cohere/embed-v4.0; or cohere/embed-english-v3.0, cohere/embed-english-v2.0). Both keys are required, each a Secret<br/>Manager secret in project\_id, as "projects/<project\_id>/secrets/<name>": plain text, or JSON with *\_key\_json\_field<br/>naming the field (one JSON secret can hold both). The search indexes take the embedding model's dimension even with<br/>pi off, so choose the model before the first install, even if pi is enabled later: changing it later needs the<br/>search indexes recreated. | <pre>object({<br/>    api_keys = optional(object({<br/>      chat_provider            = optional(string, "openai")<br/>      chat_key_secret          = optional(string)<br/>      chat_key_json_field      = optional(string)<br/>      chat_base_url            = optional(string)<br/>      chat_model               = optional(string)<br/>      chat_model_name          = optional(string)<br/>      chat_max_tokens          = optional(number)<br/>      embedding_model          = optional(string, "cohere/embed-v4.0")<br/>      embedding_key_secret     = optional(string)<br/>      embedding_key_json_field = optional(string)<br/>    }), {})<br/>  })</pre> | `{}` | no |
| plane\_values | Extra plane-enterprise chart values (YAML string), merged last. Never put secrets here: they end up in Terraform state and the Helm release. | `string` | `""` | no |
| plane\_version | Plane release to install (chart planeVersion). Plane AI (enable\_components.pi) isn't available in this version of the module, which refuses it at plan with a Plane release tag. Release tags are checked against the minimum versions; other tags aren't checked. | `string` | `"v4.2.1"` | no |
| postgres | Cloud SQL for PostgreSQL: private IP only, TLS required (ENCRYPTED\_ONLY), regional high availability, backups with<br/>point-in-time recovery. The module creates the databases plane and plane\_pi and the user plane (password generated,<br/>in Secret Manager). deletion\_protection turns on both Terraform's and Cloud SQL's own protection. final\_backup: Cloud<br/>SQL takes a last backup when the instance is deleted and keeps it for final\_backup\_retention\_days (1-365), after<br/>terraform destroy; automated backups are deleted with the instance. Changing it restarts the instance.<br/>backup\_retention\_days (8-365) is the number of daily backups kept: Cloud SQL needs more backups than the 7 days of<br/>transaction logs kept for point-in-time recovery. password\_version (default 1): Bump to rotate the database password<br/>on the next apply: Plane has a short, planned interruption while its pods pick up the new password. There is no<br/>automatic rotation. | <pre>object({<br/>    database_version            = optional(string, "POSTGRES_15")<br/>    tier                        = optional(string, "db-custom-2-8192")<br/>    edition                     = optional(string, "ENTERPRISE")<br/>    availability_type           = optional(string, "REGIONAL")<br/>    disk_size_gb                = optional(number, 100)<br/>    disk_type                   = optional(string, "PD_SSD")<br/>    backup_retention_days       = optional(number, 14)<br/>    point_in_time_recovery      = optional(bool, true)<br/>    deletion_protection         = optional(bool, true)<br/>    final_backup                = optional(bool, true)<br/>    final_backup_retention_days = optional(number, 30)<br/>    password_version            = optional(number, 1)<br/>  })</pre> | `{}` | no |
| rabbitmq | RabbitMQ, run in the cluster by the chart (GCP has no managed RabbitMQ): one node on a persistent disk of volume\_size\_gb. Set the size before the first install: Kubernetes can't change it afterwards (to grow the disk, see the deployment guide). Its credentials are generated, stored in Secret Manager and synced by External Secrets. | <pre>object({<br/>    volume_size_gb = optional(number, 10)<br/>  })</pre> | `{}` | no |
| redis | Memorystore for Redis, reached over private services access with an AUTH string (in Secret Manager) and always over<br/>TLS (port 6378), with Memorystore's server CA trusted through the chart's customCA (every Plane service,<br/>plane-enterprise 4.1.0+). STANDARD\_HA keeps a replica in another zone with automatic failover. persistence (default<br/>true) takes an RDB snapshot every rdb\_snapshot\_period (ONE\_HOUR, SIX\_HOURS, TWELVE\_HOURS or TWENTY\_FOUR\_HOURS), on every tier: STANDARD\_HA restores from<br/>the replica first and the snapshot only if that fails; BASIC restores from the snapshot after a restart. | <pre>object({<br/>    version             = optional(string, "REDIS_7_2")<br/>    tier                = optional(string, "STANDARD_HA")<br/>    memory_size_gb      = optional(number, 4)<br/>    persistence         = optional(bool, true)<br/>    rdb_snapshot_period = optional(string, "TWENTY_FOUR_HOURS")<br/>  })</pre> | `{}` | no |
| release\_channel | GKE release channel. GKE picks and upgrades the Kubernetes version within it. | `string` | `"REGULAR"` | no |
| tls\_secret\_name | Path A: name of the Kubernetes TLS Secret in the plane namespace that Traefik serves. Written by cert-manager (acme\_email) or by External Secrets from ingress.tls\_certificate\_secret. | `string` | `"plane-tls"` | no |
| use\_storage\_proxy | How browsers reach files in the uploads bucket. false (default): browsers upload to and download from the bucket<br/>directly with signed URLs, and the bucket allows CORS from domain. true: work item attachments, editor images and<br/>similar go through Plane's api, which reaches the bucket with its own identity. silo, live and pi don't read this<br/>setting, and Plane AI on GCS keeps direct signed URLs in both modes, so the bucket keeps its CORS configuration<br/>either way. Proxied traffic adds load on the api and is subject to the ingress body limit, so size both for large<br/>files. | `bool` | `false` | no |
| zones | Zones of region for the GKE nodes. Empty (default): GKE picks three zones of the region. | `list(string)` | `[]` | no |

## Outputs

| Name | Description |
| ---- | ----------- |
| cloudsql\_instance\_name | Cloud SQL instance name. |
| cloudsql\_private\_ip | Cloud SQL private IP. |
| cluster\_certificate\_authority\_data | GKE cluster CA (base64). |
| cluster\_endpoint | GKE API endpoint (https URL of the public endpoint). |
| cluster\_name | GKE cluster name. |
| configure\_kubectl | Command to point kubectl at the cluster (needs gcloud and gke-gcloud-auth-plugin). |
| deployment\_mode | Deployment mode in use. |
| dns\_records | The DNS records to create (the module creates none). web: path A only; in path B, point domain at your own ingress load balancer. An MX record can't point at an IP, so the email service gets an A record (email\_host) and an MX record naming it (email\_mx). |
| email\_load\_balancer\_ip | Reserved static IP of the email load balancer (null without email.load\_balancer). email.smtp\_domain's A record points here, and its MX record names smtp\_domain. |
| gcs\_bucket\_name | Uploads bucket. |
| load\_balancer\_ip | Path A: the reserved static IP of Traefik's load balancer (null in path B). Point domain here with an A record. Internal (an IP in the module's subnet) when ingress.scheme = "internal". |
| network\_name | VPC network name. |
| plane\_helm\_values | The plane-enterprise chart values the module generates from the infrastructure (YAML): endpoints, bucket, project, domain, load balancer and Secret names; no secret values. Excludes plane\_values. For support, debugging and reading what was installed. |
| plane\_service\_account\_email | Google service account Plane's pods use through GKE Workload Identity. |
| plane\_url | URL Plane is served on. |
| rabbitmq\_endpoint | In-cluster RabbitMQ (AMQP) host. |
| redis\_endpoint | Memorystore for Redis endpoint (host:port; TLS, port 6378). |
| secret\_ids | Secret Manager secrets the deployment uses (IDs only, never values). |
| subnet\_name | Subnet the GKE nodes run in. |
<!-- END_TF_DOCS -->
