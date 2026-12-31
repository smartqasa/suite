## 0.1.129

After this version has started successfully, you can remove Suite Home from **Settings → Apps → Suite Home Beta → Uninstall**. HA Utilities 2.4.34 removes unchanged Suite software and keeps your layouts, photos, automations and edited files. If Home Assistant Core was stopped during removal, confirm **Finish removing SmartQasa Suite** in **Settings → Repairs**.

New installations enable **Start on boot** after the first successful start. **Auto-update** defaults to off. Upgrades keep your choices.

**Portal 7.0.65** adds animated backgrounds and separate light and dark tints for each illustrated wallpaper. Open **More → Home Settings → Background** to adjust them. You can also press and hold a Home control bar to reorder it, and tap an Activity entry to see details and any confirmed source.

## 0.1.115

**Portal 7.0.52** uses 12px between tiles on tablets and 8px on phones. The spacing stays the same when you rotate the display.

- Home actions, expanded and collapsed control bars, Area scenes, shortcuts and device cards share the same spacing.
- Music keeps the speaker selector and player controls at the top of the card.
- On supported Android phones, the wallpaper extends behind the display cutout while controls remain clear of it.

## 0.1.112

**Portal 7.0.49** smooths the countdown bar on the camera pop-up.

- The bar moves continuously as the timer counts down. Touching the pop-up or receiving another alert for the same camera resets the countdown without interrupting the video.
- With reduced motion enabled, the bar still updates in steps.

## 0.1.111

**Portal 7.0.48** fixes the extra outline in **More → Search**.

- The rounded search field highlights while you type or use the keyboard. The square outline around the text is gone.
- On View Phone, Home and area headers show the signed-in user’s linked profile photo or initial. It appears beside the title when there is no area photo.

## 0.1.108

**Portal 7.0.45** adds a warning before remote oven control.

- Check the oven name, program and temperature before choosing **Preheat remotely**. Recipes include the warning in the existing confirmation.
- Portal checks the home Wi-Fi configured in compatible View clients. Browsers and View versions without this check show **Can’t verify home Wi-Fi**, even at home.
- If home Wi-Fi can no longer be verified while a recipe powers the oven on, Portal asks again before heating. Pause, Stop and Turn off remain available without waiting for Wi-Fi verification.

## 0.1.106

**Portal 7.0.43** updates the Locks popup and the profile badge on compatible View Kiosk displays.

- **Lock all doors** is the only group action in the Locks popup. You can still lock or unlock each door individually.
- The profile badge shows the last confirmed match for 30 minutes. An unsuccessful or ambiguous scan leaves the photo and its expiration unchanged. A new confirmed match updates the badge and restarts the timer.
- The badge clears when the timer expires, the session disconnects or View explicitly clears it.

## 0.1.105

**Portal 7.0.42** combines recipe oven power and preheating into one confirmation.

- Check the oven, mode and temperature, then choose **Start preheating** once. If needed, Portal turns on the oven, waits for it to report ready and checks that it supports the exact recipe temperature before requesting heat.
- A spinner shows progress while Portal waits for the oven, checks the settings and requests preheating. **Cancel** is available until the heat command is sent. Canceling does not switch off power.
- **Skip** leaves the oven untouched. **Check again** reads its status without sending a command.

## 0.1.103

**Portal 7.0.40** fixes visitor camera alerts and recipe oven prompts.

- The camera popup opens without a gold mark under the close button. Keyboard focus remains visible when you tab to a control.
- When a compatible oven is off and remote operation is available, choose **Turn on oven**. Portal waits for the oven to report ready before offering **Start preheating**. Turning on power alone does not request heat.
- When the oven cannot proceed, the popup explains why. **Check again** checks the latest status without sending an oven command. **Skip** leaves appliance settings alone.

This Home Beta also includes the wider Music speaker picker and simpler phone volume controls. Compatible View Kiosk displays can show a profile badge when recognition is configured and available.

## 0.1.99

**Portal 7.0.36 and HA Utilities 2.4.28** use one Categories list for each recipe.

- Below the recipe name, servings and time, choose **+ Add** to pick categories or enter new ones. Select a category to remove it from that recipe.
- In the library, select **Categories** to filter recipes. **Uncategorized** finds recipes without a category. **Clear categories** keeps search and Favorites active.
- Search, recipe imports and the assistant all use the same categories.

**Before updating** This Beta requires a Home Assistant restart and a categories-only recipe book. If you have saved recipes, back up your book and arrange a one-time conversion before using the new version. The app does not convert the old two-field format. Existing collections in that format also require conversion before import.

## 0.1.98

**Portal 7.0.35** updates thermostat controls, Sound tiles and Home.

- In Heat/Cool, the heating and cooling targets can meet. Keep raising Heat to raise both targets together, or keep lowering Cool to lower both. Lowering Heat or raising Cool separates them again. The thermostat may enforce its own minimum gap.
- Each Sound tile shows the confirmed group size under its playback status, including when paused or playing TV audio. A line-in source does not add to the speaker count. Volume and mute still control the individual speaker.
- Collapsed Home control bars show status text in lowercase. Category names keep their original capitalization.

