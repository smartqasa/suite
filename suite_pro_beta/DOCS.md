# Suite Pro Beta

Use this release to test managed features before they reach **Suite Pro**. Install only one Suite app per system.

## Before starting

The image is publicly downloadable. Managed monitoring requires configuration for your installation.

- Supply `monitor_auth_token` in Home Assistant secrets as the complete monitoring authorization header. Configure `input_text.site_id`, Watchman and `notify.smartqasa_support`. Keep credentials out of public web files. Review notification destinations and all equipment targets.
- With a configured site ID, the system sends the site identifier, version, backup status, performance and UPS information to SmartQasa monitoring on startup, every five minutes and on selected UPS changes. Watchman reports include missing entities and actions at startup, 07:30 and 19:30 local time. Review battery, unavailable entity and UPS support alerts. The critical UPS blueprint can shut down the host.
- The nine installed packages include a recorder policy with 30 days of history, automatic purge and repack, and exclusions. Review existing recorder settings first. Scheduled maintenance runs a backup at 03:00 local time. Manual backup, Core restart and host reboot require administrator access.
- Review installer policies, system dashboard defaults and screensaver settings before opening Portal on a tablet. The shade timeout stops `cover.all_window_shades` after 90 seconds of continuous movement. Portal updates can refresh browsers.

## Install and verify

**Before you start**, make a full backup including app data. This release expects current Portal paths and settings. It does not convert earlier layouts, panel registrations, inventories or PIN storage. Review an existing installation before switching. The Portal sidebar opens `/smartqasa-portal`. Update saved links and check display startup settings. The private layout is `/config/smartqasa/frontend/portal.json`. A new installation starts with an empty Home panel when the file is absent.

1. Use Home Assistant OS on AMD64 or ARM64 with Core 2026.10.1 or later. Back up the configuration and app data. Keep customizations outside the paths shipped by Suite. Run only one Suite app on a system.
2. Choose **Install**. Home Assistant downloads the image for this system and leaves the app stopped.
3. Choose **Start** when a Core restart is convenient. Suite registers packages under `/config/smartqasa/packages/`, checks configuration and can restart Core. The installer saves recovery copies before replacing files.
4. Open **Log** and look for `installed` or `current`. Open **Portal** from the sidebar. Sign in as a Home Assistant administrator to edit the layout under **More → Administration**.

**Full install** is reserved and has no effect. The app you installed determines the edition.

## Everyday use

Open **Recipes** to add a recipe or review an import. Check the ingredients and steps before saving. External photo processing requires your approval.

- Any signed-in resident can open **More → Home Settings → Background** without Admin Mode. Choose **Holiday**, **Celebration**, **Coast**, **Pines** or **Skyline** for each tab. Holiday was previously called Christmas. Select **Default** to restore the original appearance. The artwork works offline and follows each display’s light or dark mode.
- **Panel** and **Screensaver** have independent **Animate** switches. Each new selection starts still. To animate just the screensaver, choose an illustrated background on the **Screensaver** tab, turn on **Animate** there and leave it off on **Panel**. **Save** applies both choices to displays that inherit Home settings.
- Animation pauses only when the display reports battery power. View Kiosk checks whether the tablet is plugged in. Browsers use the Battery Status API when available. If the power source is unknown, animation runs. Reduced motion and reduced transparency still keep the artwork static.
- In **Tile Opacity**, set a percentage for each mode. Lower values reveal more of the background. The range is 50% to 100%, with defaults of 75% for dark mode and 80% for light mode.
- In **More → Home Settings**, administrators can change the weekly **Phase Schedule** and edit **Phases & Modes**. Select another phase or mode before removing the active one. Renames keep weekly times. New phases start with all days skipped. Review your own automations after renaming entries.
- On startup, Suite restores your lists and keeps an early phase choice until the next scheduled change. If a later phase was due while offline, Suite selects it without pressing the phase button. Automations that follow the phase directly can still run. The SmartQasa theme is available for you to select. Your personal dashboard and appearance choices stay in place.
- Home Assistant administrators can select **More → Administration → Maintenance → Refresh all browsers** and confirm to reload Portal on every display at the site. Each visible display starts a 15-second countdown once open dialogs close. To clear the cache and reload only the current display, select **Clear cache and refresh** under **This device**.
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
- Open **More → This Device → Appearance** to see the shared settings. Turn off **Inherit Home settings** to copy the current choices to this display. You can then choose a background and animation setting for each tab, plus separate tile opacity levels for dark and light modes. Changes take effect immediately on this device. Turning inheritance back on clears the local choices.
- Choose **More → This Device → Startup & Display → Home Area** to start on Home or in a specific room.
- Under **More → This Device → Startup & Display → Display mode**, phones start with **Follow device**. View Kiosk starts with **Sunrise and sunset**. Updates retain the saved mode when using the same Home Assistant address.

- Each Area panel has one set of actions above the tabs. Under **Edit layout → Layout**, choose **Actions** to edit them for the whole panel. Choose **Devices** to edit the tiles on a specific tab. Switching tabs only changes the devices.
- In **Edit layout → Site settings → Panel defaults**, choose **Default tile height**. **Variable** lets smaller device tiles stack beside taller controls and keeps the existing layout. **Fixed** aligns each row to its tallest tile.
- In **Edit layout**, select an Area and choose a tab in the preview. Open **Layout**. Below **Area sections**, set **Section to edit** to **Devices**. Open **Tab settings** and check the active tab name under **Panel layout**. **Starting tab** sets which tab opens first. A single panel uses **Overview** and has no Starting tab setting.
- Set **Tab columns** to **1**, **2**, **3** or **Site default**, then choose **Tab height**. Existing Area column counts carry over to each tab. Changing one tab leaves the others alone. Even one tile keeps its column width. Three columns require at least 1,000 CSS pixels. Phones always use one column. The whole-house Home grid keeps its own settings.

