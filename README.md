# homelab

Plex and qBittorrent share a Docker host in an Ubuntu VM on Proxmox. Public playback uses [plex-edge](https://github.com/jnogxavier/plex-edge) on Oracle Cloud. The GitHub workflows validate changes without connecting to the VM.

- [Architecture and storage boundaries](docs/architecture.md)
- [Decision record](docs/decisions/001-media.md)
- [Roll out or revert a Compose change](docs/runbooks/media.md)
- [Plex](services/plex/compose.yaml) · [qBittorrent](services/qbittorrent/compose.yaml)

## Checks and maintenance

Run `docker compose -f services/plex/compose.yaml config -q` and repeat for qBittorrent. CI checks every service Compose file, scans for secrets and reports Trivy findings. Ansible lint starts when YAML appears under `infra/ansible`. Terraform checks for OCI live in plex-edge. Local Terraform, observability and GitOps directories are placeholders.

Enable Renovate for this repository to receive dependency PRs. The configuration alone does not install the app. Review changes manually, especially Plex database migrations. Keep overrides such as `QBIT_MEMORY` in the VM's private environment file.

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
