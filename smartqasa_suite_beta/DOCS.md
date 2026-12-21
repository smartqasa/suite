# SmartQasa Suite Pro Beta

This is the full Pro preview, previously named **SmartQasa Suite (BETA)**. Its Home Assistant identity remains `smartqasa_suite_beta`. Existing beta installations continue on the same Pro channel. No reinstall is needed for this name change.

Use this app to test managed features before they reach **SmartQasa Suite Pro**. The separate **SmartQasa Suite Beta** previews Community. Choose one app per system.

## Before starting

The image is publicly downloadable. Managed monitoring requires configuration for your installation.

- Supply `monitor_auth_token` in Home Assistant secrets as the complete monitoring authorization header. Configure `input_text.site_id`, Watchman and `notify.smartqasa_support`. Keep credentials out of public web files. Review notification destinations and all equipment targets.
- With a configured site ID, the system sends the site identifier, version, backup status, performance and UPS information to SmartQasa monitoring on startup, every five minutes and on selected UPS changes. Watchman reports include missing entities and actions at startup, 07:30 and 19:30 local time. Review battery, unavailable entity and UPS support alerts. The critical UPS blueprint can shut down the host.
- The nine installed packages include a recorder policy with 30 days of history, automatic purge and repack, and exclusions. Review existing recorder settings first. Scheduled maintenance runs a backup at 03:00 local time. Manual backup, Core restart and host reboot require administrator access.
- Review installer policies, system dashboard defaults, screensaver and wallpaper settings before opening Dash on a Fully Kiosk tablet. Pro can provision devices and refresh or reboot tablets together. The shade timeout stops `cover.all_window_shades` after 90 seconds of continuous movement. Dash updates can refresh browsers.

## Install and verify

1. Use Home Assistant OS on AMD64 or ARM64 with Core 2026.10.1 or later. Back up the configuration and app data. Keep customizations outside the paths shipped by Suite. Run only one Suite app on a system.
2. Choose **Install**. Home Assistant downloads the image for this system and leaves the app stopped.
3. Choose **Start** when a Core restart is convenient. Suite registers packages under `/config/smartqasa/packages/`, checks configuration and can restart Core. The installer saves recovery copies before replacing files.
4. Open **Log** and look for `installed` or `current`. Open **Dash** from the sidebar. Sign in as a Home Assistant administrator to edit the layout under **More → Administration**.

**Full install** is reserved and has no effect. The app you installed determines the edition.

## Everyday use

- In **More → Home Settings**, administrators can change the weekly **Phase Schedule** and edit **Phases & Modes**. Select another phase or mode before removing the active one. Renames keep weekly times. New phases start with all days skipped. Review your own automations after renaming entries.
- The scheduler restores your lists on startup and applies automatic transitions such as Morning → Day → Evening → Night. The SmartQasa theme is available for you to select. Your personal dashboard and appearance choices stay in place.
- Home Assistant checks your signed-in account. General file operations and layout, schedule and scene edits require administrator access. An optional Admin PIN unlocks Dash controls for one hour across displays. It does not grant Home Assistant permissions. An administrator can set or change the PIN over HTTPS in **More → Administration**. Changing it or restarting Core ends the session.
- Suite maintains the Lucide integration and its 2,458 icons. If the log requests setup, enable the existing entry or select **Settings → Devices & services → Add integration → Lucide Icons** once. Reload your browser and try `lucide:sofa`.

## SmartQasa View

Suite manages the **SmartQasa View 0.3.0** integration files. View owns its devices and works independently of Mobile App. Tested with Home Assistant Core 2026.12.3.

1. In **Settings → Devices & services**, keep the **SmartQasa View** tile if present. Otherwise, an administrator can choose **Add integration → SmartQasa View** once per home.
2. Use a View client that supports direct registration. For a new, unconfigured Android 12+ tablet, **More → Administration → Provision Tablet** in Dash shows the [View Android 0.1.0-beta.9 enrollment QR](https://github.com/smartqasa/view-android/releases/tag/v0.1.0-beta.9). This makes View the device owner. Update existing devices through their original channel without scanning the code.
3. Sign in to Home Assistant in View, name the device and choose whether to share status. On an existing signed-in display, open the View drawer and choose **Register device**. Under **SmartQasa View → Phones and tablets**, tap its name to open its device page. Check **Last check-in** and review the gear beside the registration. Removing one View device revokes that registration.
4. Location sharing is optional. Each tracker is unavailable without a valid fix. For text notifications, enable notifications on the device, then use **Notifications → Send message** with its new notification entity. The client must be connected.

**Upgrading from 0.2.2** requires compatible clients. Record old IDs and references before updating. Older Mobile App clients cannot register directly. The first start removes View shortcuts and controls while preserving Mobile App registrations. Register each device in View, then check areas, permissions, people, dashboards, scripts and automations. Update old tracker and notification targets manually. Leave official Companion registrations in place.

- **Kiosk administration** requires status sharing, a fresh Kiosk report and permission for the requested control. Phone mode cancels pending administration, discards the image and clears optional administration choices. Grant permissions again when returning to Kiosk mode.
- For **Capture dashboard**, use a compatible kiosk with the dashboard visible. Enable **Dashboard capture** in View and, as an administrator, **Capture dashboard and show the last image** in the gear beside the device on the SmartQasa View tile. Press **Capture dashboard** on its device page and check the timestamp on **Last dashboard image**. Allow up to 30 seconds. If a request fails, the previous image may remain visible. Keep the image link private.

## Updates and recovery

Use **Settings → Updates**. Updating a running app can apply changes immediately. To choose when this happens, stop the app first and start it when ready. Existing Suite apps use separate installation records even when they share paths. Arrange any change of edition manually.

Starting the app restores missing or edited files at its installation paths. Suite keeps your layout and UI automations, scripts and scenes. It can update older Essentials references in active YAML and the Dash layout. If `reference_files` appears in the log, review external dashboards, templates and voice routines for older references. Allow configuration checks and Core restarts to finish.

If the installer rolls back, fix the problem reported in **Log**. To retry the same release, enter the logged **Recovery ID**, restart the app and clear the option after success.
