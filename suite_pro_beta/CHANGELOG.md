## 0.1.131

**Portal 7.0.67** makes the bottom dock easier to see. Light mode uses darker, slightly thicker icons. A soft gradient helps the icons stand out against illustrated wallpapers in both themes. The Default background stays clear.

## 0.1.130

In light mode, **Portal 7.0.66** gives the menu rows in **More** and the buttons in **Administration** the same warm gray as **Activity** details. Search and editor fields also stand out against the off-white background. Read-only status rows stay transparent.

## 0.1.129

After this version has started successfully, you can remove Suite Pro from **Settings → Apps → Suite Pro Beta → Uninstall**. HA Utilities 2.4.34 removes unchanged Suite software and keeps your layouts, photos, automations and edited files. If Home Assistant Core was stopped during removal, confirm **Finish removing SmartQasa Suite** in **Settings → Repairs**.

New installations enable **Start on boot** after the first successful start. **Auto-update** defaults to off. Upgrades keep your choices.

**Portal 7.0.65** adds separate light and dark tints for each illustrated wallpaper. Open **More → Home Settings → Background** and choose **Panel** or **Screensaver**. Each keeps its own settings. **Reset tint** restores the defaults for the selected wallpaper.

## 0.1.128

**Portal 7.0.64** removes the background and blur behind Home and area names in light and dark modes. Still and animated wallpapers now show through the heading. When the heading is pinned, tiles scroll below the name and photo.

## 0.1.127

**Portal 7.0.63** keeps animated backgrounds moving when a display cannot report its power source, including Chrome on a local HTTP connection. A battery report pauses animation. Your saved Panel and Screensaver choices and accessibility preferences stay in effect.

Home Assistant administrators can now select **More → Administration → Maintenance → Refresh all browsers**. Confirm once to refresh all Portal displays at the site. Each display gets a 15-second countdown and waits for open dialogs to close.

## 0.1.126

**Portal 7.0.62 and HA Utilities 2.4.33** let you animate the panel and screensaver independently in light and dark modes. For a still panel and moving screensaver, open **More → Home Settings → Background**, leave **Animate** off on **Panel**, turn it on for an illustrated **Screensaver** background and tap **Save**.

Celebration adds fireworks and rippling reflections. Holiday, previously called Christmas, adds drifting snow, soft tree lights and a subtle twinkle to the star. Coast adds rolling surf and swaying palm fronds. Pines adds mist and lake reflections. Skyline brings the water and city lights to life.

Animation starts off. It pauses on battery power and resumes when the display reports external power. Existing background choices stay in place.

## 0.1.125

**Portal 7.0.61** shows the latest Activity event and its time on Home, with a date for earlier days. Tap a row in Activity to see the device, action, exact time and any verified source. Expanded details now have consistent shading in light and dark modes across Activity, Policies, Phase Schedule, Oven, Recipes, Layout Editor and Music.

**HA Utilities 2.4.32** helps Activity ignore state reports caused by a Home Assistant restart while retaining verified actions. For supported View tablet lock commands, Activity can show the last person recognized on that tablet and the recognition time when permissions allow. Recognition alone does not establish who used the tablet.

To reorder Home controls, press and hold a control bar, drag the bars into place and tap **Done**.

## 0.1.124

**Portal 7.0.60** uses the parent device's area when a Home Assistant child device has no area of its own. Explicit area assignments still take priority. Supported cameras can use shared pan, tilt and zoom controls, and locks can use battery readings from their parent device.

**HA Utilities 2.4.31** matches Z-Wave lock activity to the correct node and endpoint. Oven controls stay tied to the verified appliance so one oven cavity cannot control another.

Automated release tests now verify that Suite installs, updates and repairs itself with Home Assistant's reduced app permissions on both AMD64 and ARM64.

## 0.1.123

**Portal 7.0.59 and HA Utilities 2.4.30** add source details to Activity and its Home preview. Locks, garage doors and site modes can show a verified account, View device, automation or script. Supported locks can report manual operation. Location changes can show which integration reported them.

Choose **Site Phase** in **Manage activity** to include phase changes and see when the schedule ran them. Existing selections and camera postings stay unchanged.

Shopping now offers **Wine & Spirits** before **Other** in Portal and in the shopping tools. Existing items keep their categories.

## 0.1.122

**Portal 7.0.58** shows a tablet greeting only for a recognized person. The words appear from left to right, then the avatar fades in. Both remain until the match expires or clears. Phones continue to greet the signed-in user.

## 0.1.121

**HA Utilities 2.4.29** expands authenticated MCP Device Control for the kitchen, shopping lists, recipes, music, speaker groups, floor thermostats, pool heat and laundry. Existing SmartQasa tool names and arguments are preserved.

Oven power and heating require an owner grant and independent approval on a registered personal iPhone. Pool adjustments require owner grants. Timer, queue transfer and laundry alert availability depend on verified site configuration. Review existing Assist device exposure separately. Refresh connected clients after installation.

## 0.1.120

**Portal 7.0.57** keeps the tablet greeting visible wherever it fits, even without an avatar. A face match adds the person's first name and avatar. When the profile expires, the time-of-day greeting stays in place.

## 0.1.119

**Portal 7.0.56** uses each device's clock for greetings. Phones keep the signed-in user's greeting visible. Shared View tablets without recognition show a greeting without a name. A recognized person gets a brief personal greeting beside their avatar.

Choose **Greeting** under **Site settings → Panel defaults → Header settings** for tablets, phones, both or neither. Without an area photo, the greeting appears only when it fits. Avatars require a linked Home Assistant person.

## 0.1.118

**Portal 7.0.55** briefly greets a recognized person by first name beside the tablet avatar. The greeting follows the site phase and switches from morning to afternoon at local noon during Day. Night uses “Hello”.

A new profile or the first fresh match after the screensaver shows the greeting. Repeat scans keep the avatar up without repeating the greeting.

## 0.1.117

**Portal 7.0.54** adds **Find My Phone** under **More**. With one View phone, tap to ring it at maximum alarm volume. With several phones, choose which one to ring. Unavailable phones are disabled.

Tablet avatars now measure 65px, down from 70px. Phone avatars remain 50px.

## 0.1.116

**Portal 7.0.53** gives Actions and Controls matching space above and below each heading on Home. Both use 12px margins on tablets and 8px on phones. Reorder and Expand all or Collapse all keep their full touch targets.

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

## 0.1.110

**Portal 7.0.47** adjusts the profile photo in Home and area headers.

- Avatars measure 50 pixels on View Phone and 70 pixels on View Kiosk. A soft shadow adapts to the light or dark theme.
- Where the area photo is missing or hidden, the avatar sits at the right edge of the header, vertically centered with the area name. Where a photo is shown, the avatar stays over it.

## 0.1.109

**Portal 7.0.46** updates the profile photo over the Home and area pictures.

- View Phone shows the signed-in account’s linked Home Assistant person photo or account initial. The phone avatar does not use the camera or the tablet’s photo timeout.
- View Kiosk shows a smaller circle without the white border. The last confirmed match keeps its original deadline after a brief interruption when a compatible View client reconnects and verifies the same sensor.
- Portal rechecks a recognition timestamp up to two seconds ahead of the tablet clock when it becomes current.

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

**Portal 7.0.34** improves phone layouts, Recipes and voice follow-ups.

