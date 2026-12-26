# SmartQasa Suite

Choose one app for your Home Assistant OS system. Both editions include SmartQasa Portal and its layout editor, HA Utilities, Essentials, Blueprints, Scene Plus and Lucide Icons. Each supports AMD64 and ARM64.

| Edition | Stable | Beta |
| --- | --- | --- |
| Home | [SmartQasa Suite Home](smartqasa_suite_home/DOCS.md) | [SmartQasa Suite Home Beta](smartqasa_suite_home_beta/DOCS.md) |
| Pro | [SmartQasa Suite Pro](smartqasa_suite_pro/DOCS.md) | [SmartQasa Suite Pro Beta](smartqasa_suite_pro_beta/DOCS.md) |

**Suite Home** gives you local controls, phase and mode schedules, and alerts you direct yourself. Home Assistant manages backups, system maintenance and history.

**Suite Pro** adds scheduled backups, managed monitoring, recorder policy, tablet provisioning and site controls. Review the required configuration before starting either Pro app.

Use stable for everyday operation or beta to preview changes in your edition. Each edition has its own release schedule. Install only one app because all four share configuration paths.

## Install

[![Add the SmartQasa Suite repository to Home Assistant](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fsmartqasa%2Fsuite)

1. Use the button above or open **Settings → Apps → Install app → ⋮ → Repositories → Add** and enter `https://github.com/smartqasa/suite`.
2. Choose one app, read its **Documentation** and select **Install**. Home Assistant downloads the matching image without a registry sign-in. The app stays stopped.
3. Make a full backup including configuration and app data. Select **Start** when ready. The installer checks configuration, saves recovery copies and replaces files at Suite paths, including edited copies. It can restart Home Assistant Core.
4. Look for `installed` or `current` in **Log**. Open **Portal** from the sidebar.

Use **Settings → Updates** for future releases of the selected app. Updating a running app can apply changes immediately.
