# Media rollout

Run from a trusted shell on the media VM. Recreating a container interrupts its work. Wait for Plex sessions to finish and pause transfers first.

1. Check `findmnt -M /mnt/600GB -o TARGET,SOURCE,UUID` against the expected disk. Stop if it differs, is absent or the media path is empty unexpectedly. Check /dev/dri, the application configuration directories and the latest restorable backup.
2. Record `docker stats --no-stream plex qbittorrent`, `free -h` and `nproc` under typical load. If qBittorrent already approaches a ceiling, tune QBIT_CPUS, QBIT_MEMORY or QBIT_PIDS in /opt/qbittorrent/.env before proceeding. Check for Plex config migrations before changing versions.
3. From the reviewed checkout, run this block for qbittorrent, then repeat with service=plex after verifying the first change. Preserve the current Compose project and directory. Compare the deployed file before copying it.

```sh
(
  set -eu
  service=qbittorrent
  dir="/opt/$service"
  src="services/$service/compose.yaml"
  test -s "$dir/compose.yaml"
  test ! -e "$dir/compose.yaml.previous"
  docker compose --project-directory "$dir" -f "$src" config -q
  cp -p "$dir/compose.yaml" "$dir/compose.yaml.previous"
  cp "$src" "$dir/compose.yaml"
  cd "$dir"
  docker compose up -d --no-deps --pull never "$service"
  docker compose ps
  docker inspect -f '{{json .HostConfig.LogConfig}} {{.State.OOMKilled}}' "$service"
)
```

This procedure assumes the pinned images are already present. The log cap covers Docker stdout and stderr only. Check the Web UI, download path and remote playback during a transfer. Inspect `docker stats` and restart counts. Verify /config contents persist. Archive the previous Compose file privately after acceptance.

## Rollback

For a limits or logging change with unchanged images, restore compose.yaml.previous to compose.yaml in the affected /opt directory and run `docker compose up -d --no-deps --pull never SERVICE` with the service name. Restore any changed .env values too. Never downgrade Plex across a database migration without restoring its matching config backup. Do not delete volumes.
