# Suite Home Beta

Try upcoming **Suite Home** features before the stable release. Install only one Suite app per system.

## What Suite Home includes

- No site enrollment, monitoring credentials or secrets file is required. Six Home Assistant packages provide the local dashboard, schedules, modes and controls.
- In **Settings → Automations & scenes**, create an automation from the SmartQasa battery, unavailable entity or UPS blueprint. Leave **Notification action** at its default to receive a Home Assistant notification, or enter an existing action such as `notify.mobile_app_phone`. UPS alerts only notify you.
- Home Assistant keeps your recorder settings, history, exclusions and cleanup rules. Use Home Assistant for backups, Core restarts and host reboots. Installer recovery copies and installation restarts are separate.
- Use **More → This Device** for the current display. Reload your browser if an updated Portal version has not appeared.

## Install and verify

**Before you start**, make a full backup including app data. This release expects current Portal paths and settings. It does not convert earlier layouts, panel registrations, inventories or PIN storage. Review an existing installation before switching. The Portal sidebar opens `/smartqasa-portal`. Update saved links and check display startup settings. The private layout is `/config/smartqasa/frontend/portal.json`. A new installation starts with an empty Home panel when the file is absent.

1. Use Home Assistant OS on AMD64 or ARM64 with Core 2026.10.1 or later. Back up the configuration and app data. Keep customizations outside the paths shipped by Suite. Run only one Suite app on a system.
2. Choose **Install**. Home Assistant downloads the image for this system and leaves the app stopped.
3. Choose **Start** when a Core restart is convenient. Suite registers packages under `/config/smartqasa/packages/`, checks configuration and can restart Core. The installer saves recovery copies before replacing files.
4. Open **Log** and look for `installed` or `current`. Open **Portal** from the sidebar. Sign in as a Home Assistant administrator to edit the layout under **More → Administration**.

**Full install** is reserved and has no effect. The app you installed determines the edition.

## Everyday use

Open **Recipes** to add a recipe or review an import. Check the ingredients and steps before saving. External photo processing requires your approval.

- Open **More → Administration → Edit layout** on the panel you want to change. Tap a tab in the live preview to work on its devices. This leaves the saved starting tab in place.
- In **Device to add**, type a few letters of the tile name, Home Assistant name or entity ID. You can reuse an existing device on another compatible tab. A new light named Front Door Light starts as Front Door. Edit the name to change it.
- Under **More → This Device → Startup & Display → Display mode**, phones start with **Follow device**. View Kiosk starts with **Sunrise and sunset**. Updates retain the saved mode when using the same Home Assistant address.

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

Tap the speaker in the voice window to adjust or mute sound. In View Kiosk, **Media volume** follows the tablet’s volume buttons and controls all media on the current output, including a speaker dock. Opening the slider leaves the level unchanged. With an updated View app or a supported browser, the follow-up countdown pauses while you adjust the volume. When listening resumes, you have eight seconds to speak. Personal View and browsers remember a separate level for spoken replies. Written answers remain visible when muted. Room speakers and Clock settings stay separate.

When an administrator selects **Save** in the layout editor, connected displays using that layout load the changes automatically. An open dialog, voice session, full-screen panel or pending edit can finish first. Displays check for missed changes when they reconnect.

To control motion automation in an Area, open **Edit layout**, select the Area and choose **Layout → Motion automation**. Pair a sensor and automation, then save. Tap the motion icon to pause or resume the automation. The sensor keeps reporting.

## SmartQasa View

Home and Pro both work without View. Install [SmartQasa View for Home Assistant](https://github.com/smartqasa/view/blob/main/INSTALL.md) separately for device registration, remote controls and tablet setup. Use Marketplace, HACS or the integration ZIP, then restart Home Assistant. For a new setup, add **SmartQasa View** under **Settings → Devices & services**. Keep existing registrations. Manage View updates independently of Suite.

To enroll a new, unconfigured Android 10+ tablet as a managed device, sign in as a Home Assistant administrator on a second device. Open **More → Administration → Provision Tablet**. **Stable** is selected by default. Check the version and verification time. On the new tablet’s Android welcome screen, tap the same spot six times, scan the code and follow the prompts. Sign in with the tablet’s own Home Assistant account and register the device. Removing device management can require a factory reset.

Update existing tablets in place through their original channel. For normal installations without device ownership, skip QR setup. Use **View** for a personal device or **View Kiosk** for a dedicated display.

## Updates and recovery

Use **Settings → Updates**. Updating a running app can apply changes immediately. To schedule the work, stop the app first and start it when ready. Keep only one edition and channel installed. Their installation records are separate.

Suite restores missing or edited files at the paths it supplies. Keep your own changes outside those paths. Your Portal layout and Home Assistant UI automations, scripts and scenes belong to the site. Wait for checks and any Core restart to finish.

If the installer rolls back, fix the problem reported in **Log**. To retry the same release, enter the logged **Recovery ID**, restart the app and clear the option after success.
