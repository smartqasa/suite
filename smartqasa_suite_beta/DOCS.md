# SmartQasa Suite (BETA)

Use Beta to try changes before they reach the stable release. Choose one Suite channel per system. Beta uses the same files as Stable. Stop Stable before starting Beta and keep only one installer running.

## Supported systems

From version 0.1.7, Beta supports Home Assistant OS on both AMD64 and ARM64. Home Assistant selects the correct image when you install or update the app.

## First start

1. Back up the Home Assistant configuration and app data.
2. Set `monitor_auth_token` in Home Assistant secrets. Review the device automations and the system health and Watchman reports sent to SmartQasa monitoring.
3. Select **Start**. Suite checks and applies changes immediately. It can register packages in `configuration.yaml` and restart Home Assistant Core.
4. Open **Log**. Look for `installed` or `current` to confirm that setup finished.

**Full install** is reserved for future use. Both settings include the same nine YAML packages under `/config/smartqasa/packages/`. The separate **Lucide Icons** setting controls the icon picker.

## Admin PIN in Beta 0.1.12

Dash uses one private Admin PIN per site. Home Assistant stores a salted hash and verifies the PIN locally.

**Before updating**, check whether any older dashboards or custom automations depend on the PIN helpers or the Admin Mode switch. Suite retires those helpers and their automations. The update keeps an existing private PIN. It leaves site-owned settings, history and backups in place.

**To set up Admin Mode**, sign in to Dash over HTTPS as a Home Assistant administrator. Open **More → Administration → Set Admin PIN** and enter a new 6–32 digit PIN twice. Choose a fresh code because older values may remain in history or backups. If you forget the PIN, use **Change Admin PIN** to replace it. Only a Home Assistant administrator can do this.

**More → Activate Admin Mode** unlocks Administration for one hour on all signed-in Dash displays at the site. Select **Terminate Admin Mode** to end it early. Changing the PIN or restarting Core also ends the session for everyone.

Admin Mode stays off until a PIN is set. If the site explicitly sets `dash_pin: false` in HA Utilities, PIN access remains disabled.

## Lucide Icons in Beta 0.1.10

Suite includes 2,458 searchable icons for Home Assistant. Dash also has its own built-in icons.

| Lucide Icons setting | What Suite does |
| --- | --- |
| **Auto** (default) | Installs the picker if missing and updates copies managed by Suite. Leaves an existing external installation alone. |
| **Adopt** | Takes over a complete, matching SmartQasa copy. Use this only after ending management by another installer. Return to **Auto** after adoption. |
| **Preserve** | Leaves all picker files in place and stops managing them. Also skips installing the picker on a new system. |

Check `lucide_icons` in the app log. `managed` means Suite handles updates. `adoption_available` means an existing copy matches. `external` and `preserved` mean Suite left it alone.

If the log indicates setup is needed, add **Lucide Icons** once under **Settings → Devices & services → Add integration**. Keep an existing entry. Reload the browser and search for `lucide:sofa` in Home Assistant’s icon picker.

## Updates and repairs

**Beta 0.1.9** moves all Suite updates to Home Assistant Apps. Dash no longer offers **Check for updates** or **Update and restart**. Nightly backups, manual backups, Core restart, host reboot and tablet maintenance remain available. Remove any site automation calls to the retired component update actions.

The installer backs up and removes the old Suite installation marker and discontinued `smartqasa.jpg` at current and legacy SmartQasa media paths, including custom copies at those paths. Fully keeps using `wallpaper.jpg` and the same screensaver URL.

Choose **Settings → Updates** to install a new Beta release. Updating a running app starts the new version automatically. For a stopped app, select **Start** after updating.

**Beta backs up and replaces edited files at the paths it ships.** This includes files left by previous installations. Lucide Icons follows the separate rules above. Keep customizations outside these paths. Your existing Dash layout, site automations, scripts and scenes stay in place.

A restart restores missing Suite files. Changes to Dash request a browser refresh. Backend changes trigger a configuration check and can restart Core. Let the installer finish before editing the same files.

If installation rolls back, review the cause in **Log**. To retry the same build after fixing the issue, enter the logged **Recovery ID**, restart Beta, then clear that option after success.
