# SmartQasa Suite Pro Beta

This is the full Pro preview, previously named **SmartQasa Suite (BETA)**. Its Home Assistant identity remains `smartqasa_suite_beta`. Existing beta installations continue on the same Pro channel. No reinstall is needed for this name change.

Use this app to test managed features before they reach **SmartQasa Suite Pro**. The separate **SmartQasa Suite Beta** previews Community. Choose one app per system.

## Before starting

The image is publicly downloadable. Managed monitoring requires configuration for your installation.

- Supply `monitor_auth_token` in Home Assistant secrets as the complete monitoring authorization header. Configure `input_text.site_id`, Watchman and `notify.smartqasa_support`. Keep credentials out of public web files. Review notification destinations and all equipment targets.
- With a configured site ID, the system sends the site identifier, version, backup status, performance and UPS information to SmartQasa monitoring on startup, every five minutes and on selected UPS changes. Watchman reports include missing entities and actions at startup, 07:30 and 19:30 local time. Review battery, unavailable entity and UPS support alerts. The critical UPS blueprint can shut down the host.
- The nine installed packages include a recorder policy with 30 days of history, automatic purge and repack, and exclusions. Review existing recorder settings first. Scheduled maintenance runs a backup at 03:00 local time. Manual backup, Core restart and host reboot require administrator access.
- Review installer policies, system dashboard defaults and screensaver settings before opening Portal on a tablet. The shade timeout stops `cover.all_window_shades` after 90 seconds of continuous movement. Portal updates can refresh browsers.

## Install and verify

1. Use Home Assistant OS on AMD64 or ARM64 with Core 2026.10.1 or later. Back up the configuration and app data. Keep customizations outside the paths shipped by Suite. Run only one Suite app on a system.
2. Choose **Install**. Home Assistant downloads the image for this system and leaves the app stopped.
3. Choose **Start** when a Core restart is convenient. Suite registers packages under `/config/smartqasa/packages/`, checks configuration and can restart Core. The installer saves recovery copies before replacing files.
4. Open **Log** and look for `installed` or `current`. Open **Portal** (formerly Dash) from the sidebar. The dashboard keeps the same URL and any custom sidebar name. Sign in as a Home Assistant administrator to edit the layout under **More → Administration**.

**Full install** is reserved and has no effect. The app you installed determines the edition.

## Everyday use

- Any signed-in resident can open **More → Home Settings** without Admin Mode. In **Background**, switch between **Panel** and **Screensaver** and choose an image for each. Choose **Default**, **Christmas**, **Celebration**, **Coast**, **Pines** or **Skyline**. Select **Default** to restore the original appearance. The artwork works offline and follows each display’s light or dark mode. **Save** applies the choices to displays that inherit Home settings.
- In **Tile Opacity**, set a percentage for each mode. Lower values reveal more of the background. The range is 50% to 100%, with defaults of 75% for dark mode and 80% for light mode.
- In **More → Home Settings**, administrators can change the weekly **Phase Schedule** and edit **Phases & Modes**. Select another phase or mode before removing the active one. Renames keep weekly times. New phases start with all days skipped. Review your own automations after renaming entries.
- On startup, Suite restores your lists and keeps an early phase choice until the next scheduled change. If a later phase was due while offline, Suite selects it without pressing the phase button. Automations that follow the phase directly can still run. The SmartQasa theme is available for you to select. Your personal dashboard and appearance choices stay in place.
- Home Assistant checks your signed-in account. General file operations, layout changes and schedule edits require administrator access. An optional Admin PIN unlocks Portal controls for one hour across displays. It does not grant Home Assistant permissions. An administrator can set or change the PIN over HTTPS in **More → Administration**. Changing it or restarting Core ends the session.
- Suite maintains the Lucide integration and its 2,458 icons. If the log requests setup, enable the existing entry or select **Settings → Devices & services → Add integration → Lucide Icons** once. Reload your browser and try `lucide:sofa`.

### Edit a saved scene

Tap a scene in **Home → Scenes** or in a room to activate it. To edit a saved scene, open **More → Home Settings → Scene Edit**. You need read and control access to the scene and its devices. Home Assistant checks permissions again when you save. Site restrictions still apply. Admin Mode is optional.

