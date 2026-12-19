# homelab

Self-hosted infrastructure with Proxmox, Terraform, Ansible, Kubernetes and GitOps.

I keep long-running services and disposable experiments in separate directories. This repository currently contains the project layout and secret checks. Provisioning and deployment are planned.

## Layout

| Directory | Scope |
| --- | --- |
| [infra/terraform](infra/terraform/) | Infrastructure provisioning |
| [infra/ansible](infra/ansible/) | Guest configuration |
| [services/plex](services/plex/) | Media service |
| [services/observability](services/observability/) | Metrics, logs and alerts |
| [lab/gitops](lab/gitops/) | Kubernetes experiments with Argo CD |

## Before the first commit in a clone

Install [Gitleaks 8.30.1](https://github.com/gitleaks/gitleaks/releases/tag/v8.30.1) on your PATH. Review the [pre-commit hook](.githooks/pre-commit), then enable it for this clone. If you already use custom hooks, integrate the script with them instead of changing the hooks path.

```sh
gitleaks version
git config --local core.hooksPath .githooks
git diff --cached
.githooks/pre-commit
```

The hook checks the index for ignored files and scans staged changes. It stops the commit if Gitleaks is missing. Review the staged diff each time. The [GitHub Actions workflow](.github/workflows/gitleaks.yml) scans commit history on pushes and pull requests, after the code has already left your machine.

## What stays private

Keep operational notes, inventories, credentials, kubeconfigs, Terraform state and backups outside this checkout. Use `*.tfplan` for saved plans and `*.tfvars.example` for sanitized examples. Commit provider lock files. SOPS with age is planned. Until key recovery and decryption are tested, keep all secrets out of Git.
