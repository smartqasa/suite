## 0.1.12

- Dash now uses one private Admin PIN per site. Home Assistant verifies the PIN and stores only a salted hash.
- Only a Home Assistant administrator can set or replace the PIN, even during Admin Mode.
- Existing private PINs keep working. If you used the old helpers, choose a new PIN in **More → Administration → Set Admin PIN** after updating.

This update restarts Home Assistant Core and refreshes Dash. Includes Dash 7.0.3-beta.6.

## 0.1.11

- In the Dash layout editor, hover over an information icon to see help without losing your place in a field. Move the pointer away or press Escape to dismiss it.
- You can also tab to an icon with the keyboard or tap it on a touchscreen.

Includes Dash 7.0.3-beta.5.

## 0.1.10

- Added the Home Assistant Lucide Icons picker with 2,458 locally hosted icons.
- Added **Auto**, **Adopt** and **Preserve** options. **Auto** leaves existing external installations alone.
- A new picker installation may restart Home Assistant Core. See **Documentation** for the one-time setup.

Dash, HA Utilities, Blueprints, Essentials and Scene Plus have the same files as 0.1.9.
