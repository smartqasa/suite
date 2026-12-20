## 0.1.18

- The original listing now delivers Community. Review the edition in **Documentation** before updating an existing managed installation.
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
