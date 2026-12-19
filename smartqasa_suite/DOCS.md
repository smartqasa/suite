# SmartQasa Suite

This preview supports Home Assistant OS on AMD64. Installation downloads the
public image without registry credentials and leaves the app stopped.

## Preview changes

Keep `dry_run` on and `migrate_existing` off. Select **Start**, then open
**Log**. The preview checks files without changing Home Assistant configuration
or restarting Core. It does not validate secrets or run automations.

## Apply changes

1. Make a full Home Assistant backup. Resolve any conflicts reported in the
   log. Earlier installations can leave files behind. Avoid running two
   installers together.
2. Set `smartqasa_system_pin` and `monitor_auth_token` in Home Assistant
   secrets. Review device automations and the system health and Watchman
   reports sent to SmartQasa monitoring.
3. Turn off `dry_run`, save and restart Suite. This can change configuration
   files and restart Home Assistant Core. Check **Log** for `installed` or
   `current`.

Updating a running app can start the new version immediately.
