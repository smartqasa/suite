## 0.1.9

**Upgrading from 0.1.5 removes Dry run.** Updating a running app applies changes immediately and may restart Home Assistant Core. To defer changes, stop Suite before updating. Back up your configuration and app data first.

- Added ARM64 support alongside AMD64.
- Moved Suite updates to Home Assistant. Remove calls to the retired component update actions from site automations. Backup and maintenance controls remain available.
- Restores missing Suite files on start and replaces edited copies after backing them up. Keep local changes outside Suite files.
- Retires the old installation marker, legacy updater and `smartqasa.jpg` at known SmartQasa paths, including custom copies of that image.