- In portrait, the Home or Area name and photo stay together at the top by default. On a phone in landscape they scroll with the panel.
- Home control labels are smaller. The Shopping scanner has a clearer icon and more space beside **+ Item**.
- In Recipes, **Select all** checks or clears all available AI Review options. Generating a review and reading an imported photo now show progress.
- Voice follow-ups allow ten seconds to detect speech and up to fifteen seconds from the first speech signal. A short audio buffer helps preserve the opening syllable. Home Assistant or the speech provider can still finish a request sooner. Native voice in View requires the matching Android update.

**Installation** Upgrading from 0.1.96 refreshes Portal without a Home Assistant restart. For earlier versions, review the configuration and installation notes below.

## 0.1.96

**Portal 7.0.33** makes the barcode scanner easier to find in Shopping.

- The scanner icon matches the height of the **+ Item** button. The plus sign stays visible on small phones.
- The button still opens the manual entry form and is announced as “Add item” by screen readers.

**Installation** Upgrading from 0.1.95 refreshes Portal without restarting Home Assistant. Upgrades from earlier versions include the oven configuration changes and restart described below.

## 0.1.95

**Portal 7.0.32** simplifies recipe editing and finds available Home Connect ovens automatically.

- In Recipes, photo controls share one toolbar. Delete recipe has its own section and AI Review has an outlined button beside Save changes.
- Each step shows Timer with minutes and seconds first, followed by an optional title. Oven options include Bake, Convection, Broil, Convection broil and Keep warm. Remote operation depends on the oven’s capabilities. Starting heat always requires confirmation at the cooking step.
- Recipes and Timer show the oven by name when there is one. When there are several, choose which one to use. Recipes and timers also work without a connected oven.
- Choose **Add action** on Home to add Shopping, Start timer, Recipes, Cameras, Close shades, Fans off, Pause music, All media off or a Home Assistant scene or script. Choose Both, Tablet or Phone for each action. The three default actions stay in place.
- In the Home editor, the arrow for choosing a bar sits beside its name.

**Configuration change** Remove the old `oven` field from Home and each Area. For an existing Oven shortcut, replace `oven_shortcut: true` with the previous oven entity ID as the value of `oven_shortcut`. Remove the shortcut field when unused. The shortcut is independent of Recipes and Timer.

**Installation** This update includes HA Utilities 2.4.27 and restarts Home Assistant once.

## 0.1.94

**Portal 7.0.31** brings recipe suggestions together and adds barcode entry to Shopping.

- Choose **AI Review** in the recipe editor to request a dish photo, nutrition, step timers, oven settings or prep and cook times. Review the suggestions before applying them to your draft, then save the recipe.
- **Start cooking** starts a saved step timer when you reach that step. Timers only alert. A supported oven can offer a separate power-on prompt. Preheating still requires your confirmation of the oven, mode and temperature.
- In Shopping, scan a barcode in an updated Android View app and review the item name before adding it. View checks saved household matches first. For an unknown product, it sends the barcode number to Open Food Facts. Camera images stay on the device.
- The batch-size controls are evenly spaced. Portal dropdowns use a shared menu with subtle dividers.

**Installation** This update includes HA Utilities 2.4.26 and restarts Home Assistant once. Android camera and gallery features require a separate View update. For upgrades from before 0.1.93, review the oven and Home layout changes below.

## 0.1.93

**Portal 7.0.30** simplifies recipe editing and Home controls.

- Assign an oven in Home or Area settings. Recipes and Timer share the selection. Add the Oven shortcut separately if you want it.
- In Edit recipe, open Step timers, oven and titles to add Bake or Convection to a step. Start cooking asks for confirmation at that step. The oven must already be on and ready for remote start. Skip leaves it untouched. Recipe timers only alert.
- Open the 3× menu to choose a batch from 3× through 10×. Shopping uses the adjusted quantities.
- Edit a recipe to change its picture, review nutrition or delete the recipe. Optional details stay collapsed until needed. Saved photos no longer have a label over the picture.
- View phones and tablets can crop, remove or generate a dish picture. Choosing a local image requires a supported picker. You can also select a picture in your browser.
- The Clock panel is now called Timer. Home reorder uses a single handle on the right. In the Home editor, Source appears before the aligned section selectors.
- New Household layouts start with Recipes, Shopping, Timer and Robots. Custom site layouts keep their order.

**Installation** This update includes HA Utilities 2.4.25 and restarts Home Assistant once. Existing saved recipes do not require edits.

**Custom oven layouts** Set the operation sensor in each applicable room’s `oven` field, including Home if needed. To keep an Oven action, also set `oven_shortcut` to true. Remove any oven from the site-wide `timer_action` before updating. That field now accepts only scripts and scenes. An assigned area oven takes precedence over a site action. Every timer starts with automatic stop off.

**Upgrading from before 0.1.92** Review the Home layout instructions below before updating a customized site.

## 0.1.92

**Portal 7.0.29** groups Home controls into expandable bars.

- The site editor lets you name and reorder bars, add your own, and choose which tiles appear in each one. Empty bars stay hidden.
- Reorder on Home changes the bar order on this device. Your open bars return when you reopen Home. On phones, opening a bar brings its controls into view.
- Shopping moves from Actions to Household. Scenes appears under Lighting.

**Before updating** prepare any custom Home layout for the new format. Each entry in `config.layout.home.controls` now needs an `id`, a `name` and an ordered `tiles` list. For example, use `[{"id":"lighting","name":"Lighting","tiles":["light","scenes"]}]`. Move `shopping` from `actions` to a bar's `tiles` list. The previous flat control list cannot load in this release. Omit `controls` to use the default groups.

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
- Screensaver clock options have more space between them and wrap together with their labels on narrow screens.

