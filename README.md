# SmartQasa Suite

Choose **one app per Home Assistant OS system**. Each app includes Portal (formerly Dash) and its layout editor, HA Utilities, Essentials, Blueprints, Scene Plus and Lucide Icons. All four support AMD64 and ARM64.

| Edition | Stable | Beta |
| --- | --- | --- |
| Community | [SmartQasa Suite](smartqasa_suite/DOCS.md) | [SmartQasa Suite Beta](smartqasa_suite_community_beta/DOCS.md) |
| Pro | [SmartQasa Suite Pro](smartqasa_suite_pro/DOCS.md) | [SmartQasa Suite Pro Beta](smartqasa_suite_beta/DOCS.md) |

**Community** provides local controls, phase and mode schedules, and alerts you direct yourself. Home Assistant manages backups, system maintenance and history. No monitoring credentials are required.

**Pro** adds scheduled backups, managed monitoring, recorder policy, tablet provisioning and site controls. Review the required configuration before starting either Pro app.

Choose stable for everyday use or the matching beta to preview changes. Both betas come from the same development revision. Each stable app advances independently when its own beta is ready.

## Already using Suite?

- **SmartQasa Suite (BETA)** is now **SmartQasa Suite Pro Beta**. Its app identity, installation records and Pro image stay the same. Keep that listing to continue testing Pro.
- **SmartQasa Suite Beta** is a separate Community preview. Installing it creates a separate app record.
- From 0.1.18 the original **SmartQasa Suite** listing delivers Community. If you use managed features, coordinate the move to Pro with your installer before updating.

All four apps share configuration paths and keep separate installation records. Changing editions or channels is a manual process.

## Install

[![Add the SmartQasa Suite repository to Home Assistant](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fsmartqasa%2Fsuite)

1. Use the button above or open **Settings → Apps → Install app → ⋮ → Repositories → Add** and enter `https://github.com/smartqasa/suite`.
2. Choose one app, read its **Documentation** and select **Install**. Home Assistant downloads the matching image without a registry sign-in. The app stays stopped.
3. Make a full backup including configuration and app data. Select **Start** when ready. The installer checks configuration, saves recovery copies and replaces files at Suite paths, including edited copies. It can restart Home Assistant Core.
4. Look for `installed` or `current` in **Log**. Open **Dash** from the sidebar.

Use **Settings → Updates** for future releases of the selected app. Updating a running app can apply changes immediately.
