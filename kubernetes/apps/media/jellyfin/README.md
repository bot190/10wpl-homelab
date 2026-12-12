# Jellyfin

Uses the upstream Jellyfin Helm chart. The colocated HelmRepository is an
exception to the OCI convention because upstream publishes HTTP chart archives.
The chart and official container image are pinned independently.

## Storage and access

- Internal URL: `https://jellyfin.${SECRET_DOMAIN}`.
- Separate 50 GiB `ceph-block` RWO volumes hold `/config` and `/cache`.
- Transcoding uses Jellyfin's default cache location. Monitor cache usage and
  size it for the expected concurrent streams.
- Plex's NFS exports are mounted read-only at `/library/tv`, `/library/movies`,
  and `/library/music`. Add these paths in the setup wizard. Metadata stays in
  Jellyfin's own configuration volume; media deletion and sidecar writes are
  intentionally unavailable.
- One replica and `Recreate` avoid overlapping instances using the database.
- No public DNS target annotation, host networking, or DLNA is enabled.

## Intel acceleration verification after deployment

The container requests one `gpu.intel.com/i915` allocation from the existing
Intel device plugin. GPU sharing does not guarantee available processing capacity.

1. Confirm the pod schedules on an Intel GPU node with a free allocation.
2. Inspect the assigned device and its numeric group:
   `kubectl -n media exec deploy/jellyfin -- ls -ln /dev/dri`.
3. Verify access and codec support:
   `kubectl -n media exec deploy/jellyfin -- /usr/lib/jellyfin-ffmpeg/vainfo --display drm --device /dev/dri/renderD128`.
   Use the actual assigned render device if different. If access is denied, add
   the verified host render-device GID to `values.podSecurityContext.supplementalGroups`
   in the HelmRelease. Do not assume the GID is the same across GPU nodes.
4. In Dashboard > Playback > Transcoding, select Intel Quick Sync (QSV), set
   the assigned render device, and enable only codecs supported by the GPU.
   VA-API is an alternative if the hardware/runtime does not support QSV.
5. Force a lower-bitrate playback session and inspect the Jellyfin FFmpeg log
   to confirm hardware decoding/encoding. Test HDR tone mapping separately.

GPU device permissions and hardware capabilities must be verified live; the
repository alone cannot establish them. The existing media UID/GID variables
are reused for NFS access. Gatus integration is omitted because the shared
template referenced in AGENTS.md is absent from this checkout.
