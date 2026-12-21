# Media services

| Component | Responsibility | Boundary |
| --- | --- | --- |
| Oracle VM | Forward public TCP 32400 to Plex over Tailscale | No Web UI or Proxmox forwarding |
| Plex | Serve media and transcode with /dev/dri | Host networking, read-only library |
| qBittorrent | Download and seed | Writable media, Web UI on published TCP 8080 |
| Proxmox | Host the VM and future experiments | Private management network |

The Compose port mapping for 8080 publishes on host interfaces. Verify firewall policy from allowed and disallowed networks. Keep the Web UI authenticated and separate from the public playback path.

Both containers use /mnt/600GB/Torrents. Plex also sees the same directory under its legacy library path. Application state lives under /opt on the VM. A directory check alone cannot prove the correct disk is mounted. See the [rollout checks](runbooks/media.md).

Deployment, firewall rules, mount units and backup schedules are managed outside this repository. Keep a private record of disk UUIDs, restore points and the last tested restore.
