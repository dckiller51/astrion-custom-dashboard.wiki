> **Beta**. Tell us how it goes with your bridge and lamps.

Astrion can **control your Philips Hue lights directly through the bridge**, the way the Hue app does: no Home Assistant. Lights, plugs, rooms, zones and scenes, with brightness, colour, white and effects.

Works with the **square Hue bridge (v2)** and the **Hue Bridge Pro**, through their local API (CLIP v2). The first, round bridge isn't supported. The bridge and the remote must be on the **same network**.

## Add a bridge

On the remote's [web page](Web-Page) › **Direct devices** › **Lighting** › **+ Add Hue bridge**:

1. **Find the bridge**: the remote asks Philips' discovery service which bridges are on your network (it needs the internet). Or type its **IP address**: Hue app › Settings › Bridges › ⓘ, or your router's list of devices.
2. Press the **round button on top of the bridge**.
3. Within **30 seconds**, click **Pair**. The page says what the bridge has: *12 lights · 4 rooms and zones · 20 scenes*.

The list then shows the bridge, its address, what it has, and its state: **● connected** or **○ not answering**.

The key the bridge gives stays on the remote: the web page only knows the bridge is paired. Paired again (a reset, a new address), the bridge keeps its entities.

## What you get

Everything the bridge has becomes an entity that Astrion answers itself, shaped like Home Assistant's own Hue integration:

| Entity | |
| :--- | :--- |
| `light.hue_<name>` | Each **light** and **plug**: on / off, brightness, colour, white (within the lamp's own range), effects |
| `light.hue_<room>` | Each **room** and **zone**: all its lights at once; `entity_id` lists them |
| `light.hue_all` | The **whole home** |
| `scene.hue_<room>_<scene>` | Each **scene**: `on` while it's the room's active scene |

Names become ids without accents or spaces: *Salle à manger* → `light.hue_salle_a_manger`, scene *Détente* of the *Salon* → `scene.hue_salon_detente`. Two with the same name get `_2`, `_3`…

**Renamed in the Hue app?** The entity keeps its id, so your cards, buttons and hotkeys keep working. Only a new light gets an id from its name.

**A lamp off at the wall** (no power, out of the bridge's reach) shows as *unavailable*, as in the Hue app.

## Use them

| Card / feature | With Hue |
| :--- | :--- |
| **[Light card](Card-Light)** | As is: tap to switch, brightness slider, and the long-press popup's **Colour** (swatches and wheel), **White** (warm to cool) and **Effects** (candle, fire, sparkle… what the lamp has) panels. A room or zone too |
| **[Scene grid](Card-SceneGrid)** / **[Button grid](Card-ButtonGrid)** | `scene.turn_on` on a `scene.hue_…`, `light.toggle` on a light or a room |
| **Hotkeys** | *Call a service*: `light.toggle`, `light.turn_on` (with `brightness_pct`, `color_temp_kelvin`, `rgb_color`…), `scene.turn_on` |
| **Activities** | A light or a room as a device: on when the Activity starts, off when it ends (a dimmed living room for a film) |

The service data Home Assistant's light takes works the same: `brightness_pct`, `brightness`, `brightness_step_pct`, `color_temp_kelvin`, `rgb_color`, `hs_color`, `xy_color`, `effect`, `flash`, `transition` (seconds). For a scene, `transition` and `dynamic: true` (its dynamic palette).

## How it stays up to date

The remote reads everything once, then the bridge **pushes every change** (its event stream): a light switched from the Hue app, a wall switch or an automation shows on the remote at once. When the remote's screen stays off a while, it stops listening; on wake it reads everything again.

The bridge takes about ten commands a second for a light and **one a second for a room**: dragging a room's brightness sends the last value.

## Next to Home Assistant

The bridge accepts several apps at once: Astrion works next to Home Assistant's Hue integration and the Hue app. The `light.hue_…` entities are Astrion's own, on the remote; Home Assistant's (`light.salon`…) still work from the remote too if you prefer them.

## Troubleshooting

| Symptom | What to do |
|---|---|
| *No bridge found* | The search needs the internet, and Philips answers it about once every 15 minutes: type the bridge's IP instead |
| *the bridge's button wasn't pressed in time* | Press the button, then click **Pair** within 30 seconds |
| *isn't a Hue bridge* / *only the square bridge…* | Check the address; the first, round bridge doesn't have the API Astrion uses |
| **○ not answering** | The bridge is off or has a new address: check it in the Hue app, then pair it again at its new address (it keeps its entities) |
| A lamp is *unavailable* | Its power is off, or it's out of the bridge's reach: as in the Hue app |
| A lamp doesn't show | It's added to the bridge but in no room: it still has its `light.hue_…`; give it a room in the Hue app to have it in a room's entity too |

The remote's log (*Settings › Save the log*) says what the bridge refused, if anything.
