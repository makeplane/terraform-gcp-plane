<p align="center">
  <a href="https://plane.so">
    <img src="https://media.docs.plane.so/logo/plane_github_readme.png" alt="Plane Logo" width="400">
  </a>
</p>

# Plane on Google Cloud

Terraform module that deploys [Plane](https://plane.so) Commercial on Google Cloud with one `terraform apply`: the
network, a GKE cluster, managed data services (Cloud SQL for PostgreSQL, Memorystore for Redis, Cloud Storage), RabbitMQ
and OpenSearch in the cluster, and Plane itself.

## Installation

You need Terraform 1.10 or later, the gcloud CLI with `gke-gcloud-auth-plugin`, the Owner role on a Google Cloud project
dedicated to Plane, a domain and a Plane Commercial licence key.

```hcl
provider "google" {
  project = "my-plane-project"
  region  = "us-central1"
}

provider "helm" {
  kubernetes = {
    host                   = module.plane.cluster_endpoint
    cluster_ca_certificate = base64decode(module.plane.cluster_certificate_authority_data)
    exec = {
      api_version = "client.authentication.k8s.io/v1beta1"
      command     = "gke-gcloud-auth-plugin"
    }
  }
}

module "plane" {
  source  = "makeplane/plane/gcp"
  version = "1.0.0-rc.1" # a release candidate needs its exact version

  project_id = "my-plane-project"
  region     = "us-central1"
  name       = "plane"
  domain     = "plane.example.com"    # can't change after the install
  ingress    = { mode = "automated" } # omit to bring your own ingress
  acme_email = "ops@example.com"      # Let's Encrypt for the web certificate
}
```

Terraform state holds generated passwords and keys, so keep it in a private, encrypted backend. After the apply
(45 to 75 minutes), create the DNS records from the module's `dns_records` output, then open `https://<domain>`.

The [deployment guide](https://github.com/makeplane/terraform-gcp-plane/blob/main/docs/deployment-guide.md) covers every
step. This version installs Plane v4.2.1 by default and needs the `plane-enterprise` chart 4.1.0 or later (the default).
Plane AI isn't available in this version.

## Documentation

| | |
|---|---|
| [Deployment guide](https://github.com/makeplane/terraform-gcp-plane/blob/main/docs/deployment-guide.md) | Step-by-step installation, ingress and certificates, DNS, backups, removal, troubleshooting |
| [Architecture](https://github.com/makeplane/terraform-gcp-plane/blob/main/docs/architecture.md) | What the module creates and its defaults; search, email, cache and file storage |
| [Operations](https://github.com/makeplane/terraform-gcp-plane/blob/main/docs/operations.md) | Scaling, password rotation, settings fixed at install |
| [Plane AI](https://github.com/makeplane/terraform-gcp-plane/blob/main/docs/plane-ai.md) | Its settings, models and keys |
| [Inputs and outputs](https://github.com/makeplane/terraform-gcp-plane/blob/main/docs/inputs-outputs.md) | Every setting, with its type and default |
| [Complete example](https://github.com/makeplane/terraform-gcp-plane/tree/main/examples/complete) | A ready-to-use configuration with every input |

To use Plane itself, see the [product documentation](https://docs.plane.so/) and
[developer documentation](https://developers.plane.so/).

## Community

Ask questions on the [Forum](https://forum.plane.so), and use
[GitHub issues](https://github.com/makeplane/terraform-gcp-plane/issues) for bugs and feature requests in this module.

## Security

Report vulnerabilities privately, not in a public issue: see the
[security policy](https://github.com/makeplane/terraform-gcp-plane/blob/main/SECURITY.md).

## Contributing

See [CONTRIBUTING](https://github.com/makeplane/terraform-gcp-plane/blob/main/CONTRIBUTING.md).

## License

This project is licensed under the
[GNU Affero General Public License v3.0](https://github.com/makeplane/terraform-gcp-plane/blob/main/LICENSE).
