# SmartQasa Suite (BETA)

Use Beta to try changes before they reach the stable release. Choose one Suite channel per system. Beta uses the same files as Stable. Stop Stable before starting Beta and keep only one installer running.

## Supported systems

From version 0.1.7, Beta supports Home Assistant OS on both AMD64 and ARM64. Home Assistant selects the correct image when you install or update the app.

## First start

1. Back up the Home Assistant configuration and app data.
2. Set `monitor_auth_token` in Home Assistant secrets. Review the device automations and the system health and Watchman reports sent to SmartQasa monitoring. No system PIN is required for installation.
3. Select **Start**. Suite checks and applies changes immediately. It can register packages in `configuration.yaml` and restart Home Assistant Core.
4. Open **Log**. Look for `installed` or `current` to confirm that setup finished.

**Full install** is reserved for future use. Both settings include all five components and the nine YAML files under `/config/smartqasa/packages/`.

## Updates and repairs

**Beta 0.1.9** moves all Suite updates to Home Assistant Apps. Dash no longer offers **Check for updates** or **Update and restart**. Nightly backups, manual backups, Core restart, host reboot and tablet maintenance remain available. Remove any site automation calls to the retired component update actions.

The installer backs up and removes the old Suite installation marker and discontinued `smartqasa.jpg` at current and legacy SmartQasa media paths, including custom copies at those paths. Fully keeps using `wallpaper.jpg` and the same screensaver URL.

Choose **Settings → Updates** to install a new Beta release. Updating a running app starts the new version automatically. For a stopped app, select **Start** after updating.

**Starting with 0.1.8, Beta backs up and replaces edited files at the paths it ships.** This also works with files from a previous installation, even if the app data is gone. Keep customizations outside these paths. Your existing Dash layout, site automations, scripts and scenes stay in place.

A restart restores missing Suite files. Changes to Dash request a browser refresh. Backend changes trigger a configuration check and can restart Core. Let the installer finish before editing the same files.

If installation rolls back, review the cause in **Log**. To retry the same build after fixing the issue, enter the logged **Recovery ID**, restart Beta, then clear that option after success.