**Installation** Upgrading from 0.1.97 refreshes Portal without a Home Assistant restart. For older versions, review the layout and oven configuration notes below.

## 0.1.97

**Before updating from 0.1.91**, back up your layout and prepare any custom settings for Portal 7.0.34. This update includes HA Utilities 2.4.27 and restarts Home Assistant once.

1. Check `config.layout.home.controls`. The old flat list cannot load. Omit `controls` to use the defaults, or group tile IDs into named bars such as `[{"id":"lighting","name":"Lighting","tiles":["light","scenes"]}]`. Move the old `shopping` entry from Home `actions` into the Household bar's `tiles` list.
2. Remove any oven from the site-wide `timer_action`. This setting now accepts only scripts and scenes.
3. If you customized oven settings, remove `oven` from Home and each Area. To keep an Oven shortcut, set `oven_shortcut` to the operation sensor ID, for example `"oven_shortcut": "sensor.wall_oven_operation_state"`. Remove the field if unused. Recipes and Timer discover supported Home Connect ovens independently.

**What's new since Home Beta 0.1.91**

- Home controls expand in bars. Edit their names and contents in the layout editor. Each display remembers its open bars and local order. Use **Add action** to choose shortcuts for phones, tablets or both. Clock is now called Timer.
- In Recipes, choose which AI suggestions to request for photos, nutrition, step timers, oven settings and prep or cook times. Review suggestions before applying and saving them. Step timers only alert. Starting heat on a supported oven requires confirmation at the cooking step.
- Shopping supports barcode scanning in compatible Android View builds. Review the match before adding it. Unknown product lookups send the barcode number to Open Food Facts. Camera images stay on the device.
- In portrait, the Home or Area name and photo stay together at the top by default. On a phone in landscape they scroll with the panel.
- Home control labels are smaller. The Shopping scanner has a clearer icon and more space beside **+ Item**.
- In Recipes, **Select all** checks or clears all available AI Review options. Generating a review and reading an imported photo now show progress.
- Voice follow-ups allow ten seconds to detect speech and up to fifteen seconds from the first speech signal. A short audio buffer helps preserve the opening syllable. Home Assistant or the speech provider can still finish a request sooner. Native voice in View requires the matching Android update.

## 0.1.91

**Portal 7.0.28** improves layout editing, navigation and recovery after Home Assistant reconnects.

- Moving a hidden Area updates its position in the editor immediately. Showing it again keeps the new order.
- Layout errors point to the right setting even when an Area name contains punctuation or a field name.
- Opening Clock from the header keeps your Music screen ready when you return. The Clock shortcut in the dock opens Clock on its own.
- Portal gives Home Assistant time to finish loading before repairing a stuck page. After the connection returns, the reconnect overlay closes within a minute.

## 0.1.90

**Portal 7.0.27** opens at `/smartqasa-portal`. A brief connection interruption while loading now triggers a limited automatic retry. Permission errors and invalid layouts still require attention. Saves are never repeated automatically.

