# SmartQasa Suite

This preview supports authorized Home Assistant OS systems on AMD64.
A SmartQasa installer must arrange registry access before installation.
Never enter registry credentials in Suite options.

## First start

Installing the app leaves it stopped. Keep **Dry run** on and
**Migrate existing** off for your first start. Select **Start**, then
review the **Log** tab. The preview checks files without changing
Home Assistant configuration or restarting Core.

If the log reports a conflict, keep the existing files and review them
with your installer. Files from a previous installation can remain after
uninstalling an app. Avoid running two installers together.

## Before applying changes

Make a full Home Assistant backup. Have your installer verify the site
configuration, required secrets, monitoring and device automations.
Turning off **Dry run** and restarting Suite can change files and restart
Home Assistant Core. Updating a running app can start the new version
immediately.
