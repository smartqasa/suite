# SmartQasa Suite Beta

This is the Community preview for **SmartQasa Suite**. It has its own Home Assistant identity, `smartqasa_suite_community_beta`. Use it to test local controls and automations before their stable release.

The original **SmartQasa Suite (BETA)** continues as **SmartQasa Suite Pro Beta**. Choose only one app per system. These apps share configuration paths and keep separate installation records.

## What Community does

- No site enrollment, monitoring credentials or secrets file is required. Six Home Assistant packages provide the local dashboard, schedules, modes and controls.
- In **Settings → Automations & scenes**, create an automation from the SmartQasa battery, unavailable entity or UPS blueprint. Leave **Notification action** at its default to receive a Home Assistant notification, or enter an existing action such as `notify.mobile_app_phone`. UPS alerts only notify you.
- Home Assistant keeps your recorder settings, history, exclusions and cleanup rules. Use Home Assistant for backups, Core restarts and host reboots. Installer recovery copies and installation restarts are separate.
- Use **More → This Device** for the current display. Reload your browser if an updated Portal version has not appeared.

## Install and verify

1. Use Home Assistant OS on AMD64 or ARM64 with Core 2026.10.1 or later. Back up the configuration and app data. Keep customizations outside the paths shipped by Suite. Run only one Suite app on a system.
2. Choose **Install**. Home Assistant downloads the image for this system and leaves the app stopped.
3. Choose **Start** when a Core restart is convenient. Suite registers packages under `/config/smartqasa/packages/`, checks configuration and can restart Core. The installer saves recovery copies before replacing files.
4. Open **Log** and look for `installed` or `current`. Open **Portal** (formerly Dash) from the sidebar. The URL and any custom sidebar name stay the same. Sign in as a Home Assistant administrator to edit the layout under **More → Administration**.

**Full install** is reserved and has no effect. The app you installed determines the edition.

## Everyday use

- Open **More → Administration → Edit layout** on the panel you want to change. Tap a tab in the live preview to work on its devices. This leaves the saved starting tab in place.
- In **Device to add**, type a few letters of the tile name, Home Assistant name or entity ID. You can reuse an existing device on another compatible tab. A new light named Front Door Light starts as Front Door. Edit the name to change it.
- Under **More → This Device → Display mode**, phones start with **Follow device**. View Kiosk and View Managed start with **Sunrise and sunset**. Updates retain the saved mode when using the same Home Assistant address.

- Each Area panel has one set of actions above the tabs. Under **Edit layout → Layout**, choose **Actions** to edit them for the whole panel. Choose **Devices** to edit the tiles on a specific tab. Switching tabs only changes the devices.
- In **Edit layout → Site settings → Panel defaults**, choose **Default tile height**. **Variable** lets smaller device tiles stack beside taller controls and keeps the existing layout. **Fixed** aligns each row to its tallest tile.
- In **Layout → Devices**, choose a device tab and set **Tile height**. The choice only affects that tab. The whole-house Home grid has its own choice. Select **Site default** to follow the site again. Tap the info button for an explanation and check the preview before saving.

- In **More → Home Settings**, administrators can change the weekly **Phase Schedule** and edit **Phases & Modes**. Select another phase or mode before removing the active one. Renames keep weekly times. New phases start with all days skipped. Review your own automations after renaming entries.
- The scheduler restores your lists on startup and applies automatic transitions such as Morning → Day → Evening → Night. The SmartQasa theme is available for you to select. Your personal dashboard and appearance choices stay in place.
- Home Assistant checks your signed-in account. General file operations and layout, schedule and scene edits require administrator access. An optional Admin PIN unlocks Portal controls for one hour across displays. It does not grant Home Assistant permissions. An administrator can set or change the PIN over HTTPS in **More → Administration**. Changing it or restarting Core ends the session.
- Suite maintains the Lucide integration and its 2,458 icons. If the log requests setup, enable the existing entry or select **Settings → Devices & services → Add integration → Lucide Icons** once. Reload your browser and try `lucide:sofa`.

## Assist and motion

Tap **Assist** in the dock to try voice control with a compatible View client or supported browser over HTTPS. Allow microphone access and choose a Home Assistant voice pipeline with speech recognition. Wait for **Listening** and say “Add milk to my shopping list.”

With microphone access granted, Portal can listen for another request after a successful reply. This requires an updated View app or a supported browser over HTTPS. The microphone reopens when the spoken reply ends, or as soon as the answer appears if spoken replies are turned off. In the updated View app, **Listening for more…** appears once the microphone is recording. Start speaking within eight seconds. You can say “Okay, turn them off” to follow up on a light command. Saying “Okay” alone ends the conversation. After “Turn on the Office lights,” try “Dim them to 30 percent.” Silence or an unrecognized phrase closes the conversation. You can make up to five follow-up requests in three minutes.

Your Assist speech provider processes audio while Portal is listening. Nearby speech can sound like a command. Tap **Dismiss voice** to end the conversation.

