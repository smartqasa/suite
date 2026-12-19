# SmartQasa Suite

This preview supports Home Assistant OS on AMD64. Installation downloads the
public image without registry credentials and leaves the app stopped.

## Preview changes

`dry_run` is on by default. Select **Start**, then open **Log**.
The preview checks files without changing Home Assistant configuration
or restarting Core. It does not validate secrets or run automations.

**Full install** (`full_install`) defaults to off and is reserved for future
use. With either setting, Suite includes Dash, HA Utilities, Blueprints,
Essentials and Scene Plus. The setting has no effect on licensing,
authentication, permissions or network activity.

## Configuration in 0.1.5

Suite places the UI automation, scene and script includes and Wake on
LAN in Home Assistant's main `configuration.yaml`. Managed upgrades preserve
compatible site entries and keep existing UI files in place. Review any
populated file reported as unreferenced before enabling it.

Only applying changes creates the nine YAML files in
`/config/smartqasa/packages/`. On a fresh site the installer adds
`packages: !include_dir_named smartqasa/packages` under `homeassistant`.
Keep any existing site packages registered.

On first install, Suite automatically recognizes identical files and
reviewed versions from earlier releases. It stops if it finds unrecognized
changes at those paths.

## Apply changes

1. Make a full Home Assistant backup. Resolve any conflicts reported in the
   log. Avoid running two installers together.
2. Set `monitor_auth_token` in Home Assistant secrets. Review device automations
   and the system health and Watchman reports sent to SmartQasa monitoring.
   Suite needs no PIN to install. Home Assistant restores the existing System
   PIN helper when available. Legacy Admin Mode requires both PIN helpers.
3. Turn off `dry_run`, save and restart Suite. This can change configuration
   files and restart Home Assistant Core. Check **Log** for `installed` or
   `current`.

Updating a running app starts the new version with your saved `dry_run` setting.
