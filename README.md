# SmartQasa Suite

SmartQasa Suite brings Dash, HA Utilities, Blueprints, Essentials and Scene Plus together in one proprietary Home Assistant app.

## Choose a channel

| App | Who it’s for |
| --- | --- |
| [SmartQasa Suite](smartqasa_suite/DOCS.md) | Stable releases for everyday use |
| [SmartQasa Suite (BETA)](smartqasa_suite_beta/DOCS.md) | Early releases for testing changes before they reach Stable |

Choose one app per Home Assistant system. Both use the same SmartQasa files and keep separate installation records.

## Install

[![Add the SmartQasa Suite repository to Home Assistant](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fsmartqasa%2Fsuite)

1. Use the button above or open **Settings → Apps → Install app → ⋮ → Repositories → Add** and enter `https://github.com/smartqasa/suite`.
2. Choose your channel in the App Store and select **Install**. The app stays stopped. No GitHub sign-in is needed.
3. Read the app’s **Documentation** before selecting **Start**. Starting Beta backs up and replaces files at Suite’s installation paths, including local edits, and can restart Home Assistant Core.

Use **Settings → Updates** to update the installed channel. Stable supports Home Assistant OS on 64-bit Intel and AMD systems. Beta also supports 64-bit ARM systems, including Home Assistant Green, Yellow and Blue, Raspberry Pi 4 and 5, and ODROID-N2+. Home Assistant selects the matching download automatically.
