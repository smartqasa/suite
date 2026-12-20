# SmartQasa Suite

SmartQasa Suite runs on Home Assistant OS on AMD64 and ARM64. Choose one Suite channel per system. Stable and Beta use the same files.

## Upgrading from 0.1.5

**Dry run has been removed.** Updating a running app starts 0.1.9 immediately, even if Dry run was enabled. Suite can replace local edits and restart Home Assistant Core. To choose when to apply changes, stop Suite before updating and select **Start** when ready.

## Before starting or updating

1. Make a full Home Assistant backup including configuration and app data. Keep customizations outside the files Suite ships. Suite backs up and replaces those files, including locally edited copies. It preserves your Dash layout and site automations, scripts and scenes.
2. Set `monitor_auth_token` in Home Assistant secrets. Review the device automations and the system health and Watchman reports sent to SmartQasa monitoring. Installation requires no system PIN.
3. Remove any calls to the old component update actions from your own automations. Use **Settings → Updates** for Suite releases. Backups, Core restarts, host reboots and tablet maintenance remain available.

## Install and verify

1. Select **Install**. Home Assistant downloads the matching image and leaves the app stopped.
2. Select **Start**. Suite checks and applies changes immediately. It can register packages in `configuration.yaml` and restart Home Assistant Core.
3. Open **Log** and look for `installed` or `current` to confirm setup finished.

**Full install** is reserved for future use. Both settings include all five components and the nine YAML files in `/config/smartqasa/packages/`.

## Updates and repairs

Suite 0.1.9 backs up and removes recognized `managed.json` records, unmodified copies of the old HA Utilities updater and the discontinued `smartqasa.jpg` at current and former SmartQasa media paths. This includes custom copies of that image. Fully still uses `wallpaper.jpg` and the same screensaver URL.

Restart Suite to restore missing Suite files. Dash changes request a browser refresh. Backend changes trigger a configuration check and can restart Core.

If the installer rolls back, fix the issue shown in **Log**. To retry the same release, enter the logged **Recovery ID**, restart Suite and clear the option after a successful install.
