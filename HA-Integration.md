The **[Astrion Custom Dashboard integration](https://github.com/dckiller51/ha-astrion-custom-dashboard)** adds each remote to Home Assistant as a **device**. You can see its battery, change its page, start and stop Activities, react to its buttons, and ring it when it's lost.

> This is the other direction from [Home Assistant](Home-Assistant). That page connects the **remote to Home Assistant**, to control your entities. This one brings the **remote into Home Assistant**. You can use either or both.

## Install

**HACS (recommended)**: HACS › ⋮ › *Custom repositories* › add `https://github.com/dckiller51/ha-astrion-custom-dashboard` (type *Integration*), install **Astrion Custom Dashboard**, restart Home Assistant.

**Manual**: copy `custom_components/astrion_custom` into your Home Assistant `custom_components/` folder, then restart.

Requires Home Assistant **2026.9** or newer.

> **Coming from 2026.11.0 or earlier?** The integration's domain is now **`astrion_custom`**. It used to be `astrion`, the same as Sanytron's official *Astrion Home* integration, so only one of them could load; both now install side by side. After updating:
> 1. HACS removes the old `custom_components/astrion` folder by itself (installed by hand: delete it);
> 2. restart;
> 3. delete the old entry in *Devices & services* and add the remote again;
> 4. paste the new entry's **webhook id** (its **Configure**) on the remote's web page, as in [Add a remote](#add-a-remote) below;
> 5. rename the services in your automations (`astrion.ring` → `astrion_custom.ring`, and so on).
>
> The `astrion_event` event doesn't change.

## Add a remote

*Settings › Devices & services › Add integration › **Astrion Custom Dashboard***, then enter the remote's **IP address** (port `8080` by default).

### Password

If the remote's web page has a **password** (*Settings › Web configuration* on the remote), enter it in the **Password** field when adding the remote; otherwise leave it empty. Set or changed it later on the remote? Home Assistant shows a **re-authentication** notice: click it and type the new password. The entry's **Reconfigure** also takes it (empty keeps the saved one). Needs the integration 2026.11.0 or later.

Then **turn on push** (strongly recommended):

1. On the integration, click **Configure**: it shows a **webhook id**. Tick the box to create one if none is shown.
2. Paste that id into the remote's [web page](Web-Page) › *Home Assistant › Connection settings* › **Webhook id**.

With push on, the remote reports its page, Activities, battery and button presses as they happen, and the integration polls it only every 5 minutes instead of every 10 seconds. That means faster updates and a longer battery life.

## What you get, per remote

| Entity | What it does |
| :--- | :--- |
| **Page** (`select`) | The page on screen. Pick another one to switch the remote to it. |
| **Current page** (`sensor`) | The page on screen, read-only. |
| **Activity (*room*)** (`select`) | One per room: lists that room's [Activities](Activities) plus **Off**. Picking one starts it, *Off* stops it. A Harmony Activity powers off only its own hub. |
| **Active activity (*room*)** (`sensor`) | The Activity running in that room, or `unknown`. |
| **Battery level** (`sensor`) | In %. |
| **Charging** (`binary_sensor`) | On its dock or not. |
| **Connectivity** (`binary_sensor`) | Whether the remote answers. |
| **Last seen** (`sensor`) | When the remote last answered or pushed something. |
| **Find my remote** (`button`) | Rings the remote for a few seconds. |
| **App update** (`update`) | Shows when a new Astrion version is available. |

New rooms appear by themselves after you edit `dashboard.json`, at the next refresh.

## Services

```yaml
# Show a page
service: astrion_custom.set_page
data:
  page: "Media"
  device_id: abc123          # optional: one remote (omit = every remote)

# Start an Activity by id
service: astrion_custom.start_activity
data:
  activity_id: "watch_apple_tv"

# Stop the Activity of a room
service: astrion_custom.stop_activity
data:
  room: "Living room"

# Find my remote, your way
service: astrion_custom.ring
data:
  sound: alarm               # ringtone | alarm | notification
  volume: 90                 # 1-100 %
  duration: 20               # 1-60 s
  device_id: abc123          # optional: omit to ring every remote
```

## Reacting to the remote's buttons

Set a hotkey's action to **Home Assistant event** in the builder (see [Hotkeys](Hotkeys)), give it a name (e.g. `movie_scene`), and use it as a trigger. There are two events, so pick one:

**`astrion_event`** (via the integration, needs **push**): carries the Home Assistant **device_id**, so you can target a remote from the UI.

```yaml
trigger:
  - platform: event
    event_type: astrion_event
    event_data:
      event: movie_scene
      device_id: abc123      # optional: only this remote
```

**`astrion_button`** (sent by the remote itself, needs an **administrator** token on the remote, no integration required).

```yaml
trigger:
  - platform: event
    event_type: astrion_button
    event_data:
      event: movie_scene
      remote_name: Living room   # optional
```

Both carry: `event`, `key` (e.g. `RED_BUTTON`), `long` (true for a long press), `page`, `remote_id`, `remote_name`.

## Remote's IP changed? New remote?

- **With push on**, the integration follows the remote to its new IP by itself.
- **Without push**, add the integration again with the new IP: the existing entry is updated, nothing is duplicated. Or use **Reconfigure** on the entry.
- **Replacing a remote**: **Reconfigure** the old entry with the new remote's IP. The new remote takes over the old one's device, entities and automations.

## Automation ideas

- **Low battery**: notify when *Battery level* < 15 % and *Charging* is off.
- **Lost remote at night**: a dashboard button calling `astrion_custom.ring` with `sound: alarm`.
- **Doorbell**: `astrion_custom.set_page` to your camera page on every remote (or use the page's *Auto-open* setting, see [Builder](Builder#page-settings-)).
- **Movie time**: on `astrion_event` `movie_scene`, dim the lights and close the blinds.
- **Good night**: when everyone's in bed, `astrion_custom.stop_activity` for each room.

See also: [Several remotes](Multiple-Remotes) · [Home Assistant](Home-Assistant)