1. Find a scene and select it. Confirm **Preview & Edit** when you are ready for the available devices to change to their saved settings.
2. Adjust the devices using their usual controls.
3. Choose one of the following actions.

- **Discard** restores the earlier settings without saving.
- **Save** stores your changes and restores the earlier device settings.
- **Save & Activate** stores your changes and leaves the updated scene running. All its devices must be available.

After **Discard** or **Save**, check the result for any devices Portal could not restore.

Administrators can also hold a scene for one second in Scene Edit or press Shift+Enter and confirm to capture current device settings without activating the scene.

### Portal layout and tablet power

- Open **More → Administration → Edit layout** on the panel you want to change. Tap a tab in the live preview to work on its devices. This leaves the saved starting tab in place.
- In **Device to add**, type a few letters of the tile name, Home Assistant name or entity ID. You can reuse an existing device on another compatible tab. A new light named Front Door Light starts as Front Door. Edit the name to change it.
- Open **More → This Device → Appearance** to see the shared settings. Turn off **Inherit Home settings** to copy the current choices to this display. You can then choose a panel background, a screensaver background and separate dark and light tile opacity levels. Changes take effect immediately on this device. Turning inheritance back on clears the local choices.
- Choose **More → This Device → Startup & Display → Home Area** to start on Home or in a specific room.
- Under **More → This Device → Startup & Display → Display mode**, phones start with **Follow device**. View Kiosk and View Managed start with **Sunrise and sunset**. Updates retain the saved mode when using the same Home Assistant address.

- Each Area panel has one set of actions above the tabs. Under **Edit layout → Layout**, choose **Actions** to edit them for the whole panel. Choose **Devices** to edit the tiles on a specific tab. Switching tabs only changes the devices.
- In **Edit layout → Site settings → Panel defaults**, choose **Default tile height**. **Variable** lets smaller device tiles stack beside taller controls and keeps the existing layout. **Fixed** aligns each row to its tallest tile.
- In **Edit layout**, select an Area and choose a tab in the preview. Open **Layout**. Below **Area sections**, set **Section to edit** to **Devices**. Open **Tab settings** and check the active tab name under **Panel layout**. **Starting tab** sets which tab opens first. A single panel uses **Overview** and has no Starting tab setting.
- Set **Tab columns** to **1**, **2**, **3** or **Site default**, then choose **Tab height**. Existing Area column counts carry over to each tab. Changing one tab leaves the others alone. Even one tile keeps its column width. Three columns require at least 1,000 CSS pixels. Phones always use one column. The whole-house Home grid keeps its own settings.

- For the monitoring ID, use **More → Administration → Site ID** under **System**. Only a Home Assistant administrator can edit it. Use the ID assigned by monitoring. Anyone with permission to control the dedication helper can change **Design Dedication** under **More → Home Settings** without Admin Mode.
- In the Portal editor, open **Home → Top bar**. The default order is Open windows, Open doors, Open garages, Unlocked doors, Battery, Weather and Clock. Saved lists keep their selections and order. Check **Battery** to add it, then drag it to the desired position and save.
- Compatible View Managed and View Kiosk builds can display the local battery reading when the tablet is unplugged. Status sharing is optional. Below 20%, the icon pulses in rose or stays rose with reduced motion enabled. The percentage remains steady. The native low-battery warning works independently.
- Add an individual water heater to Overview or a custom tab. Existing configured Water Heaters tabs still work.
- For an installed Android app, select a panel in **Edit layout → Layout → Actions**. Choose **Android app → Add action**, name it and paste a View app link or enter the package and optional launcher activity. Save the layout. A tap opens the app on that device in a compatible View, View Kiosk or View Managed client.

### Assist and motion

Tap **Assist** in the dock to try voice control. Allow microphone access on the device and use a Home Assistant voice pipeline with speech recognition. The prototype works in a compatible View app or a supported browser over HTTPS. On the first tap, a short chime plays when the microphone starts listening. It follows the current volume and mute settings. Wait for **Listening** and say “Add milk to my shopping list.” Tap the microphone again to stop listening. Home Assistant and your speech provider apply their own retention settings.