- For the monitoring ID, use **More → Administration → Site ID** under **System**. Only a Home Assistant administrator can edit it. Use the ID assigned by monitoring. Anyone with permission to control the dedication helper can change **Design Dedication** under **More → Home Settings** without Admin Mode.
- In the Portal editor, open **Home → Top bar**. The default order is Open windows, Open doors, Open garages, Unlocked doors, Battery, Weather and Clock. Saved lists keep their selections and order. Check **Battery** to add it, then drag it to the desired position and save.
- Compatible View Kiosk builds can display the local battery reading when the tablet is unplugged. Status sharing is optional. Below 20%, the icon pulses in rose or stays rose with reduced motion enabled. The percentage remains steady. The native low-battery warning works independently.
- Add an individual water heater to Overview or a custom tab. Existing configured Water Heaters tabs still work.
- For an installed Android app, select a panel in **Edit layout → Layout → Actions**. Choose **Android app → Add action**, name it and paste a View app link or enter the package and optional launcher activity. Save the layout. A tap opens the app on that device in a compatible View, View Kiosk client.

### Assist and motion

Tap **Assist** in the dock to try voice control. Allow microphone access on the device and use a Home Assistant voice pipeline with speech recognition. The prototype works in a compatible View app or a supported browser over HTTPS. On the first tap, a short chime plays when the microphone starts listening. It follows the current volume and mute settings. Wait for **Listening** and say “Add milk to my shopping list.” Tap the microphone again to stop listening. Home Assistant and your speech provider apply their own retention settings.

With microphone access granted, Portal can listen for another request after a successful reply. This requires an updated View app or a supported browser over HTTPS. The microphone reopens when the spoken reply ends, or as soon as the answer appears if spoken replies are turned off. In the updated View app, **Listening for more…** appears once the microphone is recording. Start speaking within eight seconds. You can say “Okay, turn them off” to follow up on a light command. Saying “Okay” alone ends the conversation. After “Turn on the Office lights,” try “Dim them to 30 percent.” Silence or an unrecognized phrase closes the conversation. You can make up to five follow-up requests in three minutes.

To add one item to the shared Portal shopping list, say “Can you please add milk to the shopping list?” Request each item separately.

To play music in two Sonos rooms, say “Play jazz in Kitchen.” After playback is confirmed, wait for **Listening for more…** and say “Add the Veranda too.” Use the room names configured in your home. If Portal cannot confirm the change, check **Music → Speakers** before trying again.

Your Assist speech provider processes audio while Portal is listening. Nearby speech can sound like a command. Tap **Dismiss voice** to end the conversation.

On a tablet, “Set an alarm for ten minutes” starts an alert-only timer in Portal. If you request an alarm for a specific time, Portal sends it to Assist. Voice timers never enable oven control.

For a named timer, say “Set a timer called Pasta for ten minutes.” When Portal listens again, try “And set a tea timer for two minutes.” Both named timers appear in that tablet’s Clock. Say “Cancel the pasta timer” to remove just that timer. If more than one matches, Portal lists them. Say the number, or say “Cancel” to keep all of them. Keep Portal open on the tablet for the alerts.

Tap the speaker in the voice window to adjust or mute sound. In View Kiosk, **Media volume** follows the tablet’s volume buttons and controls all media on the current output, including a speaker dock. Opening the slider leaves the level unchanged. With an updated View app or a supported browser, the follow-up countdown pauses while you adjust the volume. When listening resumes, you have eight seconds to speak. Personal View and browsers remember a separate level for spoken replies. Written answers remain visible when muted. Room speakers and Clock settings stay separate.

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

On a compatible View Kiosk tablet, open **More → This Device → Screensaver**. **Start after** and **Wake on motion** each list **Inherit** first, with the current site value. Choose a different value to override just that setting on this tablet. Changes apply immediately. Select **Inherit** again to follow future site changes. The items shown on the screensaver stay shared. Choose a background for this display in **Appearance**.

Portal manages the timer and wake behavior on compatible View Kiosk tablets. The screensaver uses current Home Assistant states. Personal View and regular browsers do not start it automatically.

## SmartQasa View

Home and Pro both work without View. Install [SmartQasa View for Home Assistant](https://github.com/smartqasa/view/blob/main/INSTALL.md) separately for device registration, remote controls and tablet setup. Use Marketplace, HACS or the integration ZIP, then restart Home Assistant. For a new setup, add **SmartQasa View** under **Settings → Devices & services**. Keep existing registrations. Manage View updates independently of Suite.

To enroll a new, unconfigured Android 10+ tablet as a managed device, sign in as a Home Assistant administrator on a second device. Open **More → Administration → Provision Tablet**. **Stable** is selected by default. Check the version and verification time. On the new tablet’s Android welcome screen, tap the same spot six times, scan the code and follow the prompts. Sign in with the tablet’s own Home Assistant account and register the device. Removing device management can require a factory reset.

Update existing tablets in place through their original channel. For normal installations without device ownership, skip QR setup. Use **View** for a personal device or **View Kiosk** for a dedicated display.

## Updates and recovery

Use **Settings → Updates**. Updating a running app can apply changes immediately. To schedule the work, stop the app first and start it when ready. Keep only one edition and channel installed. Their installation records are separate.

Suite restores missing or edited files at the paths it supplies. Keep your own changes outside those paths. Your Portal layout and Home Assistant UI automations, scripts and scenes belong to the site. Wait for checks and any Core restart to finish.

If the installer rolls back, fix the problem reported in **Log**. To retry the same release, enter the logged **Recovery ID**, restart the app and clear the option after success.
