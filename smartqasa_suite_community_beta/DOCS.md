# SmartQasa Suite Beta

This is the Community preview for **SmartQasa Suite**. It has its own Home Assistant identity, `smartqasa_suite_community_beta`. Use it to test local controls and automations before their stable release.

The original **SmartQasa Suite (BETA)** continues as **SmartQasa Suite Pro Beta**. Choose only one app per system. These apps share configuration paths and keep separate installation records.

## What Community does

- No site enrollment, monitoring credentials or secrets file is required. Six Home Assistant packages provide the local dashboard, schedules, modes and controls.
- In **Settings → Automations & scenes**, create an automation from the SmartQasa battery, unavailable entity or UPS blueprint. Leave **Notification action** at its default to receive a Home Assistant notification, or enter an existing action such as `notify.mobile_app_phone`. UPS alerts only notify you.
- Home Assistant keeps your recorder settings, history, exclusions and cleanup rules. Use Home Assistant for backups, Core restarts and host reboots. Installer recovery copies and installation restarts are separate.
- Use **More → This Device** for the current display. Reload your browser if an updated Dash version has not appeared.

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

## View and compact tablets

Suite includes **SmartQasa View 0.5.1** for optional device registration. In Home Assistant, open **Settings → Devices & services** and add SmartQasa View if it is missing. Sign in on the device and choose **Register device** in View settings. Your existing Home Assistant dashboard and Mobile App registrations can stay in place.

The View Kiosk and View Managed apps use the tablet layout even on small screens. Your Android settings control rotation. To display the battery percentage on an unplugged tablet, open **More → Administration → Edit layout → Home → Top bar**, select **Battery** and save. The reading comes from the tablet and does not require sharing diagnostics.

## Updates and recovery

Use **Settings → Updates**. Updating a running app can apply changes immediately. To choose when this happens, stop the app first and start it when ready. Existing Suite apps use separate installation records even when they share paths. Arrange any change of edition manually.

Starting the app restores missing or edited files at its installation paths. Suite keeps your layout and UI automations, scripts and scenes. It can update older Essentials references in active YAML and the Dash layout. If `reference_files` appears in the log, review external dashboards, templates and voice routines for older references. Allow configuration checks and Core restarts to finish.

If the installer rolls back, fix the problem reported in **Log**. To retry the same release, enter the logged **Recovery ID**, restart the app and clear the option after success.