With microphone access granted, Portal can listen for another request after a successful reply. This requires an updated View app or a supported browser over HTTPS. The microphone reopens when the spoken reply ends, or as soon as the answer appears if spoken replies are turned off. In the updated View app, **Listening for more…** appears once the microphone is recording. Start speaking within eight seconds. You can say “Okay, turn them off” to follow up on a light command. Saying “Okay” alone ends the conversation. After “Turn on the Office lights,” try “Dim them to 30 percent.” Silence or an unrecognized phrase closes the conversation. You can make up to five follow-up requests in three minutes.

To add one item to the shared Portal shopping list, say “Can you please add milk to the shopping list?” Request each item separately.

To play music in two Sonos rooms, say “Play jazz in Kitchen.” After playback is confirmed, wait for **Listening for more…** and say “Add the Veranda too.” Use the room names configured in your home. If Portal cannot confirm the change, check **Music → Speakers** before trying again.

Your Assist speech provider processes audio while Portal is listening. Nearby speech can sound like a command. Tap **Dismiss voice** to end the conversation.

On a tablet, “Set an alarm for ten minutes” starts an alert-only timer in Portal. If you request an alarm for a specific time, Portal sends it to Assist. Voice timers never enable oven control.

For a named timer, say “Set a timer called Pasta for ten minutes.” When Portal listens again, try “And set a tea timer for two minutes.” Both named timers appear in that tablet’s Clock. Say “Cancel the pasta timer” to remove just that timer. If more than one matches, Portal lists them. Say the number, or say “Cancel” to keep all of them. Keep Portal open on the tablet for the alerts.

Tap the speaker in the voice window to adjust or mute sound. In View Kiosk and View Managed, **Media volume** follows the tablet’s volume buttons and controls all media on the current output, including a speaker dock. Opening the slider leaves the level unchanged. With an updated View app or a supported browser, the follow-up countdown pauses while you adjust the volume. When listening resumes, you have eight seconds to speak. Personal View and browsers remember a separate level for spoken replies. Written answers remain visible when muted. Room speakers and Clock settings stay separate.

When an administrator selects **Save** in the layout editor, connected displays using that layout load the changes automatically. An open dialog, voice session, full-screen panel or pending edit can finish first. Displays check for missed changes when they reconnect.

To add a motion control in **Edit layout**, select an Area, open **Layout → Motion automation**, choose a sensor and the automation to pair with it, then save. Tapping the motion icon pauses or resumes the automation. The sensor continues to report motion.

### Sonos line-in groups

If a Sonos device is configured only as a line-in source, choose a speaker playing that source and open **Music → Speakers**. Add or remove rooms, then tap **Apply**. You can remove the last room. The input device stays out of the speaker list and group volume.

Portal waits for Sonos to confirm the group before continuing. If a group changes while you are editing it, review the current speakers before trying again.

### Music Assistant playlists

The Music tabs and scrolling list share a background that matches the player. To adjust the opacity of both cards along with other tiles, open **More → Home Settings → Tile Opacity**. Light and dark modes have separate settings.

Open **Music → Sources** and tap the circular arrow next to a supported account to sync its playlists. If you are viewing that account’s playlists, Portal refreshes the list when the sync finishes. You can leave playlists unstarred and still see which Spotify account they belong to in **Discover** and **Sources**.

To enable household playlist sync with the official local Music Assistant app, sign in as an administrator of both Home Assistant and Music Assistant. In **Developer tools → Actions**, run **HA Utilities → Connect playlist sync** with a Music Assistant player on that server. Home Assistant stores a revocable Music Assistant administrator token privately. Tablets keep their existing roles and never receive this token. To revoke the connection, run the same action for that server with **Disconnect** on.

Signed-in residents can sync playlists only for sources they can see using a player they can control. Music Assistant administrators can also open the account and select **Sync Now** for all supported library categories.

### Thermostat Manager

Adjusting a thermostat’s mode or target at the wall or in Portal pauses automatic control for that thermostat for six hours from the last adjustment. Changing either end of a Heat/Cool range also counts. Entering **Night** clears earlier holds. You can start a new hold during Night. Home Assistant restarts preserve active holds.

