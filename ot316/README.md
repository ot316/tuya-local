# ot316/tuya-local

Upstream [make-all/tuya-local](https://github.com/make-all/tuya-local) plus extra device
definitions that aren't upstream (`ot316/devices/`), currently:

- `flavel_bfm20_fireplace.yaml` - Flavel BFM20 electric fireplace.

`.github/workflows/ot316-release.yml` runs daily: when upstream publishes a new release, it
rebuilds that exact release with the files from `ot316/devices/` copied into
`custom_components/tuya_local/devices/`, and publishes it here under the same tag. Install
this repository in the Home Assistant Marketplace instead of upstream; updating is then
always safe (the extra devices are in every release). Nothing else differs from upstream.