- Pop-ups stay open while you touch or scroll. A pending software refresh waits for the pop-up to close.
- The layout editor keeps changes in a draft until you save. Home and Area controls share the same display rules in preview and in use.
- Open **Recipes** to review an import before saving it. Image processing that uses an external provider requires an explicit choice.
- **Provision Tablet** in Home and Pro uses the separate [SmartQasa View integration](https://github.com/smartqasa/view). Existing tablets should update in place.

**Installation can restart Home Assistant Core.** Back up the home and app data first. Review the current Portal layout and panel registration before updating. This release has no automatic conversion of earlier installations. See [installation and recovery](DOCS.md#install-and-verify).

## 0.1.54

**SmartQasa Portal 7.0.4** is paired with SmartQasa View 0.10.0 and the Android notification commands introduced in the last beta. Update View on enrolled tablets before restarting Home Assistant. The corrected Android app retries its connection while the integration starts. On protected Managed tablets, the PIN-unlocked permission review can open Android’s microphone prompt while kiosk protection stays on.

Upgrading from 0.1.53 refreshes the dashboard. Earlier versions may require a Home Assistant Core restart.

## 0.1.53

**SmartQasa Portal 7.0.3** opens Edit layout on the panel and tab you were viewing. Tap a preview tab to edit its devices. The searchable device picker finds an existing tile by its label, Home Assistant name or entity ID so you can reuse it on another compatible tab. Setup sections start collapsed and new tile names omit redundant type words.

On first use, phones follow device appearance. View Kiosk and View Managed follow sunrise and sunset. Portal remembers your selection at the same home address. Tablet photos have more space below them and motion icons sit slightly lower.

**SmartQasa View 0.10.0** adds seven Android notification commands. Use the existing device action with Companion message and data fields. The matching Android app can request sensor and location updates, control high accuracy and change its connection mode. Kiosk and Managed can also adjust volume, brightness and the View display with the corresponding permissions. Review missing Android permissions in the unlocked View settings drawer.

Plan for a Home Assistant Core restart and a dashboard refresh. Keep existing View registrations. Update the Android app to use the new commands.

## 0.1.52

**SmartQasa Portal 7.0.3-beta.44** adds a site default for device tile height. Each device tab and the whole-house Home grid can override it. **Variable** keeps the existing compact layout. **Fixed** aligns each row to its tallest tile. The info button explains both options.

Each Area panel shows one shared set of actions above the tabs. Switching tabs changes only the devices. Choose **Actions** in the panel layout editor to edit the shared set. Previous custom tab placements no longer appear.

Action tiles are four pixels taller on tablets and phones. Their widths stay the same.

## 0.1.51

**SmartQasa Portal 7.0.3-beta.43** improves voice follow-ups. In the updated View app, the **Listening for more…** cue waits for the microphone. You still have eight seconds to begin speaking.

- After a light command, try “Okay, turn them off.” Saying “Okay” alone ends the conversation. Portal also gives Android time to finish transcribing your reply.
- **SmartQasa View 0.9.0** adds countdowns, elapsed time, progress bars, formatted messages and icons to the existing per-device notification action. Automations can respond to dismissed alerts and stop spoken notifications.

Upgrading from 0.1.50 restarts Home Assistant Core. Reload Portal after installation. Keep your existing View registrations and update the Android apps through their usual channels.

## 0.1.50

**SmartQasa Portal 7.0.3-beta.42** lets you cancel a timer by voice on the tablet where you set it.

- Say “Cancel the pasta timer.” If more than one timer matches, Portal lists them. Say the number to choose one. Saying “Cancel” alone ends the follow-up without removing a timer.
- In an updated View app or a supported browser, adjusting volume pauses the follow-up countdown. You get eight seconds to speak once listening resumes.
- Written replies now appear as speech begins. If playback takes longer to start, Portal shows the text after 0.6 seconds.

Reload Portal after upgrading from 0.1.49.

## 0.1.49

**SmartQasa Portal 7.0.3-beta.41** makes the voice slider follow the tablet’s volume buttons.

- In View Kiosk and View Managed, tap the speaker in the voice window to see **Media volume**. It shows the current Android level, including when the tablet is docked.
- Adjusting or muting Media affects other media on the same tablet. Personal View and browsers keep their separate voice level.

Reload Portal after upgrading from 0.1.48.

## 0.1.48

**SmartQasa Portal 7.0.3-beta.40** adds follow-up questions and named timers to Assist.

- With an updated View app or a supported browser over HTTPS, Portal listens again after a reply. When **Listening for more…** appears, you have eight seconds to start a follow-up. Tap **Dismiss voice** to finish.
- On a tablet, try “Set a timer called Pasta for ten minutes.” Portal adds Pasta to that tablet’s Clock. Keep Portal open for the alert.

Reload Portal after upgrading from 0.1.47.

## 0.1.47

**SmartQasa Portal 7.0.3-beta.39** brings saved layout changes to connected displays and gives each device its own voice reply volume.

- Select **Save** in the layout editor. HA Utilities 2.4.11 tells each connected display using that layout to load the changes. Portal keeps the current Area and tab when they still exist.
- Tap the speaker in the voice window to adjust the current reply or mute speech. Portal remembers the setting on this device. The written answer stays visible. Use an updated View app or a supported browser over HTTPS.
- The motion icon now lines up with the Area name.

Upgrading from 0.1.46 restarts Home Assistant Core. Reload Portal after installation. SmartQasa View stays at 0.8.0. Keep your existing registrations.

## 0.1.46

**SmartQasa Portal 7.0.3-beta.38** replaces Dash in the sidebar. Existing layouts, custom sidebar names and `/smartqasa-dash` links keep working.

- Tap **Assist** in the dock to try voice control on a compatible View client or secure browser. The prototype supports room commands, adding a shopping list item and tablet timers.
- In **Edit layout**, select an Area and open **Layout → Motion automation**. Pair a sensor with an automation to pause or resume the automation while the sensor continues to report motion.
- **SmartQasa View 0.8.0** adds a personal phone Android Auto editor, optional background sensor reports, connection diagnostics and NFC tag support. This update also brings zone reporting, timed Live Tracking and Companion-style notifications to Suite Home Beta. Update the View app to use these features.

Upgrading from 0.1.43 restarts Home Assistant Core. Existing View devices keep their registrations. Reload Portal after the installer finishes.

## 0.1.43

Dash now uses the tablet layout on compact View Kiosk and View Managed displays and follows the orientation set by the app or browser. Saved layouts stay in place.

- Use the Dash editor to add **Battery** to the top bar. On compatible View tablets the indicator appears when unplugged.
- Door and window lists include state icons. Home Connect oven controls are available as an action or tile.
- **SmartQasa View 0.5.1** is included. To use it, open **Settings → Devices & services** and add SmartQasa View if it is missing. Existing devices keep their registrations.

When upgrading from 0.1.19, allow time for Home Assistant Core to restart. Reload Dash in your browser after the installer finishes.

## 0.1.18

- First Suite Home Beta listing, with the same verified release as Suite Home.
- Includes local Dash editing and controls, automatic phase transitions, modes, Scene Plus, Lucide Icons and owner-routed alerts.
- Home Assistant manages history, backups and system maintenance. Opening Dash preserves Fully Kiosk settings.