When a hold ends, Thermostat Manager checks the outdoor temperature, phase and site mode again. **Disable During Guest Mode** takes priority, so the automation skips that thermostat while Guest is active. It also skips adjustments during Entertain.

A thermostat’s built-in schedule can look like a manual adjustment if the device reports a new target without its source. Changes in measured room temperature or heating and cooling activity alone leave the schedule running.

### Door and window sensors

Choose the door and window sensor sources under **Home → Top bar**. Tap an open indicator on a tablet to see individual sensors. Open doors and windows have highlighted icons, closed contacts have muted outlines, and unavailable contacts have warning icons. The list updates automatically.

### Home Connect oven

1. Open **More → Administration → Edit layout**. For an Area shortcut, select the Area, open **Layout → Actions** and choose **Oven** with the appliance name. Add the action and save. For a device tile on Home or an Area, use **Layout → Devices** and add **Oven controls**. Existing sensor tiles stay read-only.
2. Open the Oven action or tile. Turn on the oven if needed. When it is ready, choose a cooking program. Portal reads its temperature limits from Home Connect. Choosing a program and adjusting the plan on this display leave the oven unchanged.
3. **Inside oven** shows the measured temperature. To change **Planned temperature**, choose a preset, tap **−** or **+**, or tap the number and type a value. Stay within the range shown.
4. **Cook time** starts off. If supported, enter a duration and tap **Set** to include it. Set the duration to zero to turn it off again.
5. Review the program, temperature and any cook time on the **Preheat** button. Tap it only when you want to start heating. Home Assistant checks access, the oven’s readiness, door, locks, remote start and program limits again. It sends the program and temperature together and includes a duration only if you set one. If Portal cannot confirm the start, check the oven before trying again. Portal never retries automatically.
6. During cooking, **Set temperature** changes the active program’s target without restarting the program. Use **Pause**, **Resume** or **Stop** when supported.

The popup closes five minutes after the last touch, scroll or keyboard interaction. Oven readings do not extend the time. The Portal screensaver waits while the popup is open. Closing it does not stop a running oven.

### Timers and oven control

1. As an administrator, open **Edit layout → Site settings → Timers → Associated ovens**. Select the ovens that Clock can use. An empty list uses the current Area’s Oven action. Without either choice, Clock offers regular timers only. An unavailable oven in the list never redirects to a different oven.
2. Open **Clock → Timers** or choose **Set timer** in the Oven popup. **Automatic stop is off by default.** To stop a running program at the end of a timer, enable **Stop heating when timer ends** and select the intended oven if there is a choice. The timer stays linked to that oven when you change Areas.
3. **+5 min** extends both the alert and the scheduled stop. **Cancel timer** leaves the oven running.

Keep Portal open for the sound. Home Assistant handles the stop separately and must stay online and connected to the oven. Pausing or changing the program, losing contact with the oven or restarting Home Assistant clears automatic stop. If Portal says **Check oven**, verify the oven directly.

## Portal screensaver

The clock, weather and dedication move together across the available screen space on every background. The edges stay clear even as the size of the readout changes.

Open **More → Administration → Edit layout → Site settings → Screensaver**. Preview the layout, then **Save**. These settings provide the defaults for displays using this Portal layout.

- **Start after** sets the inactivity delay. Choose 1, 2, 5, 10, 15, 30 or 60 minutes, or **Never**. The default is five minutes.
- **Wake on motion** defaults to Normal. Low requires more movement. High responds to smaller changes. Choose **Off · Touch only** to disable motion wake. The first tap wakes the screen without pressing a control. Motion requires **Device settings → Wake on motion** in View and camera permission. Portal receives a local motion signal without images.
- Choose 12-hour, 24-hour or hidden **Clock** and select the date, weather icon, temperature, humidity and **Design Dedication** separately. **Site settings → Weather** supplies current conditions. The dedication uses **More → Home Settings**. Hiding it here leaves the text intact.

On a compatible View Kiosk or View Managed tablet, open **More → This Device → Screensaver**. **Start after** and **Wake on motion** each list **Inherit** first, with the current site value. Choose a different value to override just that setting on this tablet. Changes apply immediately. Select **Inherit** again to follow future site changes. The items shown on the screensaver stay shared. Choose a background for this display in **Appearance**.

