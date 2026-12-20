# SmartQasa Suite (BETA)

Use Beta to try changes before they reach the stable release. Choose one Suite channel per system. Beta uses the same files as Stable and cannot take over an existing Stable installation.

## Supported systems

From version 0.1.7, Beta supports Home Assistant OS on both AMD64 and ARM64. Home Assistant selects the correct image when you install or update the app.

## First start

1. Back up the Home Assistant configuration and app data.
2. Set `monitor_auth_token` in Home Assistant secrets. Review the device automations and the system health and Watchman reports sent to SmartQasa monitoring. No system PIN is required for installation.
3. Select **Start**. Suite checks and applies changes immediately. It can register packages in `configuration.yaml` and restart Home Assistant Core.
4. Open **Log**. Look for `installed` or `current` to confirm that setup finished.

**Full install** is reserved for future use. Both settings include all five components and the nine YAML files under `/config/smartqasa/packages/`.

## Updates and repairs

Choose **Settings → Updates** to install a new Beta release. Updating a running app starts the new version automatically. For a stopped app, select **Start** after updating.

Restarting Beta restores missing Suite files when the installation records match. Repairing Dash requests a browser refresh. Repairing backend files requires a configuration check and can restart Core. Suite stops if it finds conflicting edits. Restore missing site configuration or layouts from your backup.

If installation rolls back, review the cause in **Log**. To retry the same build after fixing the issue, enter the logged **Recovery ID**, restart Beta, then clear that option after success.
