# SmartQasa Suite

Choose one app for your Home Assistant OS system. Each includes Dash and its layout editor, HA Utilities, Essentials, Blueprints, Scene Plus and Lucide Icons. All three support AMD64 and ARM64.

| App | What you get |
| --- | --- |
| [SmartQasa Suite](smartqasa_suite/DOCS.md) | Community edition. Run your own phases, modes, schedules and local alerts. Home Assistant handles history, backups and system maintenance. |
| [SmartQasa Suite Pro](smartqasa_suite_pro/DOCS.md) | The full managed edition with scheduled backups, monitoring, recorder policy, tablet provisioning and site controls. Review the required configuration before starting. |
| [SmartQasa Suite (BETA)](smartqasa_suite_beta/DOCS.md) | Preview the full Pro build. A tested Beta can become Pro with the same image. |

**Already using Suite?** Starting with 0.1.18 the original SmartQasa Suite listing delivers Community. If your installation uses managed features, coordinate the move to Pro with your installer before updating. The apps share configuration paths and have separate installation records. Changing editions is a manual process.

## Install

[![Add the SmartQasa Suite repository to Home Assistant](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fsmartqasa%2Fsuite)

1. Use the button above or open **Settings → Apps → Install app → ⋮ → Repositories → Add** and enter `https://github.com/smartqasa/suite`.
2. Choose one app, read its **Documentation** and select **Install**. Home Assistant downloads the matching image without a registry sign-in. The app stays stopped.
3. Make a full backup including configuration and app data. Select **Start** when ready. The installer checks configuration, saves recovery copies and replaces files at Suite paths, including edited copies. It can restart Home Assistant Core.
4. Look for `installed` or `current` in **Log**. Open **Dash** from the sidebar.

Use **Settings → Updates** for future releases of the selected app. Updating a running app can apply changes immediately.
