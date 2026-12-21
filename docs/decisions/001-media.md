# 001 · Shared media VM

Plex and qBittorrent use one media filesystem. Keeping them together avoids another VM and a network share. They also share a failure domain and compete for disk throughput and upload bandwidth.

Give Plex read-only library access and reserve configuration writes for its own state. Start qBittorrent with a ceiling of 1.5 CPUs, 1536 MiB and 512 tasks. These ceilings do not reserve resources for Plex or regulate disk and network throughput. Leave Plex uncapped until playback measurements justify a limit.

Revisit separation if playback stalls under load, a download client needs stronger isolation or maintenance windows diverge. Keep disposable Kubernetes workloads in a separate VM.
