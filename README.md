# SmartQasa Suite

**AMD64 preview for Home Assistant OS**

SmartQasa Suite brings Dash, HA Utilities, Blueprints, Essentials and Scene Plus together in one proprietary app. Home Assistant downloads the public image without registry credentials.

## Add the repository

Open the repository dialog in Home Assistant, then select **Add**.

[![Add the SmartQasa Suite repository to Home Assistant](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fsmartqasa%2Fsuite)

### Add it manually

1. Go to **Settings → Apps → Install app**.
2. Open the **⋮** menu in the upper right and select **Repositories → Add**.
3. Paste `https://github.com/smartqasa/suite` into **URL** and select **Add**.

## Install SmartQasa Suite

1. Go to **Settings → Apps → Install app** and choose **SmartQasa Suite** from this repository.
2. Select **Install**. The app stays stopped with **Start on boot** off.
3. Read the [first-start guide](smartqasa_suite/DOCS.md). Leave `dry_run` on, select **Start** and review the proposed changes in **Log**.