**Installation can restart Home Assistant Core.** Back up the home and app data first. Review the current Portal layout and panel registration before updating. This release has no automatic conversion of earlier installations. See [installation and recovery](DOCS.md#install-and-verify).

## 0.1.77

**Home Control pop-ups stay open while you use them.** In Portal 7.0.26, touching anywhere inside a pop-up restarts the idle countdown. If you hold a button or scroll, the countdown starts when you lift your last finger. Confirmations and the Admin PIN keypad now allow a full minute. Longer timeouts are unchanged.

Unrelated Home Assistant updates leave the pop-up open. If a software update arrives while you’re using a pop-up, Portal waits until it closes before starting the 15-second reload countdown. If a device or group changes while you’re confirming a command, Portal cancels the pending request.

Upgrading from 0.1.75 refreshes Portal without restarting Home Assistant Core.

## 0.1.75

**Edit scenes from Home Settings.** In SmartQasa Portal 7.0.24, tap a scene on Home or in a room to run it. To change a saved scene, open **More → Home Settings → Scene Edit**. You can edit without Admin Mode if your Home Assistant account can read and control the scene and its devices.

**Preview & Edit** temporarily changes real devices. **Discard** restores their earlier settings. **Save** stores the changes and restores those settings. Portal reports any devices it could not restore. **Save & Activate** saves and runs the updated scene when every device is available. Administrators can now hold a scene in Scene Edit to capture current device settings.

**Provision Tablet** now shows the View Managed 0.1.3-beta.1 enrollment code for new tablets. Existing tablets use their own update channel.

Upgrading from 0.1.74 installs Scene Plus 0.1.18, restarts Home Assistant Core and refreshes Portal.

## 0.1.74

**Plan before preheating.** When a Home Connect oven is ready, SmartQasa Portal 7.0.23 reads the program’s temperature limits. Choosing a program and adjusting **Planned temperature** changes only the plan on this display. **Cook time** starts off.

Review the program and temperature on the **Preheat** button. Tapping it starts heating and sends the program, temperature and any cook time you set together. Portal never adds a one-minute cook time or retries a start automatically. If confirmation is missing, check the oven before trying again.

The oven popup stays open for five minutes after your last interaction. The Portal screensaver waits for it to close. Closing the popup leaves a running oven alone.

Upgrading from 0.1.73 installs HA Utilities 2.4.18, restarts Home Assistant Core and refreshes Portal.

## 0.1.73

**Oven confirmation.** A ready oven can accept a program before it appears in the Home Connect summary. SmartQasa Portal 7.0.22 now checks the selected program directly with Home Connect through HA Utilities 2.4.17.

Portal updates the displayed settings only when Home Connect confirms the requested program, reports the actual target temperature and provides valid limits. **Check settings** reads the oven without resending the selection or starting heat. Verify the program and target before pressing **Preheat**.

Upgrading from 0.1.72 restarts Home Assistant Core and refreshes Portal.

## 0.1.72

**Portal Voice** understands polite requests to add one item to the shared shopping list. Try “Can you please add milk to the shopping list?”

After Portal confirms playback in a Sonos room, you can add another room by name. Say “Play jazz in Kitchen.” When Portal listens again, say “Add the Veranda too.” Portal checks the speaker group before confirming.

These fixes are in SmartQasa Portal 7.0.21. No new setup, permissions or app updates are needed. Upgrading from 0.1.71 refreshes Portal without restarting Home Assistant Core.

## 0.1.71

**SmartQasa Portal 7.0.20** gives a Home Connect oven up to 25 seconds to confirm the selected program and report its settings. Portal blocks repeat taps on that program while it waits, even if you close and reopen the popup.

If confirmation is late, **Check settings** reads the oven without sending the selection again. Portal accepts a fresh report even when the target temperature stays the same and shows an error if the oven rejects the selection. Check the program and target before you press **Preheat**, which remains a separate action.

Upgrading from 0.1.70 refreshes Portal without restarting Home Assistant Core.

## 0.1.70

**Oven timers.** In SmartQasa Portal 7.0.19, open **Clock → Timers** or **Set timer** in the Oven popup. Timers sound an alert. **Automatic stop is off by default.** To stop a running program when the timer ends, select **Stop heating when timer ends** and check the oven name.

Home Assistant must stay online and connected to the oven. Pausing or changing the program, losing contact with the oven or restarting Home Assistant clears automatic stop. Cancelling a timer leaves the oven running. If Portal says **Check oven**, check the appliance directly.

**Voice.** On a tablet, “Set an alarm for ten minutes” starts a countdown in Portal. Alarms for a specific time go to Assist. Voice timers never enable oven control. Keep Portal open for the alert.

**This Device.** Use **Appearance** to change backgrounds and tile opacity on one display. Turn **Inherit Home settings** back on to follow the home again. Find **Home Area** and **Display mode** under **Startup & Display**.

Upgrading from 0.1.69 installs HA Utilities 2.4.16, restarts Home Assistant Core and refreshes Portal.

## 0.1.69

**SmartQasa Portal 7.0.18** separates the measured oven temperature from the target. If a Home Connect oven hasn’t reported its target, Portal requests a fresh reading. You can also tap **Refresh temperature** to check again.

Choose a preset, tap **−** or **+**, or type a value. The change stays in the popup until you press **Set temperature**. Portal waits for the oven to confirm the target. **Preheat** remains a separate action that starts the cooking program.

Upgrading from 0.1.68 refreshes Portal without restarting Home Assistant Core.

## 0.1.68

**SmartQasa Portal 7.0.17** fixes speaker grouping when a Sonos line-in device such as a Port leads playback. In **Music → Speakers**, you can add and remove rooms, including the last room in the group. The source stays out of the speaker count and volume controls.

Upgrading from 0.1.67 refreshes Portal without restarting Home Assistant Core.

## 0.1.67

**SmartQasa Portal 7.0.16** adds one continuous background behind the Music tabs and scrolling list. It matches the player card and follows your tile opacity in light and dark mode on phones and tablets.

Upgrading from 0.1.66 refreshes Portal without restarting Home Assistant Core.

## 0.1.66

**SmartQasa Portal 7.0.15** restores full-screen movement for the screensaver clock, weather and dedication on every background. The readout moves together and stays within the display edges. Your existing settings stay in place.

Upgrading from 0.1.65 refreshes Portal without restarting Home Assistant Core.

## 0.1.65

**SmartQasa Portal 7.0.14** restores missing playlists in **Music → Sources**. Playlists without a heart now keep their Spotify badge and account in **Discover** and appear under the right source.

Tap the circular arrow beside a supported account in **Sources** to sync only its playlists. Portal refreshes the playlist view when the sync finishes. Music Assistant administrators can still use **Sync Now** inside the account for all supported categories.

**HA Utilities 2.4.15** adds **Connect playlist sync** for the official local Music Assistant app. An administrator of both systems can enable household playlist sync once. Residents can then sync playlists for sources they can see using a player they can control. Tablet roles stay unchanged.

Upgrading from 0.1.64 restarts Home Assistant Core once, then refreshes Portal.

## 0.1.64

**Thermostat Manager** now pauses automatic control for six hours after you change a thermostat’s mode, target temperature or either end of its Heat/Cool range. A new adjustment restarts the six hours for that thermostat. The others stay on schedule.

Entering **Night** ends earlier holds. Adjustments made during Night start a fresh hold. **HA Utilities 2.4.14** keeps active holds across restarts. When **Disable During Guest Mode** is on, the automation leaves that thermostat alone throughout Guest mode, even at Night or when a hold expires.

**SmartQasa Portal 7.0.13** restores tile fills and your saved opacity in light mode and on Coast, Pines and Skyline in both modes. Your settings are unchanged.

Upgrading from 0.1.63 restarts Home Assistant Core once, then refreshes Portal.

## 0.1.63

**SmartQasa Portal 7.0.12** and **HA Utilities 2.4.13** add **Coast**, **Pines** and **Skyline** to **More → Home Settings → Background**.

Choose a scene for **Panel** and another for **Screensaver**, then select **Save**. The choices apply to everyone using that layout. Each display uses its light or dark artwork automatically, even offline. Existing selections stay in place until you change them.

Upgrading from 0.1.62 restarts Home Assistant Core once, then refreshes Portal.

## 0.1.62

**SmartQasa Portal 7.0.11** and **HA Utilities 2.4.12** let signed-in residents open **More → Home Settings** and change **Background**, **Tile Opacity** and **Design Dedication** without Admin Mode.

- Switch between **Panel** and **Screensaver** to choose their backgrounds independently. The new grid offers **Default**, **Christmas** and **Celebration**. Celebration includes fireworks for light and dark displays. Christmas has 10% more contrast in light mode.
- Saved appearance settings apply to everyone using the layout. Changing the dedication still requires permission to control its Home Assistant helper. **Edit layout** and **Site ID** still require a Home Assistant administrator.

Upgrading from 0.1.61 restarts Home Assistant Core once, then refreshes Portal.

## 0.1.61

**SmartQasa Portal 7.0.10** adds two choices at the top of **More → Home Settings** for Home Assistant administrators.

- **Background** lets you choose **Default** or **Christmas** separately for the panel and screensaver. Each display uses the image that matches its light or dark mode.
- **Tile Opacity** adjusts how much of the background shows through tiles. Choose 50% to 100% for each mode. The defaults are 75% in dark mode and 80% in light mode.

Portal Voice plays a short chime when the microphone starts listening after your first tap. The chime follows your volume and mute settings.

Upgrading from 0.1.60 refreshes Portal without restarting Home Assistant Core.

## 0.1.60

**SmartQasa Portal 7.0.9** lets each compatible View Kiosk or View Managed tablet choose when its screensaver starts and how it wakes.

Open **More → This Device → Screensaver**. The first option in **Start after** and **Wake on motion** is **Inherit**, followed by the current site value. For example, set one tablet to start after 10 minutes and leave motion on **Inherit**. Changes take effect immediately. The clock, weather and other content stay the same across the site.

Upgrading from 0.1.59 refreshes Portal without restarting Home Assistant Core.

## 0.1.59

**SmartQasa Portal 7.0.8** lets you set tile widths separately for each Area tab. Choose the Area and tab in **Edit layout**, then open **Layout**. Below **Area sections**, choose **Devices** in **Section to edit**. Open **Tab settings** and set **Tab columns** and **Tab height** under **Panel layout**. Single panels use **Overview**.

Choose **1**, **2**, **3** or **Site default**. Existing Area widths carry over, and a lone tile keeps its column width. Three columns fit at 1,000 CSS pixels and up. Phones keep one column. Home keeps its own grid setting.

For new tablets, **More → Administration → Provision Tablet** now displays the [View Managed 0.1.2 enrollment code](https://github.com/smartqasa/view-android/releases/tag/v0.1.2). Update enrolled tablets in place through View.

Upgrading from 0.1.58 refreshes Portal without restarting Home Assistant Core.

## 0.1.58

**SmartQasa Portal 7.0.7** aligns the doorbell volume slider with the outer edges of the buttons below it. Tap the slider to show the current level in the center and the **−** and **+** controls at the ends. Drag to adjust the tablet’s media volume. **Listen** and **Mute** still control only camera sound.

Upgrading from 0.1.57 refreshes Portal without restarting Home Assistant Core. No View app update is needed for this change.

## 0.1.57

**SmartQasa Portal 7.0.6** keeps the doorbell camera open while you use it. Touching the video or using the controls restarts the countdown on that tablet. The popup closes after the configured period of inactivity. The default is 30 seconds.

If Android media volume is unavailable while Portal wakes, the popup checks again automatically. The slider shows the volume once the tablet reports it. Use **Listen** and **Mute** to control camera sound separately.

Update enrolled tablets in place. New tablets can use the [View Managed 0.1.2-beta.2 enrollment code](https://github.com/smartqasa/view-android/releases/tag/v0.1.2-beta.2) under **More → Administration → Provision Tablet**. Upgrading Suite from 0.1.56 refreshes Portal without restarting Home Assistant Core.

## 0.1.56

Restarting Home Assistant no longer presses the phase button. If you choose Night early, Suite keeps Night through a restart and skips the usual Night routine when its scheduled time arrives. If a later phase came due while Home Assistant was offline, Suite updates the phase without replaying button-triggered lighting or shade routines.

Thermostats and other automations that follow the phase directly can still respond. Manual commands and the next scheduled change work as usual. Upgrading from 0.1.55 restarts Home Assistant Core.

## 0.1.55

**SmartQasa Portal 7.0.5** and **SmartQasa View 0.11.0** add **Show camera**. A Home Assistant automation can show a live camera on selected View tablets. For example, display a doorbell camera for 30 seconds when a person arrives. The tablet chimes once when the alert opens, subject to Android notification volume and Do Not Disturb. Camera audio starts muted and the video closes automatically. Use **Media** to adjust the tablet’s media volume. **Mute** silences only the camera. Listen and Talk depend on camera support and permissions.

You can include a lock control. Showing the camera never operates the lock or activates the microphone. To unlock during live video, tap **Unlock**, check the door name and tap **Confirm**.

Update enrolled tablets in place. For new tablets, **More → Administration → Provision Tablet** uses the [View Managed 0.1.2-beta.1 enrollment code](https://github.com/smartqasa/view-android/releases/tag/v0.1.2-beta.1). Existing registrations stay in place. The Suite upgrade from 0.1.54 restarts Home Assistant Core and refreshes Portal.

## 0.1.54

**SmartQasa Portal 7.0.4** is paired with SmartQasa View 0.10.0 and the Android notification commands introduced in the last beta. Update View on enrolled tablets before restarting Home Assistant. The corrected Android app retries its connection while the integration starts. On protected Managed tablets, the PIN-unlocked permission review can open Android’s microphone prompt while kiosk protection stays on.

For new tablets, **More → Administration → Provision Tablet** uses the [View Managed 0.1.1 enrollment code](https://github.com/smartqasa/view-android/releases/tag/v0.1.1). Keep existing registrations and update enrolled tablets in place.

Upgrading from 0.1.53 refreshes the dashboard. Earlier versions may require a Home Assistant Core restart.

## 0.1.53

**SmartQasa Portal 7.0.3** opens Edit layout on the panel and tab you were viewing. Tap a preview tab to edit its devices. The searchable device picker finds an existing tile by its label, Home Assistant name or entity ID so you can reuse it on another compatible tab. Setup sections start collapsed and new tile names omit redundant type words.

On first use, phones follow device appearance. View Kiosk and View Managed follow sunrise and sunset. Portal remembers your selection at the same home address. Tablet photos have more space below them and motion icons sit slightly lower.

**SmartQasa View 0.10.0** adds seven Android notification commands. Use the existing device action with Companion message and data fields. The matching Android app can request sensor and location updates, control high accuracy and change its connection mode. Kiosk and Managed can also adjust volume, brightness and the View display with the corresponding permissions. Review missing Android permissions in the unlocked View settings drawer.

**More → Administration → Provision Tablet** uses the [View Managed 0.1.0 enrollment code](https://github.com/smartqasa/view-android/releases/tag/v0.1.0) for new tablets. Update enrolled tablets in place.

Plan for a Home Assistant Core restart and a dashboard refresh. Keep existing View registrations. Update the Android app to use the new commands.

## 0.1.52

**SmartQasa Portal 7.0.3-beta.44** adds a site default for device tile height. Each device tab and the whole-house Home grid can override it. **Variable** keeps the existing compact layout. **Fixed** aligns each row to its tallest tile. The info button explains both options.

Each Area panel shows one shared set of actions above the tabs. Switching tabs changes only the devices. Choose **Actions** in the panel layout editor to edit the shared set. Previous custom tab placements no longer appear.

Action tiles are four pixels taller on tablets and phones. Their widths stay the same.

**Provision Tablet** now uses the [View Managed 0.1.0-beta.28 enrollment code](https://github.com/smartqasa/view-android/releases/tag/v0.1.0-beta.28). Update existing tablets in place. The new app reuses the unlocked settings session when you confirm a protection change. Enabling protection locally can set View as Home. Upgrading keeps the current Home app.

## 0.1.51

**SmartQasa Portal 7.0.3-beta.43** improves voice follow-ups. In the updated View app, the **Listening for more…** cue waits for the microphone. You still have eight seconds to begin speaking.

- After a light command, try “Okay, turn them off.” Saying “Okay” alone ends the conversation. Portal also gives Android time to finish transcribing your reply.
- **SmartQasa View 0.9.0** adds countdowns, elapsed time, progress bars, formatted messages and icons to the existing per-device notification action. Automations can respond to dismissed alerts and stop spoken notifications.
- **More → Administration → Provision Tablet** now includes the [View Managed Beta 27 enrollment code](https://github.com/smartqasa/view-android/releases/tag/v0.1.0-beta.27) for new tablets. Update existing tablets in place.

Upgrading from 0.1.50 restarts Home Assistant Core. Portal refreshes automatically. Keep your existing View registrations and update the Android apps through their usual channels.

## 0.1.50

**SmartQasa Portal 7.0.3-beta.42** lets you cancel a timer by voice on the tablet where you set it.

- Say “Cancel the pasta timer.” If more than one timer matches, Portal lists them. Say the number to choose one. Saying “Cancel” alone ends the follow-up without removing a timer.
- In an updated View app or a supported browser, adjusting volume pauses the follow-up countdown. You get eight seconds to speak once listening resumes.
- Written replies now appear as speech begins. If playback takes longer to start, Portal shows the text after 0.6 seconds.
- **More → Administration → Provision Tablet** includes the [View Managed 0.1.0-beta.26 enrollment code](https://github.com/smartqasa/view-android/releases/tag/v0.1.0-beta.26) for new tablets. Update existing tablets in place.

Portal refreshes automatically after a Pro upgrade from 0.1.49.

## 0.1.49

**SmartQasa Portal 7.0.3-beta.41** makes the voice slider follow the tablet’s volume buttons.

- In View Kiosk and View Managed, tap the speaker in the voice window to see **Media volume**. It shows the current Android level, including when the tablet is docked.
- Adjusting or muting Media affects other media on the same tablet. Personal View and browsers keep their separate voice level.

Portal refreshes automatically after a Pro upgrade from 0.1.48.

## 0.1.48

**SmartQasa Portal 7.0.3-beta.40** adds follow-up questions and named timers to Assist.

- With an updated View app or a supported browser over HTTPS, Portal listens again after a reply. When **Listening for more…** appears, you have eight seconds to start a follow-up. Tap **Dismiss voice** to finish.
- On a tablet, try “Set a timer called Pasta for ten minutes.” Portal adds Pasta to that tablet’s Clock. Keep Portal open for the alert.

Portal refreshes automatically after a Pro upgrade from 0.1.47.

## 0.1.47

**SmartQasa Portal 7.0.3-beta.39** brings saved layout changes to connected displays and gives each device its own voice reply volume.

- Select **Save** in the layout editor. HA Utilities 2.4.11 tells each connected display using that layout to load the changes. Portal keeps the current Area and tab when they still exist.
- Tap the speaker in the voice window to adjust the current reply or mute speech. Portal remembers the setting on this device. The written answer stays visible. Use an updated View app or a supported browser over HTTPS.
- The motion icon now lines up with the Area name.
- **More → Administration → Provision Tablet** now shows the enrollment code for [View Managed 0.1.0-beta.24](https://github.com/smartqasa/view-android/releases/tag/v0.1.0-beta.24). Use this code only for new tablets. Update existing tablets in place.

Upgrading from 0.1.46 restarts Home Assistant Core and refreshes Portal. SmartQasa View stays at 0.8.0. Keep your existing registrations.

## 0.1.46

**SmartQasa Portal 7.0.3-beta.38** replaces the Dash name in the sidebar. Your saved layout, custom sidebar name and existing `/smartqasa-dash` links stay in place.

- Try **Assist** in the dock for tap-to-talk voice control on a compatible View client or secure browser. The prototype requires microphone access and a Home Assistant voice pipeline with speech recognition. Try a room command, add one item to the shopping list or set a Portal timer on a tablet.
- The taller layout preview keeps the bottom dock visible. In **Edit layout**, select an Area and open **Layout → Motion automation** to pair a sensor with an automation. Tap the motion icon to pause or resume the automation. The sensor keeps reporting.
- **SmartQasa View 0.8.0** adds an Android Auto editor for personal phones, connection diagnostics, optional background sensor updates and NFC tag support. Update the View app to use the new device features.
- **More → Administration → Provision Tablet** shows the enrollment code for [View Managed 0.1.0-beta.23](https://github.com/smartqasa/view-android/releases/tag/v0.1.0-beta.23). Use the code only for new tablets. Update existing tablets in place.

Upgrading from 0.1.45 restarts Home Assistant Core and refreshes Portal. Keep existing View registrations and settings.

## 0.1.43

**Dash 7.0.3-beta.35** keeps the tablet layout in View Kiosk and View Managed on compact screens such as the Lenovo Tab M8, even when Android identifies the browser as mobile. Dash follows the orientation set by the app or browser. It no longer rotates the dashboard a second time.

Updating from 0.1.42 refreshes Dash without restarting Home Assistant. This fix requires no View app update, new enrollment or change to your saved layout.

## 0.1.42

**Dash 7.0.3-beta.34** updates the enrollment code under **More → Administration → Provision Tablet** to [View Managed 0.1.0-beta.20](https://github.com/smartqasa/view-android/releases/tag/v0.1.0-beta.20). Use this code only for new tablets.

The same code now supports Android 10 and 11 tablets that offer managed QR enrollment. These tablets use Android’s built-in setup flow. Enrollment on Android 12 and later is unchanged.

Enrolled tablets running Android 10 or 11 support remote and automatic View updates and reboot. If one already runs beta.19 or earlier, install the signed beta.20 APK over the existing app once. Keep the registration. Protected app launch requires Android 11 or later. Third-party app management requires Android 12 or later.

Updating Suite from 0.1.41 refreshes Dash without restarting Home Assistant. Existing tablets keep their settings. Update them in place without scanning the code.

## 0.1.41

**Dash 7.0.3-beta.33** updates the enrollment code under **More → Administration → Provision Tablet** to [View Managed 0.1.0-beta.19](https://github.com/smartqasa/view-android/releases/tag/v0.1.0-beta.19). Use this code only for new tablets.

On new tablets, setup preselects Start on boot, supported remote controls, Remote updates and Automatic updates. The initial update channel is Stable. Local HTTP access is preselected only for a local HTTP address on the chosen trusted home network. View checks the network again when you save.

Remote controls require sharing. Kiosk protection requires a PIN and stays off until enabled.

Updating from 0.1.40 refreshes Dash without restarting Home Assistant. Existing tablets keep their settings and update through View.

## 0.1.40

**Dash 7.0.3-beta.32** fixes a thin line that could appear along the left edge of a kiosk dashboard when Home Assistant switched sidebar layouts during startup. The sidebar remains available outside kiosk mode.

Updating from 0.1.39 refreshes Dash without restarting Home Assistant. No View app update is required.

## 0.1.39

**Dash 7.0.3-beta.31** gives the Screen and Screensaver brightness sliders more room in **More → This Device**. Tap a slider and the minus and plus signs line up with its ends as the track shortens between them.

More and its regular settings pages stay open for two minutes after the last interaction. PINs and confirmations keep their shorter timeout.

Updating from 0.1.38 refreshes Dash without restarting Home Assistant.

## 0.1.38

**Dash 7.0.3-beta.30** shows Screen and Screensaver once above the phase brightness controls under **More → This Device**. Each slider uses the same control as a Light tile. Tap to reveal the percentage and − / + buttons, drag to adjust, and release to save. On narrow screens, the sun and moon distinguish the stacked sliders.

Updating from 0.1.37 refreshes Dash without restarting Home Assistant.

## 0.1.37

**Dash 7.0.3-beta.29** keeps the Screen and Screensaver sliders the same width when the minus and plus buttons appear. Under **More → This Device**, each phase name now sits above its pair of sliders. Your saved brightness levels stay the same.

Updating from 0.1.36 refreshes Dash without restarting Home Assistant.

## 0.1.36

Includes **Dash 7.0.3-beta.28**, **SmartQasa View for Home Assistant 0.5.1**, **HA Utilities 2.4.10** and **Scene Plus 0.1.17**. Updating from 0.1.35 restarts Home Assistant Core and refreshes Dash. Back up the system before updating.

- **More → This Device** adds separate Screen and Screensaver brightness for each site phase. Phase brightness starts on. Screen and Screensaver both start at 75% for Morning, 100% for Day, 50% for Evening and 15% for Night. Slide to System to follow Android.
- **Device volume** adjusts Media, Notifications, Alarms and System Sounds across all phases. Dash timers and alarms use Android’s Alarms level in supported View builds while Dash stays open, including during the screensaver.
- **View Managed 0.1.0-beta.18** adds the tablet support for these controls. Update Suite first, then update existing tablets in place. The enrollment code under **More → Administration → Provision Tablet** is only for new tablets.
- **Dash** places Search below Clean Screen, improves scene navigation and keyboard focus, and waits for the oven to confirm settings before starting preheat.
- **Access and maintenance** use account IDs for permissions, show how long Admin Mode lasts and check available storage before installation. Backup retention remains under your control.
- **Scene Plus** detects conflicting saves and preserves file access settings. **View** improves sensor withdrawal and reduces duplicate history entries. Use Last check-in to track report freshness.

## 0.1.35

Includes **Dash 7.0.3-beta.27**, **SmartQasa View for Home Assistant 0.5.0** and **HA Utilities 2.4.9**. Updating from 0.1.34 refreshes Dash without restarting Home Assistant.

- **New tablets** can enroll with the View Managed 0.1.0-beta.17 QR in **More → Administration → Provision Tablet**.
- **Existing tablets** can update View Managed in place through the Beta channel. Keep the existing registration. With beta.17 installed, signing back in to the same home keeps the tablet’s current settings. Check any switches that were reset before this update.

## 0.1.34

Includes **Dash 7.0.3-beta.26**, **SmartQasa View for Home Assistant 0.5.0** and **HA Utilities 2.4.9**. Updating from 0.1.33 refreshes Dash without restarting Home Assistant.

- **Oven** now shows the available programs together on the first screen. Tap a program, choose a temperature and tap **Preheat** when ready. Dash shows when it’s waiting for the oven and checks once for a missed update. Choosing a program never starts heating.
- **More → Administration → Provision Tablet** now shows the View Managed 0.1.0-beta.16 QR for new tablets. This Android release recognizes custom addresses supplied by Home Assistant Cloud.
- **Existing tablets** can update View Managed in place through the Beta channel. Keep the existing registration. The sign-in address is unchanged from beta.15. Upgrading directly from beta.14 or earlier requires a fresh sign-in.

## 0.1.33

Includes **Dash 7.0.3-beta.25**, **SmartQasa View for Home Assistant 0.5.0** and **HA Utilities 2.4.9**. Updating from 0.1.32 refreshes Dash. The Home Assistant integration is unchanged.

- **New tablets** – The enrollment QR in **More → Administration → Provision Tablet** now installs View Managed 0.1.0-beta.15.
- **Existing tablets** – Update View Managed in place through the app’s Beta channel. Plan to sign in to Home Assistant again on the tablet after the app update and review device permissions. Keep the existing registration. The Suite update alone does not change your app session.

## 0.1.32

Includes **Dash 7.0.3-beta.24**, **SmartQasa View for Home Assistant 0.5.0** and **HA Utilities 2.4.9**. Updating from 0.1.31 restarts Home Assistant Core and refreshes Dash.

- On the device page for a personal Android phone, expand the disabled entities under **Sensors** and **Diagnostic**. View now lists 32 optional sensors and 113 optional diagnostics, even with sharing off once the phone is identified.
- **Geocoded location** is a separate address reading. The existing GPS tracker keeps its own location setting.
- Keep your registration and choose what to share in **View settings → Settings → Status and location → Phone sensors**. New readings start off. Available values depend on the Android client, permissions, hardware and data sources.

## 0.1.31

Includes **Dash 7.0.3-beta.23**, **SmartQasa View for Home Assistant 0.4.3** and **HA Utilities 2.4.9**. Updating from 0.1.30 restarts Home Assistant Core and refreshes Dash.

- **Phone sensors** — A compatible personal View app can share 21 optional Wi-Fi, screen, sound and power readings. Open **View settings → Settings → Status and location → Phone sensors**. Choose the readings you want and enable **Share with this home**. All 21 start off.
- **Phone device page** — Check **Reported at** to see when View last sampled a reading. The last shared readings can remain visible while the app is in the background. The two unused tablet diagnostics move to the disabled list on phones unless customized.
- **Site selectors** — The Mode and Phase helpers now appear as **Site Mode** and **Site Phase**. Their entity IDs, options and trigger buttons stay the same.

## 0.1.30

Includes **Dash 7.0.3-beta.22**, **SmartQasa View for Home Assistant 0.4.2** and **HA Utilities 2.4.9**. When updating a standard 0.1.29 installation, Suite refreshes Dash without restarting Home Assistant Core.

- **Phone rotation** — Dash handles changes in orientation once, including a turn between landscape sides. It keeps the dock aligned and retains compatibility with older browsers.
- **New managed tablets** — **More → Administration → Provision Tablet** now shows the [View Managed 0.1.0-beta.14 enrollment code](https://github.com/smartqasa/view-android/releases/tag/v0.1.0-beta.14). Existing tablets can update in place without scanning another code. View and View Kiosk continue to use Google Play.

## 0.1.29

Includes **Dash 7.0.3-beta.21**, **SmartQasa View for Home Assistant 0.4.2** and **HA Utilities 2.4.9**. Update Suite first and let Home Assistant restart and Dash refresh. Keep your existing registrations.

- **Oven action** — Open **More → Administration → Edit layout**, select an Area and choose **Layout → Actions → Oven** for the appliance. The shortcut opens the same controls as the oven tile. Opening it sends no command. You can still see the oven state when idle program readings are unavailable.
- **View device pages** — **Kiosk Mode** shows reported protection even when remote changes are disabled. On a compatible tablet the display reports **Screensaver** while Dash is idle. Select **Dashboard** to wake it. **Automatic updates** controls the overnight View Managed schedule, subject to the tablet's Remote updates permission.
- **Tablet setup** — The Pro enrollment QR now points to [View Managed 0.1.0-beta.13](https://github.com/smartqasa/view-android/releases/tag/v0.1.0-beta.13). Use it only on a new, unconfigured managed tablet. Update installed apps through their existing channel. Personal **View** and **View Kiosk** use Google Play.

## 0.1.28

Includes **Dash 7.0.3-beta.20**, **SmartQasa View for Home Assistant 0.4.1** and **HA Utilities 2.4.9**. Upgrading from 0.1.27 restarts Home Assistant Core and refreshes Dash. Keep your existing View registrations.

- **Oven controls** — In **More → Administration → Edit layout**, select Home or an Area and add a Home Connect oven under **Layout → Devices**. Choose a mode, tap a preset or enter a temperature. **Preheat** starts the selected cooking program with its current cook time. You can adjust the target while cooking. Dash hides old program readings when cooking ends and distinguishes power off from a lost connection.
- **Door Sensors and Window Sensors** — Highlighted icons show open contacts, muted outlines show closed contacts, and a warning icon marks unavailable readings. The text stays visible as the list updates.
- **Tablet wake** — A dashboard request from a compatible View tablet can dismiss the Dash screensaver even when motion wake is off.
- **Tablet management** — Suite now uses View for tablet controls. The older browser setup, brightness automation blueprint for new installs, and group refresh and reboot scripts have been retired. Check any site automations that call the old scripts. Existing site automations and installed blueprint copies are preserved.

## 0.1.27

Includes **Dash 7.0.3-beta.19**, **SmartQasa View for Home Assistant 0.4.1** and **HA Utilities 2.4.9**. Plan for a Home Assistant Core restart and a Dash refresh when upgrading from 0.1.26. Update Suite first if you use the screensaver. Then update the Android app through its original channel. Keep existing View registrations.

- **Screensaver.** Open **More → Administration → Edit layout → Site settings → Screensaver**. Choose the delay, wake sensitivity and which details to display. Preview the result and save. The clock, date, dedication and movement follow Essentials, with Dash’s weather icons.
- **Tablet wake.** On View Managed beta.12 and View Kiosk internal.2, Dash starts the screensaver after five minutes by default. The first tap wakes the screen. For motion wake, enable **Device settings → Wake on motion** on the tablet and allow camera access. Older clients keep their own timer. View Managed beta.12 has no separate offline clock.
- **Android compatibility.** View Managed beta.12, View Kiosk internal.2 and View internal.5 support local app shortcuts and reporting the installed version with status sharing off. The two tablet apps also supply the Dash battery reading.
- **Sliders.** The active value stays on the right and centered vertically as you drag.
- **View apps.** Home Assistant administrators can now manage apps on a compatible View Managed tablet over a trusted local HTTP connection when explicitly enabled on that tablet. Prefer verified HTTPS. HTTP leaves browser traffic unencrypted. APK downloads still require HTTPS.
- **Provision Tablet** uses the [View Managed 0.1.0-beta.12 enrollment code](https://github.com/smartqasa/view-android/releases/tag/v0.1.0-beta.12) for new tablets only. Update existing tablets in place through their original channel.

## 0.1.26

Includes **Dash 7.0.3-beta.18**, **SmartQasa View for Home Assistant 0.4.0** and **HA Utilities 2.4.9**. Starting the update from 0.1.25 restarts Home Assistant Core and refreshes Dash. Keep existing registrations, layouts and app permissions. Suite leaves Android apps on their current versions.

- **Top bar.** On an unplugged tablet with a local power reading, Battery shows the percentage and a battery icon. Below 20% the icon pulses in rose. The percentage stays steady. New layouts put Battery immediately before Weather. For a saved layout, select **Battery** in the Dash editor’s **Top bar** list.
- **Layout and administration.** Water Heaters is gone from new tab choices. Existing configured tabs and individual heater controls still work. **Site ID** moved to **More → Administration**, under **System**. **Design Dedication** stays in **Home Settings**.
- **Device info.** Firmware follows the installed View version reported by the device. The Home Assistant device page keeps the last shared battery and charging readings through inactivity and restarts. Check **Reported at**. A delivered withdrawal clears the readings, including when an older client withdraws status in the background.
- **Apps.** Set up local Android app shortcuts in the Dash editor. With a compatible client, tapping a shortcut opens the app on that device. Home Assistant administrators can open **More → Administration → View apps** to install or update a signed APK by HTTPS link or uninstall an eligible app on one locally authorized View Managed tablet. This panel cannot launch apps.
- **Provision Tablet** now uses the signed [View Managed 0.1.0-beta.11 enrollment code](https://github.com/smartqasa/view-android/releases/tag/v0.1.0-beta.11) for new tablets only. Update an enrolled tablet through its existing channel.

**Android compatibility.** View Managed beta.11, View internal.4 and View Kiosk internal.1 can report their installed version through ordinary shared status. Newer clients are required for version reporting with sharing off, local app launching, the View tablet battery feed and native warnings. App installation and removal require a newer View Managed client with **Remote app management** enabled and this home’s verified HTTPS connection. Dash can already show the battery on supported Fully tablets.

## 0.1.25

- **SmartQasa View 0.3.2** uses the permissions you choose in **View settings** on each device. Supported actions appear automatically on the Home Assistant device page. The registration gear and its extra checkboxes are gone.
- **Existing registrations** keep their device and entity IDs, names and areas. Saved unchecked options stay disabled, including boxes left unchecked when the old form was submitted. To restore an action, include disabled entities under **Settings → Devices & services → Entities** and enable the specific entity.
- **Check automations before updating.** For **Restart View**, **Clear View cache and reload**, **Reboot Android device**, **Find my phone** and **Stop ringing**, give `button.press` the exact button entity ID or an explicit list of IDs. Broad targets alone cannot trigger these actions. **Capture dashboard** and **Kiosk Mode** require an administrator to act directly on a single device.
- **Android compatibility.** The [View Managed 0.1.0-beta.10 enrollment code](https://github.com/smartqasa/view-android/releases/tag/v0.1.0-beta.10) is unchanged. This client checks finder access locally. Reboot requires device management and Remote maintenance. Separate finder and reboot reports and new first-registration defaults require a later Android client.

Includes Dash 7.0.3-beta.17 and HA Utilities 2.4.9. Updating from 0.1.24 restarts Home Assistant Core and refreshes Dash. Suite leaves client apps and device permissions unchanged.

## 0.1.24

- **Dash on tablets** keeps the area name and summary together and raises them slightly beside the photo. Home uses **Garage** or **Garages**. Music identifies a confirmed speaker as **Group member**.
- **Overview** returns after five idle minutes. Phones keep their current area. Tablets return to their chosen home area. A hidden Overview falls back to the starting tab. Clock keeps its own timer rules.
- **SmartQasa View 0.3.1** preserves direct registrations from 0.3.0. On eligible View Managed tablets, the administrator-only **Kiosk Mode** switch controls protection after local approval. The PIN and app configuration stay in place. Compatible clients can open **More → View settings** when Dash hides the sidebar.
- **Provision Tablet** uses the signed [View Managed 0.1.0-beta.10 enrollment code](https://github.com/smartqasa/view-android/releases/tag/v0.1.0-beta.10) for new Android Device Owner setups. Install View or View Kiosk from Google Play without a QR code. Update existing devices in place through their original channel.
- **Screensaver** now runs inside signed-in Pro Dash when requested by a compatible View client. It uses live weather and an optional dedication. The two public JSON writers are retired. Existing site JSON files remain unchanged. Upgrades with the original Suite-managed Fully screensaver keep a local clock and date at the old address. Review custom screensavers before upgrading.

Includes Dash 7.0.3-beta.16 and HA Utilities 2.4.9. Back up Home Assistant and Suite first. Updating from 0.1.23 restarts Home Assistant Core and refreshes Dash. This update does not install client apps, enroll devices or grant new permissions.

## 0.1.23

- **SmartQasa View 0.3.0** registers each phone or tablet directly in Home Assistant. Tap its name under **SmartQasa View → Phones and tablets** to open its device page. Delete its View registration there to disconnect it.
- **Before updating**, have compatible clients ready and record your existing device and automation references. The upgrade removes the old View shortcuts and controls. Mobile App registrations stay in place. Register each device in the updated View app, then review your permissions and point people, notifications and automations at the new entities. Previous Mobile App clients cannot register directly.
- Each registration gets its own tracker and notification entity. Location sharing is optional. Use **Notifications → Send message** with the new entity. Remote administration and on-demand dashboard capture still require Kiosk mode and explicit permissions.
- **More → Administration → Provision Tablet** now uses the signed [View Android 0.1.0-beta.9 enrollment code](https://github.com/smartqasa/view-android/releases/tag/v0.1.0-beta.9) for new, unconfigured tablets. Existing tablets should update in place through their original channel. Updating Suite leaves client apps unchanged.
- Pro battery monitoring excludes View and Companion battery reports.

Includes Dash 7.0.3-beta.15 and HA Utilities 2.4.9. Back up Home Assistant and Suite before updating. Upgrading from 0.1.22 restarts Home Assistant Core and refreshes Dash.

## 0.1.22

- **SmartQasa View 0.2.2** requires a fresh Kiosk status report for remote administration. Phone mode keeps personal notifications, Find my phone, status reporting and optional location sharing. Mobile App keeps the existing device trackers.
- On the **SmartQasa View** integration page, tap a phone or tablet name beside the arrow to open its existing Mobile App device page. If direct links are unavailable, select **Open View devices** and choose the device there.
- **Capture dashboard** lets a Home Assistant administrator request one image from a compatible kiosk. Capture starts off. Enable it on the kiosk and in its SmartQasa View settings. Opening the image never requests another capture.
- Dash dropdowns follow the active light or dark theme even when the device uses the opposite theme. Older system pickers can still use the device palette.
- **More → Administration → Provision Tablet** now shows the enrollment QR for View Android 0.1.0-beta.7. Updating Suite leaves existing Android installations unchanged. On supported devices, local HTTP requires explicit approval for the selected home network. HTTP traffic, including dashboard images, is unencrypted.

Includes Dash 7.0.3-beta.14 and HA Utilities 2.4.9. Back up Home Assistant and Suite before updating. Upgrading from 0.1.21 restarts Home Assistant Core and refreshes Dash.

## 0.1.21

- Suite Pro Beta now installs and maintains the **SmartQasa View** Home Assistant integration, version 0.1.0.
- With **Mobile App** enabled, an administrator can choose **Settings → Devices & services → Add integration → SmartQasa View** once per home. Select **Open View devices** on the new tile to reach existing device pages. Mobile App keeps ownership of the devices, sensors and notification services.
- Setup is optional. Installing Suite leaves device registrations, permissions and client apps unchanged.

Includes Dash 7.0.3-beta.13 and HA Utilities 2.4.9. Back up Home Assistant and Suite before updating. Upgrading from 0.1.20 restarts Home Assistant Core and refreshes Dash.

## 0.1.20

- Home Assistant administrators can open **More → Administration → System → Set Dash as system default**. After confirmation, everyone using the system default opens Dash. Dash verifies the system setting before switching your own account to **Auto (Use system default)**. Other users keep their personal choices.
- **More → Administration → Tablets → Provision Tablet** shows administrators a QR code for setting up SmartQasa View on a new, unmanaged Android 12+ tablet. The code contains no site address or credentials.
- Suite now includes shared JavaScript files used by pages that load on demand.

Includes Dash 7.0.3-beta.12 and HA Utilities 2.4.9. Back up Home Assistant and Suite before updating. Upgrading from 0.1.19 restarts Home Assistant Core and refreshes Dash. The upgrade leaves dashboard settings unchanged.

## 0.1.18

- **Suite Pro Beta** includes monitoring, maintenance, recorder policy and tablet management.
- The 0.1.18 Pro and Pro Beta listings use the same tested image and retain separate installation records.
- Home Assistant enforces account permissions for delegated actions, configuration and administrative operations. The optional Admin PIN leaves account permissions unchanged.
- Both editions keep scheduled phase transitions and personal dashboard and theme choices.

## 0.1.17

- Open **More → Home Settings** to find **Phase Schedule**, **Phases & Modes** and **Lock Codes**.
- Dash shows only the tools you can use. If none are available, Dash hides Home Settings.
- **Back** returns from an editor or the door picker to Home Settings. Select **Back** again to return to More.

Includes Dash 7.0.3-beta.9. A routine upgrade from 0.1.16 requests a browser refresh and leaves Home Assistant Core running.

## 0.1.16

- Suite now updates references to the 11 Essentials scripts and 10 automations renamed in 0.1.15. It checks active site YAML, included files and the Dash layout.
- Suite backs up each file it changes. The `reference_files` count in the app log shows how many files changed. If a rename would create duplicate keys or conflicting Dash scene buttons, Suite stops before writing.

**Before updating**, back up Home Assistant and the Suite app. Check external routines, dashboards stored by Home Assistant and templates that build entity IDs from separate strings. See the **Documentation** tab for details.

Includes Dash 7.0.3-beta.8. Updating from 0.1.15 restarts Core if site YAML changes. A Dash layout change requests a browser refresh.

## 0.1.15

- Open **More → Phases & Modes** in Dash to add, rename, reorder or remove site phases and modes. Renaming a phase keeps its weekly times.
- The Administration popup now labels the PIN section **Admin Mode**.
- Essentials scripts and automations now use the `smartqasa_` prefix. Dash, monitoring blueprints and the phase scheduler use the new names.

**Before updating**, back up Home Assistant and Suite. Review site-specific references such as `script.system_run_phase` and change them to `script.smartqasa_run_phase` when upgrading. Suite logs old references it finds in active site YAML and Dash layouts. It leaves those files untouched. See the **Documentation** tab for details.

Includes Dash 7.0.3-beta.8. Updating from 0.1.14 restarts Home Assistant Core and refreshes Dash.

## 0.1.14

- Suite now installs, updates and repairs Lucide Icons automatically alongside HA Utilities and Scene Plus.
- Removed the Auto, Adopt and Preserve options. **Previous choices no longer apply.** Suite backs up and replaces local edits at bundled paths. Files outside those paths and existing icon assignments stay in place.

Back up configuration and app data before updating. Updating a running app applies changes immediately. Changes to integration files can restart Home Assistant Core.

## 0.1.13

- On phones, Dash now shows slightly smaller Area titles on Home and in rooms.
- Control tile labels on phones use the same font and size as Device tile labels. Tablet layouts are unchanged.

Includes Dash 7.0.3-beta.7. Updating from 0.1.12 requests a browser refresh.

## 0.1.12

- Dash now uses one private Admin PIN per site. Home Assistant verifies the PIN and stores only a salted hash.
- Only a Home Assistant administrator can set or replace the PIN, even during Admin Mode.
- Open **More → Administration → Set Admin PIN** and enter 6–32 digits twice.

This update restarts Home Assistant Core and refreshes Dash. Includes Dash 7.0.3-beta.6.

## 0.1.11

- In the Dash layout editor, hover over an information icon to see help without losing your place in a field. Move the pointer away or press Escape to dismiss it.
- You can also tab to an icon with the keyboard or tap it on a touchscreen.

Includes Dash 7.0.3-beta.5.

## 0.1.10

- Added the Home Assistant Lucide Icons picker with 2,458 locally hosted icons.
- Added **Auto**, **Adopt** and **Preserve** options. **Auto** leaves existing external installations alone.
- A new picker installation may restart Home Assistant Core. See **Documentation** for the one-time setup.

Dash, HA Utilities, Blueprints, Essentials and Scene Plus have the same files as 0.1.9.