On a tablet, say “Set a timer called Pasta for ten minutes.” When Portal listens again, try “And set a tea timer for two minutes.” Both named timers appear in that tablet’s Clock. Say “Cancel the pasta timer” to remove just that timer. If more than one matches, Portal lists them. Say the number, or say “Cancel” to keep all of them. Keep Portal open on the tablet for the alerts.

Tap the speaker in the voice window to adjust or mute sound. In View Kiosk and View Managed, **Media volume** follows the tablet’s volume buttons and controls all media on the current output, including a speaker dock. Opening the slider leaves the level unchanged. With an updated View app or a supported browser, the follow-up countdown pauses while you adjust the volume. When listening resumes, you have eight seconds to speak. Personal View and browsers remember a separate level for spoken replies. Written answers remain visible when muted. Room speakers and Clock settings stay separate.

When an administrator selects **Save** in the layout editor, connected displays using that layout load the changes automatically. An open dialog, voice session, full-screen panel or pending edit can finish first. Displays check for missed changes when they reconnect.

To control motion automation in an Area, open **Edit layout**, select the Area and choose **Layout → Motion automation**. Pair a sensor and automation, then save. Tap the motion icon to pause or resume the automation. The sensor keeps reporting.

## View and compact tablets

Suite includes **SmartQasa View 0.10.0** for optional device registration. In Home Assistant, open **Settings → Devices & services** and add SmartQasa View if it is missing. Sign in on the device and choose **Register device** in View settings. Your existing Home Assistant dashboard and Mobile App registrations can stay in place.

**Android notification commands.** With the updated View app and integration, use the device’s `notify.view_…` action. Put `command_update_sensors` or `request_location_update` in `message`. The other supported messages are `command_high_accuracy_mode`, `command_persistent_connection` and, for tablets, `command_volume_level`, `command_screen_brightness_level` and `command_screen_on`. See [View examples and permissions](https://github.com/smartqasa/view-android/blob/main/docs/notifications.md#use-android-notification-commands). Plain `notify.send_message` always sends text.

**Android devices.** Update View on enrolled tablets before restarting Home Assistant. The corrected Android app retries its connection while the integration starts. On protected Managed tablets, the PIN-unlocked permission review can open Android’s microphone prompt while kiosk protection stays on.

**Android permissions.** In View Kiosk or View Managed, unlock View settings and open **Permissions → Request all permissions**. Approve or decline Android prompts. For a blocked prompt, open the app’s settings from the review. Return to View to resume kiosk protection. Location sharing and remote controls are separate choices.

**Home notifications.** Update the Android app and reconnect it to this home. Enable **Home notifications** in View and allow Android notifications. Use `notify.send_message` for plain text. For rich alerts, choose the device’s `notify.view_…` action. You can add a countdown, progress bar, formatting or an icon. To stop current and queued spoken notifications on that device, send `command_stop_tts` as the message through the same action.

When someone swipes away a rich alert, a connected device can send `mobile_app_notification_cleared` to Home Assistant. Filter by `device_id` and use a unique `tag` to identify the alert. Dismissal does not confirm that anyone read it. See [notification examples](https://github.com/smartqasa/view-android/blob/efa409c9621e61439c2fb4009336a52176ea04e3/docs/notifications.md).

The View Kiosk and View Managed apps use the tablet layout even on small screens. Your Android settings control rotation. To display the battery percentage on an unplugged tablet, open **More → Administration → Edit layout → Home → Top bar**, select **Battery** and save. The reading comes from the tablet and does not require sharing diagnostics.

### Set up your device

- View Kiosk lets you choose View as the Android Home app during setup or keep your current launcher. You can change it later in View settings.
- For optional background reports, open **View settings → Settings → Status and location** in View. Enable **Share with this home** and **Background sensor updates**. Once the device checks in, open its Home Assistant device page to set **Sensor update frequency**, request a reading with **Update sensors now** or check **Last sensor update**. Android can delay scheduled reports.
- For room commands, assign the registered device to its Home Assistant area. Open **View settings → Settings → Assist** and enable **Use this device’s area**.
- To check the route, sign-in and registration, open **View settings → Connection and diagnostics → Test connection**. For a device with an NFC reader, use **View settings → NFC tags** to scan or write Home Assistant tags. Scanning a tag can run an automation immediately.
- To configure Android Auto, sign in to Home Assistant as an administrator and open **SmartQasa View** from the sidebar. Select a personal phone, choose **Driving tabs**, add controls and review **Car preview** before selecting **Save layout**. When app lock is enabled, Android Auto stays blocked unless you allow access for this home. Anyone with access to the connected car screen can then use the saved controls.

## Updates and recovery

Use **Settings → Updates**. Updating a running app can apply changes immediately. To choose when this happens, stop the app first and start it when ready. Existing Suite apps use separate installation records even when they share paths. Arrange any change of edition manually.

Starting the app restores missing or edited files at its installation paths. Suite keeps your layout and UI automations, scripts and scenes. It can update older Essentials references in active YAML and the Portal layout. If `reference_files` appears in the log, review external dashboards, templates and voice routines for older references. Allow configuration checks and Core restarts to finish.

If the installer rolls back, fix the problem reported in **Log**. To retry the same release, enter the logged **Recovery ID**, restart the app and clear the option after success.
