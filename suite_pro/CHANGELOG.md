## 0.1.115

**Before updating from 0.1.91**, back up Home Assistant, including your Portal layout and recipe book. This release includes HA Utilities 2.4.28 and restarts Home Assistant during the upgrade.

- **Saved recipes** now use a single Categories list. If your recipe book or an imported collection has a separate `tags` field, convert it before updating. Merge the tags into each recipe’s `categories` list and remove the `tags` field. Suite cannot read or automatically convert the old format.
- **Custom Home controls** now use named bars. If `config.layout.home.controls` is a flat list, remove that setting to use the defaults or replace it with groups. For example, `[{"id":"lighting","name":"Lighting","tiles":["light","scenes"]}]` creates one bar.
- **Custom oven settings** have moved. Remove oven assignments from `timer_action`, which now accepts scripts or scenes. Remove the old `oven` field from Home and each Area. To keep an Oven shortcut, set `oven_shortcut` to the oven’s operation sensor ID instead of `true`. Remove the shortcut field if unused.

**What’s new in Portal 7.0.52**

- Expand and reorder Home control bars on each display. Choose which actions appear on phones, tablets or both.
- Tiles have 12px gaps on tablets and 8px gaps on phones, in portrait and landscape.
- Music puts the full-width speaker selector at the top of the player. On phones, use it to manage the group. Sound tiles show the confirmed speaker count.
- Recipes and Timer discover supported ovens automatically. Review the oven, program and temperature before starting heat. Portal asks for confirmation when heating remotely.
- Shopping supports barcode scanning in compatible Android View apps. Review the match before adding an item.
- The camera alert countdown runs smoothly and resets when you touch the alert or receive another alert for that camera.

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

## 0.1.59

**SmartQasa Portal 7.0.8** and **SmartQasa View 0.11.0** add **Show camera** to Home Assistant automations. For example, when someone rings the doorbell, show the live camera on selected View tablets. Choose a timeout from 5 to 300 seconds. Each interaction restarts the countdown on that tablet.

The camera starts muted. On a compatible tablet the alert chimes once, subject to Android notification volume and Do Not Disturb. Use the slider to adjust tablet media volume and **Listen** or **Mute** for camera sound. **Talk** requires microphone permission and a compatible two-way camera. If you include a door lock, tap **Unlock**, check the door name and tap **Confirm**.

**SmartQasa Portal 7.0.8** lets you set tile widths separately for each Area tab. Choose the Area and tab in **Edit layout**, then open **Layout**. Below **Area sections**, choose **Devices** in **Section to edit**. Open **Tab settings** and set **Tab columns** and **Tab height** under **Panel layout**. Single panels use **Overview**.

Choose **1**, **2**, **3** or **Site default**. Existing Area widths carry over, and a lone tile keeps its column width. Three columns fit at 1,000 CSS pixels and up. Phones keep one column. Home keeps its own grid setting.

Restarting Home Assistant now updates the current phase without replaying phase button presses. If you chose Night early, Suite remembers that choice through a restart. Automations that respond directly to phase changes can still run.

For new tablets, **More → Administration → Provision Tablet** now displays the [View Managed 0.1.2 enrollment code](https://github.com/smartqasa/view-android/releases/tag/v0.1.2). Update enrolled tablets in place through View.

Upgrading from 0.1.54 restarts Home Assistant Core and refreshes Portal.

## 0.1.54

Update View on enrolled tablets before restarting Home Assistant. The corrected Android app retries its connection while the integration starts. On protected Managed tablets, the PIN-unlocked permission review can open Android’s microphone prompt while kiosk protection stays on.

**SmartQasa Portal 7.0.4** opens Edit layout on the panel and tab you were viewing. Tap a preview tab to edit its devices. The searchable device picker finds an existing tile by its label, Home Assistant name or entity ID so you can reuse it on another compatible tab. Setup sections start collapsed and new tile names omit redundant type words.

On first use, phones follow device appearance. View Kiosk and View Managed follow sunrise and sunset. Portal remembers your selection at the same home address. Tablet photos have more space below them and motion icons sit slightly lower.

**SmartQasa View 0.10.0** adds seven Android notification commands. Use the existing device action with Companion message and data fields. The matching Android app can request sensor and location updates, control high accuracy and change its connection mode. Kiosk and Managed can also adjust volume, brightness and the View display with the corresponding permissions. Review missing Android permissions in the unlocked View settings drawer.

Since 0.1.43, Dash has become **Portal**. Each panel has one action row above its device tabs. Set the default tile height in Site settings and override it per tab. The View integration also adds zone tracking, timed Live Tracking, background sensor controls, notification actions and replies, Assist, NFC and an Android Auto editor for Personal View.

**More → Administration → Provision Tablet** uses the [View Managed 0.1.1 enrollment code](https://github.com/smartqasa/view-android/releases/tag/v0.1.1) for new tablets. Update enrolled tablets in place.

Plan for a Home Assistant Core restart and a dashboard refresh. Keep existing View registrations. Update the Android app to use the new commands.

## 0.1.43

Dash now uses the tablet layout on compact View Kiosk and View Managed displays and follows the orientation set by the app or browser. Saved layouts stay in place.

- Use the Dash editor to add **Battery** to the top bar. On compatible View tablets the indicator appears when unplugged.
- Door and window lists include state icons. Home Connect oven controls are available as an action or tile.
- **SmartQasa View 0.5.1** is included. To use it, open **Settings → Devices & services** and add SmartQasa View if it is missing. Existing devices keep their registrations.

Pro adds the Dash screensaver and motion settings for compatible View tablets. **More → Administration → Provision Tablet** displays the View Managed beta.20 enrollment code for new tablets.

**Before upgrading from 0.1.19**, check tablets that still use the old Suite screensaver or wallpaper address. The installer retires the original files. Change any saved links and review automations that called the old tablet refresh or reboot scripts. Plan for one Home Assistant Core restart and a dashboard refresh.

## 0.1.18

- First Pro release with scheduled and manual maintenance, managed reporting, history policy and tablet provisioning.
- Shares the tested full build with Suite Pro Beta. Review the monitoring requirements before starting.
- Home Assistant enforces account permissions for delegated actions, configuration and administrative operations. The optional Admin PIN leaves account permissions unchanged.
- Both editions keep scheduled phase transitions and personal dashboard and theme choices.
