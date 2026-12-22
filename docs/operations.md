# Operations

Change the installation through your Terraform settings, then plan and apply. Upgrades, backups and certificate renewal
are in the [deployment guide](deployment-guide.md#10-day-2-operations), and so is
[removing the installation](deployment-guide.md#11-removing-the-installation).

## Things to know

- **New installs only.** The module generates new app keys (`SECRET_KEY`, `AES_SECRET_KEY`, `AES_SALT`) and a new
  licence identity, and has no inputs for an existing database, bucket or keys.
- **Never change `domain`.** Plane's licence is bound to it. The release and namespace are fixed to `plane`.
- **App keys are generated once and never rotated** (`<name>-plane-app-keys`). Changing them makes stored encrypted
  data unreadable.
- **Set at install:** `rabbitmq.volume_size_gb`, `opensearch.volume_size_gb` and `ingress.scheme`. Changing them in place
  fails the apply. The deployment guide has the steps to
  [grow a disk](deployment-guide.md#growing-the-rabbitmq-or-opensearch-disk) and to
  [change the load balancer scheme](deployment-guide.md#changing-the-load-balancer-scheme-option-a).
- **In-cluster RabbitMQ and OpenSearch** are yours to operate: one node each, backed up by
  [disk snapshots](deployment-guide.md#rabbitmq-and-opensearch).
- **Release channel** (`release_channel`, default `REGULAR`): with `STABLE`, a plan may show a harmless provider
  deprecation warning.

## Scaling

- **Nodes:** 3 zones × 1 `n2d-standard-4`, scaled by the GKE cluster autoscaler up to 2 per zone
  (`node_pool.min_per_zone` / `max_per_zone`). The third node gives room for the in-cluster OpenSearch and RabbitMQ.
- **Scaling Plane:** api, worker, web and live run 2 replicas. For more capacity, raise replicas through `plane_values`,
  e.g. `services: { api: { replicas: 4 }, worker: { replicas: 4 } }`.

## Rotating the database password

The module generates the Cloud SQL password (user `plane`) once; nothing rotates it automatically. To rotate it, raise
`postgres.password_version` (default 1: set 2, later 3, and so on) and apply. Terraform sets the new password on the
user in place and adds it to the secret `<name>-plane-db`; the instance and databases are untouched. Plane has a short,
planned interruption: new database connections fail until External Secrets syncs the new password (it re-reads this
secret every minute) and Reloader restarts the apps. Any change of the number rotates the password, including setting
it back.

## Rotating the RabbitMQ or OpenSearch password

The RabbitMQ and OpenSearch passwords are generated once and never regenerated: the servers take them only at first
boot (their users live on their disks), so a new value in Secret Manager alone would lock Plane out. To rotate one:

1. `terraform apply -replace='module.plane.module.data.random_password.rabbitmq'` (or `.opensearch[0]`): a new value
   in the secret `<name>-plane-rabbitmq` (or `<name>-plane-opensearch`).
2. Set that value on the server: `rabbitmqctl change_password plane '<new>'` in pod `plane-rabbitmq-wl-0`; for
   OpenSearch, the `admin` and `plane` users through the security plugin's `internalusers` API in pod
   `plane-opensearch-wl-0`.
3. Sync it now instead of within the hour: `kubectl -n plane annotate externalsecret plane-rabbitmq` (or
   `plane-opensearch`) `force-sync=$(date +%s) --overwrite`. Reloader then restarts the apps.

Turning OpenSearch off and on again generates a new password while its old disk keeps the old one: delete that disk's
PVC while OpenSearch is off.