Portal manages the timer and wake behavior on compatible View Managed and View Kiosk builds. A compatible View client can request a return to the dashboard even with motion wake off. Install this Suite update first. Older clients control their own timing. New View Managed builds have no separate offline clock. Personal View and regular browsers do not start the screensaver automatically. With View Managed beta.13 or View Kiosk internal.3 and remote display enabled, **View display** shows **Screensaver** while Portal displays it. Choose **Dashboard** to dismiss it. Portal controls when the screensaver starts.

The screensaver uses live Home Assistant state. The old weather and dedication writers have been retired. Existing files under `www/smartqasa/custom/` stay on disk and may remain publicly readable. Review any other consumers separately.

The upgrade removes unmodified Suite wallpaper and legacy screensaver files when the previous installation identifies them as original. Custom files and previously installed brightness blueprints remain in place. Review any automations that used the retired tablet refresh or reboot scripts. Use the View device page for supported maintenance actions.

## SmartQasa View

Suite manages **SmartQasa View 0.11.0**. Direct registrations from 0.3.x through 0.10.0 keep their device and entity IDs, names, areas and settings. View works independently of Mobile App.

**Android notification commands.** With the updated View app and integration, use the device’s `notify.view_…` action. Put `command_update_sensors` or `request_location_update` in `message`. The other supported messages are `command_high_accuracy_mode`, `command_persistent_connection` and, for tablets, `command_volume_level`, `command_screen_brightness_level` and `command_screen_on`. See [View examples and permissions](https://github.com/smartqasa/view-android/blob/main/docs/notifications.md#use-android-notification-commands). Plain `notify.send_message` always sends text.

**Android devices.** Update View on enrolled tablets before restarting Home Assistant. The corrected Android app retries its connection while the integration starts. On protected Managed tablets, the PIN-unlocked permission review can open Android’s microphone prompt while kiosk protection stays on.

**Android permissions.** In View Kiosk or View Managed, unlock View settings and open **Permissions → Request all permissions**. Approve or decline Android prompts. For a blocked prompt, open the app’s settings from the review. Return to View to resume kiosk protection. Location sharing and remote controls are separate choices.

**Home notifications.** Update the Android app and reconnect it to this home. Enable **Home notifications** in View and allow Android notifications. Use `notify.send_message` for plain text. For rich alerts, choose the device’s `notify.view_…` action. You can add a countdown, progress bar, formatting or an icon. To stop current and queued spoken notifications on that device, send `command_stop_tts` as the message through the same action.

When someone swipes away a rich alert, a connected device can send `mobile_app_notification_cleared` to Home Assistant. Filter by `device_id` and use a unique `tag` to identify the alert. Dismissal does not confirm that anyone read it. See [notification examples](https://github.com/smartqasa/view-android/blob/efa409c9621e61439c2fb4009336a52176ea04e3/docs/notifications.md).

1. Under **Settings → Devices & services**, keep the existing **SmartQasa View** tile. If absent, an administrator can add **SmartQasa View** once per home.
2. For a personal device, install **View** from Google Play. For a dedicated dashboard without Android management, install **View Kiosk** from Google Play. Neither uses a QR code.
3. Only **View Managed** uses QR enrollment. For an unconfigured Android 10+ tablet, a Home Assistant administrator can open **More → Administration → Provision Tablet** in Portal. On the Android welcome screen, tap the same spot six times, then scan the [View Managed 0.1.3-beta.1 enrollment code](https://github.com/smartqasa/view-android/releases/tag/v0.1.3-beta.1). This grants Android Device Owner status. Removing management can require a factory reset. Update existing tablets through their original channel without scanning a code.
4. Sign in to the home in the app, name the device and register it explicitly. Open **View settings** in the Home Assistant sidebar or, when hidden in Pro, **More → View settings** if available. The kiosk apps check their local PIN. Starting with View Managed beta.13, View internal.6 and View Kiosk internal.3, the drawer offers **Settings**, **Reload Dashboard** and **Exit View**. Connected Home Assistant administrators or users in active Portal Admin Mode can find **Android Settings** under **Settings → System** when permitted by device policy.
5. Tap the device in **SmartQasa View** to open its page. Check **Last check-in**. Choose permissions in **View settings** on that device. Supported actions appear automatically under **Controls** and **Configuration** on its Home Assistant device page. Location sharing is optional. The tracker is unavailable without a valid fix. Enable notifications on the device to receive **Notifications → Send message** while connected.

**Kiosk settings.** View Kiosk lets you choose View as the Android Home app during setup or keep your current launcher. You can change it later in View settings. On enrolled View Managed tablets, enabling **Kiosk protection** locally sets View as Home unless you turn off **Use View as Home when locking**. If Android cannot confirm the change, View displays a warning. You can confirm protection changes without repeating the PIN while settings are unlocked. Closing settings, leaving View or five minutes of inactivity locks settings again. Turning protection off, installing an update or changing protection remotely leaves the Home app unchanged.

**Updating a tablet.** Install Suite first. Then update the existing app through its update channel. In View Managed, open **View settings → Settings → Software updates** to check for updates. Choose **Update now** when the new version appears. View Managed beta.17 keeps your current settings when you sign back in to the same home. Check any switches that an earlier version reset. The app cannot recover their previous values. If upgrading from beta.14 or earlier, sign in to Home Assistant again on the tablet and review permissions. Keep the existing registration. Open **View settings → Settings → Kiosk protection** to review **Start on boot**. To request a managed update from Home Assistant, first check **Remote updates** on that tablet.

**Brightness and sound.** On a trusted connection, compatible View Managed and View Kiosk builds offer **Brightness** and **Volume** under **More → This Device**. Use HTTPS or select your home network in View for local HTTP. Personal View and ordinary browsers omit these controls.

- **Phase brightness** is on by default. Screen and Screensaver both start at 75% for Morning, 100% for Day, 50% for Evening, 15% for Night and 100% for other phases. A saved off setting or preset is respected. Adjust Screen and Screensaver separately for each phase. Select System at the left edge to follow Android. Portal stores the choices on that device for the current Home Assistant address. A manual brightness override takes precedence until the phase or its setting changes.
- **Volume** uses Android’s Media, Notifications, Alarms and System Sounds levels for all apps and phases. Tap a track to reveal the step buttons. Drag and release to adjust, or tap the speaker to mute where supported. Android may link streams or restrict them during Do Not Disturb.
- Keep Portal open to hear timers and alarms. They use the Alarms channel, including during the Portal screensaver. The Clock volume slider adjusts both chimes within that level. Older clients use browser audio.

**Reading freshness.** Use Last check-in to track the latest report. By default, each retained reading keeps the report time of its last value change. To restore the previous behavior, open **Settings → Devices & services → SmartQasa View → Configure** and enable **Update unchanged readings on every report**.

**Upgrading direct registrations.** Keep the existing integration and devices. View no longer asks for a second set of permissions in Home Assistant. If you never submitted the previous form, supported controls appear automatically. When you submitted the form, it saved every visible unchecked box, including untouched ones. Those actions stay disabled.

- To restore an action, open **Settings → Devices & services → Entities**, include disabled entities in the filter, select the entity, turn on **Enabled** and save. Allow time for reconnection. Check both **Capture screen shot** and **Last dashboard image** for capture, or both **Find my phone** and **Stop ringing** for the finder. Hiding an entity changes visibility only.
- Review existing automations for **Restart View**, **Clear View cache and reload**, **Reboot Android device**, **Find my phone** and **Stop ringing**. Use `button.press` with the exact `entity_id` or an explicit list of button entity IDs. A device, area, label, group or all-buttons target alone cannot trigger these actions.
- **Find my phone** requires a connected client with local permission. Ringing raises alarm volume to maximum. Older clients including beta.10 check that permission on the device, so a button can appear available even when the device will decline. On beta.10, reboot requires Android Device Owner and **Remote maintenance**. On View Managed beta.11, finder and reboot use separate permissions. Some options start selected when registering the first home on a managed tablet. Review these on the tablet before saving. Existing opt-outs stay off. Updating Suite grants no new device permissions.

**Upgrading from 0.2.2** requires compatible clients. Record old IDs and references before updating. Older Mobile App clients cannot register directly. The first start removes View shortcuts and controls while preserving Mobile App registrations. Register each device in View, then check areas, permissions, people, dashboards, scripts and automations. Update old tracker and notification targets manually. Leave official Companion registrations in place.

- **Kiosk administration** requires status sharing, a fresh Kiosk report and local permission for the requested control. Phone devices keep personal features.
- **Kiosk Mode** is for eligible View Managed tablets. Set a PIN, verify local recovery, enable status sharing and grant the tablet's separate permission for remote Kiosk protection. A Home Assistant administrator can then operate the switch directly on that one device. Turning it off releases the Android restriction without changing the PIN or app. A fresh reading shows the actual state even if remote changes are blocked.
- **Automatic updates** controls overnight updates on compatible managed tablets. Allow **Remote updates** and wait for the reported setting to change. Google Play handles updates to View and View Kiosk.
- Unused Finder and GPS entities may move to **Disabled entities** when the device explicitly reports those features off. On supported tablets the old View timer and Assistant volume slider retire when their replacements are reported. Previous opt-outs and names are preserved.
- For **Capture screen shot**, use a compatible kiosk with the dashboard visible. Allow **Capture screen shot** (previously **Dashboard capture**) in **View settings**. As a Home Assistant administrator, press **Capture screen shot** directly on one device page and check the timestamp on **Last dashboard image**. Allow up to 30 seconds. If a request fails, the previous image may remain visible. Keep the image link private.

### Show camera on selected tablets

In a Home Assistant automation, choose **SmartQasa View → Show camera**. Select the registered tablets and one camera. For a doorbell, you might trigger the automation when its person sensor turns on.

- Use a compatible View app with Portal open, remote display access enabled and a live connection to this home. A disconnected tablet misses the alert. Wake dismisses the Portal screensaver. It cannot turn on a sleeping or locked Android device.
- Set the inactivity period from 5 to 300 seconds. The default is 30 seconds. Touching the video or using the controls restarts the countdown on that tablet. A compatible tablet chimes when the alert opens, subject to Android notification volume and Do Not Disturb. A new detection on the same camera restarts the countdown without another chime. Use full screen if you prefer.
- The stream starts muted. Tap **Listen** to hear the camera. Tap the slider below the video to see the current level and the **−** and **+** controls. Drag or use those controls to adjust Android media volume on the tablet, including other media. Moving the slider leaves the camera’s mute setting and the notification chime volume unchanged. **Mute** silences only the camera. If the tablet cannot report its volume while waking, Portal checks again without repeating a volume change. Tap **Talk** for two-way audio. Talk needs microphone access, a compatible View client and a WebRTC camera that supports two-way audio. If needed, enable **Two-way audio** in Home Assistant Labs. Closing the alert stops the stream and microphone.
- The optional lock must be available. Both the caller and tablet account need access to the camera and selected lock. The alert never operates a lock on its own. During live video, tap **Unlock**, check the door name and tap **Confirm**. Tap **Cancel** to leave the lock unchanged. Groups and locks requiring a code are excluded.

### Phone sensors

Open **Settings → Devices & services → SmartQasa View** and select your
phone. Expand the disabled entities in **Sensors** and **Diagnostic**.
View lists 32 optional sensors and 113 optional diagnostics on an
identified personal Android phone, even when sharing is off. The page
also includes the existing View diagnostics and device tracker.
Keep your existing registration. Older clients must have reported Phone
mode at least once. Tablets keep their own controls.

In personal View, open **View settings → Settings → Status and location →
Phone sensors**. Select the readings for this home and turn on **Share
with this home**. New readings start off. View keeps existing choices.
Enabling a row in Home Assistant alone cannot start collection. If you
manually disabled an entity in Home Assistant, enable it there as well.

**Geocoded location** shows an address when available. The GPS device
tracker has a separate location setting. Other readings can depend on
Android permissions, hardware, a connected car or Health Connect data.
Older apps can send only the readings they support.

Open View to refresh readings. To share readings while the dashboard is closed, turn on **Background sensor updates** under **View settings → Settings → Status and location** on a compatible client. Android can delay scheduled updates. On the Home Assistant device page, check **Last sensor update** and **Last update trigger** for the latest accepted sample. **Reported at** shows when the home received the current value by default.
A value can remain visible while View is in the background. Turning off
sharing clears the shared readings when the home receives the change.
Home Assistant history follows its retention policy.

On upgrade, the original tablet-only capture and maintenance indicators
on a phone move to the disabled list if they still have default settings.
You can re-enable them on the entity page.

### Android Auto, connection checks and NFC

- To edit the Android Auto layout for a personal phone, open **SmartQasa View** in the Home Assistant sidebar as an administrator. Choose the phone, set up its driving tabs and controls, then preview and save. View Kiosk and View Managed do not use Android Auto.
- On a compatible client, open **View settings → Connection and diagnostics → Test connection** to check the route, sign-in and registration.
- On an NFC-equipped device, use **View settings → NFC tags** to write or scan Home Assistant tags. A scan can trigger an automation immediately.

### Device info and battery history

**Device info → Firmware** shows the last installed View version confirmed by the device. An available download alone never changes it. After upgrading Suite, allow the app to send a fresh report. View Managed beta.11, View internal.4 and View Kiosk internal.1 use normal shared status. View Managed beta.12, View internal.5 and View Kiosk internal.2 can also report the installed version alone on reconnect with **Share with this home** off. That report grants no permissions.

Home Assistant can keep the last shared battery percentage and charging state across inactivity and restarts. Check **Reported at** before treating these as current. Turning off sharing clears them when Home Assistant receives the withdrawal, which can take until the next connection. Older clients can also send a withdrawal when backgrounded. A new report that omits a reading clears it. Live status and related control permissions still expire after seven minutes.

### View apps

Local launch shortcuts work with View internal.5, View Kiosk internal.2 and View Managed beta.12. Starting with View internal.6, View Kiosk internal.3 and View Managed beta.13, tap a configured shortcut to open the installed app directly. Earlier clients can require **Apps → Add app** on the device. Remote installation and removal require View Managed beta.12 or a compatible later build on an Android Device Owner tablet. The Play apps cannot manage APKs. Keep the dashboard open. Review **Remote app management** under **Apps** in View settings for this home. It can start selected on a new eligible tablet. Status sharing is optional.

Sign in as a Home Assistant administrator and open **More → Administration → View apps** or the **View apps** sidebar entry. A Portal PIN alone cannot open it. Prefer verified HTTPS.

For **trusted local HTTP**, select the trusted home network and enable **Local HTTP access** under **Remote administration** before turning on **Remote app management**. If app management is already enabled for HTTPS, turn it off and back on to include local access. Connect directly by private address or a `.local` name. Only tablets with a signed local connection appear over HTTP. Use verified HTTPS for proxies and external connections.

The tablet remembers the home’s signing key on first local use. If it changes, check the server before restoring the original key or registering again. HTTP leaves logins, browser requests and app details unencrypted. Someone intercepting that traffic could read sessions or alter an administrator’s request.

- **Install or update.** Select one tablet. Paste a public HTTPS link to a signed APK from a trusted publisher and press **Install**. Use a direct link ending in `.apk` without credentials, query or fragment. The limit is 200 MiB. Check the version confirmed by Android.
- **Uninstall.** On the selected tablet, request **Show eligible apps**. Check the name, package and version in the temporary list. **Uninstall from tablet** immediately requests removal of the selected app and deletion of its local data.

The panel keeps no catalog. It cannot launch apps or update View itself.

## Updates and recovery

Use **Settings → Updates**. Updating a running app can apply changes immediately. To choose when this happens, stop the app first and start it when ready. Existing Suite apps use separate installation records even when they share paths. Arrange any change of edition manually.

Starting the app restores missing or edited files at its installation paths. Suite keeps your layout and UI automations, scripts and scenes. It can update older Essentials references in active YAML and the Portal layout. If `reference_files` appears in the log, review external dashboards, templates and voice routines for older references. Allow configuration checks and Core restarts to finish.

If the installer rolls back, fix the problem reported in **Log**. To retry the same release, enter the logged **Recovery ID**, restart the app and clear the option after success.
