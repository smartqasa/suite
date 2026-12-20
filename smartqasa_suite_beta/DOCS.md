# SmartQasa Suite (BETA)

Use Beta to try changes before they reach the stable release. Choose one Suite channel per system. Beta uses the same files as Stable. Stop Stable before starting Beta and keep only one installer running.

## Supported systems

From version 0.1.7, Beta supports Home Assistant OS on both AMD64 and ARM64. Home Assistant selects the correct image when you install or update the app.

## First start

1. Back up the Home Assistant configuration and app data.
2. Set `monitor_auth_token` in Home Assistant secrets. Review the device automations and the system health and Watchman reports sent to SmartQasa monitoring.
3. Select **Start**. Suite checks and applies changes immediately. It can register packages in `configuration.yaml` and restart Home Assistant Core.
4. Open **Log**. Look for `installed` or `current` to confirm that setup finished.

**Full install** is reserved for future use. Both settings include the same nine YAML packages under `/config/smartqasa/packages/`.

## Essentials entity ID updates since 0.1.16

Suite automatically updates references to the 11 Essentials scripts and 10 automations renamed in 0.1.15. For example, `script.system_run_phase` becomes `script.smartqasa_run_phase` and `automation.system_startup_actions` becomes `automation.smartqasa_startup_actions`. Helper IDs stay the same.

1. Back up Home Assistant and the Suite app before updating.
2. Update Beta and start it if it was stopped. Suite checks active site YAML, including UI automations, scripts, scenes, packages and their includes. It also checks `/config/smartqasa/frontend/dash.json`, including scene buttons and their order.
3. Open **Log**. When Suite updates references, `reference_files` shows how many files it changed. Suite backs up the originals before writing. You can continue editing these files after the update. If you see a duplicate key or a conflicting scene button, resolve the duplicate and start Beta again.
4. Check your schedule, customized scripts and voice assistant routines. Update references separately in external clients, dashboards stored by Home Assistant, inactive files and templates that construct entity IDs from separate strings.

Suite checks the Home Assistant configuration and restarts Core when it changes YAML. If only the Dash layout changes, Suite requests a browser refresh.

## Home Settings

In Dash, open **More → Home Settings**. Each tool keeps its existing permissions. Dash hides Home Settings if no tools are available to you.

- **Phase Schedule** lets you edit weekly phase times.
- **Phases & Modes** lets you add, rename, reorder or remove entries. Sign in as a Home Assistant administrator or activate Admin Mode. Choose **Save** and confirm any renames or removals.
- **Lock Codes** lets you choose a supported door and manage its access codes.

Select **Back** in an editor or the door picker to return to Home Settings. Select **Back** again to return to More.

### Editing phases and modes

To remove the current phase or mode, select another one on Home first. A renamed phase keeps its weekly times. A new phase starts with all days skipped. Removing a phase removes its weekly schedule. Review any site routines that refer to a previous name.

## Admin PIN in Beta 0.1.12

Dash uses one private Admin PIN per site. Home Assistant stores a salted hash and verifies the PIN locally.

Only a Home Assistant administrator can set or change the PIN, even while Admin Mode is active. Sign in to Dash over HTTPS and open **More → Administration**. Select **Set Admin PIN** or **Change Admin PIN** and enter the new PIN twice. Use 6–32 digits.

**More → Activate Admin Mode** unlocks Administration for one hour on all signed-in Dash displays at the site. Select **Terminate Admin Mode** to end it early. Changing the PIN or restarting Core also ends the session for everyone.

Admin Mode stays off until a PIN is set. If the site explicitly sets `dash_pin: false` in HA Utilities, PIN access remains disabled.

## Lucide Icons

Starting in 0.1.14, Suite installs and updates Lucide Icons the same way it handles HA Utilities and Scene Plus. No Lucide setting is required. If you previously selected **Preserve**, move any customizations outside the bundled paths before updating.

Suite restores missing files and backs up and replaces differing copies under `/config/custom_components/lucide_icons/`. Matching files, unrelated files and existing icon assignments stay in place. Use Suite as the only updater for these files.

If `lucide_setup` in the app log indicates setup is needed, open **Settings → Devices & services**. Enable the existing Lucide Icons entry or choose **Add integration → Lucide Icons** once. Reload the browser and search for `lucide:sofa` in the icon picker.

## Updates and repairs

**Beta 0.1.9** moves all Suite updates to Home Assistant Apps. Dash no longer offers **Check for updates** or **Update and restart**. Nightly backups, manual backups, Core restart, host reboot and tablet maintenance remain available. Remove any site automation calls to the retired component update actions.

The installer backs up and removes the old Suite installation marker and discontinued `smartqasa.jpg` at current and legacy SmartQasa media paths, including custom copies at those paths. Fully keeps using `wallpaper.jpg` and the same screensaver URL.

Choose **Settings → Updates** to install a new Beta release. Updating a running app starts the new version automatically. For a stopped app, select **Start** after updating.

**Beta backs up and replaces edited files at the paths it ships.** This includes files left by previous installations. Keep customizations outside these paths. Your existing Dash layout, site automations, scripts and scenes stay in place.

A restart restores missing Suite files. Changes to Dash request a browser refresh. Backend changes trigger a configuration check and can restart Core. Let the installer finish before editing the same files.

If installation rolls back, review the cause in **Log**. To retry the same build after fixing the issue, enter the logged **Recovery ID**, restart Beta, then clear that option after success.
