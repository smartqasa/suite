## 0.1.43

Dash now uses the tablet layout on compact View Kiosk and View Managed displays and follows the orientation set by the app or browser. Saved layouts stay in place.

- Use the Dash editor to add **Battery** to the top bar. On compatible View tablets the indicator appears when unplugged.
- Door and window lists include state icons. Home Connect oven controls are available as an action or tile.
- **SmartQasa View 0.5.1** is included. To use it, open **Settings → Devices & services** and add SmartQasa View if it is missing. Existing devices keep their registrations.

Pro adds the Dash screensaver and motion settings for compatible View tablets. **More → Administration → Provision Tablet** displays the View Managed beta.20 enrollment code for new tablets.

**Before upgrading from 0.1.19**, check tablets that still use the old Suite screensaver or wallpaper address. The installer retires the original files. Change any saved links and review automations that called the old tablet refresh or reboot scripts. Plan for one Home Assistant Core restart and a dashboard refresh.

## 0.1.18

- First Pro release with scheduled and manual maintenance, managed reporting, history policy and tablet provisioning.
- Shares the tested full build with SmartQasa Suite (BETA). Review the monitoring requirements before starting.
- Home Assistant enforces account permissions for delegated actions, configuration and administrative operations. The optional Admin PIN leaves account permissions unchanged.
- Both editions keep scheduled phase transitions and personal dashboard and theme choices.
