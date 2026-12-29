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

**Installation can restart Home Assistant Core.** Back up the home and app data first. Review the current Portal layout and panel registration before updating. This release has no automatic conversion of earlier installations. See [installation and recovery](DOCS.md#install-and-verify).

## 0.1.54

Update View on enrolled tablets before restarting Home Assistant. The corrected Android app retries its connection while the integration starts. On protected Managed tablets, the PIN-unlocked permission review can open Android’s microphone prompt while kiosk protection stays on.

**SmartQasa Portal 7.0.4** opens Edit layout on the panel and tab you were viewing. Tap a preview tab to edit its devices. The searchable device picker finds an existing tile by its label, Home Assistant name or entity ID so you can reuse it on another compatible tab. Setup sections start collapsed and new tile names omit redundant type words.

On first use, phones follow device appearance. View Kiosk and View Managed follow sunrise and sunset. Portal remembers your selection at the same home address. Tablet photos have more space below them and motion icons sit slightly lower.

**SmartQasa View 0.10.0** adds seven Android notification commands. Use the existing device action with Companion message and data fields. The matching Android app can request sensor and location updates, control high accuracy and change its connection mode. Kiosk and Managed can also adjust volume, brightness and the View display with the corresponding permissions. Review missing Android permissions in the unlocked View settings drawer.

Since 0.1.43, Dash has become **Portal**. Each panel has one action row above its device tabs. Set the default tile height in Site settings and override it per tab. The View integration also adds zone tracking, timed Live Tracking, background sensor controls, notification actions and replies, Assist, NFC and an Android Auto editor for Personal View.

Plan for a Home Assistant Core restart and a dashboard refresh. Keep existing View registrations. Update the Android app to use the new commands.

## 0.1.43

Dash now uses the tablet layout on compact View Kiosk and View Managed displays and follows the orientation set by the app or browser. Saved layouts stay in place.

- Use the Dash editor to add **Battery** to the top bar. On compatible View tablets the indicator appears when unplugged.
- Door and window lists include state icons. Home Connect oven controls are available as an action or tile.
- **SmartQasa View 0.5.1** is included. To use it, open **Settings → Devices & services** and add SmartQasa View if it is missing. Existing devices keep their registrations.

When upgrading from 0.1.19, allow time for Home Assistant Core to restart. Reload Dash in your browser after the installer finishes.

## 0.1.18

- This listing delivers Suite Home. Review the edition in **Documentation** before updating an existing managed installation.
- Keep Dash, its layout editor, phase and mode scheduling, Scene Plus, blueprints and local device controls. Select your own destination for battery, entity and UPS alerts.
- Home Assistant manages history, system maintenance and backups. Opening Dash preserves Fully Kiosk settings. The installer still checks configuration and can restart Core.
- Lucide Icons is bundled and updated with Suite. The old icon picker installation setting has retired.
- Home Assistant enforces account permissions for delegated actions, configuration and administrative operations. The optional Admin PIN leaves account permissions unchanged.
- Both editions keep scheduled phase transitions and personal dashboard and theme choices.

## 0.1.13

**Updating from 0.1.9 restarts Home Assistant Core and refreshes Dash.** Back up your configuration and app data first. To schedule the restart, stop Suite before updating and select **Start** when ready.

- Dash uses one private Admin PIN per site. Only a Home Assistant administrator can set or change it under **More → Administration**.
- Home Assistant’s Lucide Icons picker adds 2,458 searchable icons. The default **Auto** setting leaves external installations alone. See **Documentation** for the one-time setup.
- In the Dash layout editor, hover over an information icon, tab to it or tap it to read help.
- On phones, Area titles are smaller on Home and in rooms. Control and Device labels now use the same font and size.

Includes Dash 7.0.3-beta.7.

## 0.1.9

**Upgrading from 0.1.5 removes Dry run.** Updating a running app applies changes immediately and may restart Home Assistant Core. To defer changes, stop Suite before updating. Back up your configuration and app data first.

- Added ARM64 support alongside AMD64.
- Moved Suite updates to Home Assistant. Remove calls to the retired component update actions from site automations. Backup and maintenance controls remain available.
- Restores missing Suite files on start and replaces edited copies after backing them up. Keep local changes outside Suite files.
- Retires the old installation marker, legacy updater and `smartqasa.jpg` at known SmartQasa paths, including custom copies of that image.
