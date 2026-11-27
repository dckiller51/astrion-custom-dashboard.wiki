The builder is where you design the dashboard. Open it from the remote's [web page](Web-Page) (**Dashboard builder**) or directly at:

```text
http://<remote-ip>:8080/builder/
```

You edit visually, a live preview of the remote shows the result, and **Save to device** applies it to the remote in a second. No JSON to write by hand, although the JSON is always there if you want it.

The builder follows your browser's language: English, French, German, Italian or Spanish.

**On a phone**, the builder fits the screen: the preview and the page list come first, the settings below, one column. Scan the QR code in the remote's **Settings › Web configuration** to open it, and add it to your home screen (see [Installation](Installation#5-open-the-remotes-web-page)). A computer stays more comfortable for big dashboards.

> 💡 Open it **from the remote**, not from a saved copy. That way it loads the remote's current `dashboard.json`, shows live Home Assistant data in the preview, offers your entities and icons in the pickers, and can save straight to the device.

## The screen at a glance

- **Left: the settings**, in numbered sections.
- **Right: the preview**, with the page tabs on top and the remote's screen and keys below. Tap the screen to edit at full size.

The header shows the **installed** version, then the latest **official** release and, with **Beta** ticked, the latest **beta**. Each one says how it compares with the installed version: **✅ installed**, **⬆️** with an install button when it's newer, or *older than the installed version*. On a beta, the official release is often older: nothing to install.

While the remote sends your dashboard, a **Loading…** screen blocks editing: a change made before it arrives would be lost. **Save to device** sits in the preview's header, which stays on screen while you scroll.

## Pages

The pages are listed **beside the remote**, as a tree: sub-pages are indented under their parent page. On a narrow window the list goes above the remote.

- **Click** a page to show it on the remote.
- **Drag** a page onto the **top or bottom edge** of another to place it there (it takes that page's parent), or onto its **middle** to make it a **sub-page**. A page can't go under one of its own sub-pages.
- **▸ / ▾** folds or unfolds a page's sub-pages.
- **✎** opens the page settings, **+** on a page adds a sub-page to it, **+** at the top adds a page.
- **🏠** marks the **start page** (shown when the remote boots), **⧉** a page opened as a popup, **🎬** a page shown only while its Activity runs, **🙈** a page never shown (opened only by a tile, a key or a linked page).

The order of the list is the order you swipe through the pages on the remote. Under the list, **Swipe left / right to change page**: untick it and pages change only with buttons and tiles, hotkeys and the page dots, so a light touch never lands on another page by accident (`"swipePages": false` in `dashboard.json`). **Show the page bar**: untick it and the bar under the pages (dots, page name, "‹ back") is gone and the pages get its height, for a remote whose pages change only with its keys and tiles (`"showPageIndicator": false`). A page's linked page, opened by swiping up on that bar, goes with it. **‹ › buttons on the page bar** (1.6.4): previous and next page with a tap, as a swipe would go (`"pageArrows": true`). **Page bar: at the top / at the bottom** (1.6.4): the bar above the pages instead of under them (`"pageBarPosition": "top"`). Either way it stays on screen: the page scrolls, not the bar. A tile or a hotkey can also go to the **next page** or the **previous page** (at the end of its page list).

### Page settings (✎)

| Setting | What it does |
| :--- | :--- |
| **Name** | Shown in the tabs; also what hotkeys and tiles use to open the page. |
| **Start page** | Shown when the remote starts. |
| **Move between the page's buttons with the arrow keys** | On by default: arrow keys without a [hotkey](Hotkeys) on this page move a highlight from button to button, and OK presses it. Untick it if you only use the touch screen: those keys then do nothing on this page, and no highlight appears. |
| **Parent page** + **Return-to-parent button** | Makes this a "child" page (e.g. *TV › Inputs*): a key (BACK by default) jumps back to the parent. |
| **Linked page** + **How it opens** | Swiping **up** from the page dots opens another page, full screen or as a **popup** over the current one. Handy for a "more controls" page. |
| **Auto-open when this entity's state is…** | Jumps to this page (or pops it up) when an entity changes, e.g. a doorbell. **…and auto-close when** closes it again. Several states can be given, separated by commas, e.g. `on, off, idle`. Example: a page with the media player card in full view that pops up while `media_player.zidoo_zidoo` is `playing` and closes when it is `on, off` (playback over or player off; it stays while paused). |
| **Hide unless this Activity is running** | The page's dot only appears while that [Activity](Activities) is on. **Hide completely** also skips it when swiping. **Never shown** (`"hiddenUnlessActivity": "__never__"`, 🙈 in the list): no dot, never reached by a swipe, only opened by a tile, a key or a linked page — a popup page, say. No more made-up Activity for it. |
| **Opened as a popup by a tile or a key** | Ticked by itself when a tile, a button or a [hotkey](Hotkeys) opens this page as a popup. Tick it yourself if something else does. |
| **Popup size & position** | Width, height (% of screen) and position, used whenever this page opens as a popup: linked page, auto-open, a tile, or a [hotkey](Hotkeys). **Auto** height (`"popupHeight": "auto"`): the popup is as tall as the page's cards, centred, up to almost the screen (then the page scrolls): no need to find the right percentage. **Hide the popup's title** leaves out the page's name above it: only a small ✕ floating in its top-right corner, over the page, so the page starts at the top (`"popupHideTitle": true`). Tapping outside the popup closes it too: handy when a full card has a button under the ✕. |
| **Delete page** | Removes the page and everything on it. You're asked to confirm. |

## Cards

- **+ (bottom right of the preview screen)**: add a card. A **gallery** opens: the card types as tiles with a line on what each does, in tabs (**Lights & home**, **Media & TV**, **Shortcuts & grids**, **Layout**, **Advanced**) and with a **search**. The **For a device** tab starts from a device of your [catalogue](Web-Page#home-assistant): pick it, and the builder offers the cards that suit it, already filled in (for a Zidoo: the media player in full view with its apps, its TV remote, its sources; for an Apple TV: its remote). Pick a tile, fill in the form, then **Add card to page**; **← Other card types** goes back to the gallery.
- **⧉ on a card**: copies it to other pages. Tick the pages (or **All**), choose **At the top** or **At the bottom**, then **Copy**: e.g. a scene grid of page buttons (Home, Activities, Lights, Shutters…) at the top of every page, as a menu.
- **✎** on a card: edit it. **✕**: delete it, after a confirmation.
- **↑ / ↓**, or **drag** a card: reorder.

Each card type has its own form, and its own wiki page in the sidebar. Entities are picked from the [device catalogue](Web-Page#home-assistant) you set up on the web page, so you choose names, not raw ids.

Card types are grouped: **Common**, **Media**, **Grids**, **Remotes**, **Home & layout**. Every card type has its own form; **Advanced (raw options)** only holds *Other / custom type…*, where you type a card's type and options as JSON. A [Row](Card-Row)'s cards are edited with the same forms, one after the other.

**Folding sections**: the big forms (media player, TV remote, Apple TV remote) are split into **Essentials** (open), **Display**, **Controls**, **Apps & sources**, **Search, queue** and **Advanced**. Each closed section shows how many of its settings differ from a new card's (and how many apps it has), so you see at a glance what a card changes.

## The sections on the left

| Section | What's there |
| :--- | :--- |
| **1. Hotkeys** | What every physical key does: [Physical keys & hotkeys](Hotkeys). In the list, the **Global** / **Page** label is **green** when the key works on the page shown, **amber** when it doesn't there (a global key replaced by this page's own key). |
| **2. Activities** | Multi-device "Watch TV" scenes: [Activities](Activities). |
| **3. Theme & Colors** ▸ | Every colour of the dashboard (backgrounds, text, accents, status), with a live preview and *Reset to defaults*. |
| **4. Dock screen** ▸ | What the remote shows on its charger: [Dock screen](Dock-Screen). |
| **5. Standby & battery** ▸ | Quiet mode, motion wake, screen timeout: [Standby & battery](Standby-and-Battery). |
| **6. Import / export JSON** ▸ | The resulting `dashboard.json` (**Copy JSON**, **Download dashboard.json**), and **Load an existing dashboard.json**: paste a file to edit it, or **Start over**. Opened from the remote, the current dashboard is already loaded. |

Sections 3 to 6 are **folded**: you set them once. Click a title to open it; the builder remembers which ones you left open.

## Saving

- **Save to device** (next to *Preview*, or at the bottom of the left side): the remote reloads the dashboard right away. Nothing else to do. Add a **note** in the field at the bottom (*"new Apple TV page"*) to find this version later.
- **In a card's editor**, **Save changes** saves the **card**. In a scene or button grid, a scene or button you filled in is only in the card once you click **+ Add … to this card**. Forgot? **Save changes** asks whether to add it first. While you edit one, its **Save** button is green and **Cancel edit** red.
- **Entities renamed or added in Home Assistant**: the builder re-reads them from Home Assistant when it opens. Already open? **🔄** above the preview reloads them.
- **Download dashboard.json**: keep a copy, or edit it by hand. The [web page](Web-Page) can restore it later.

## Undo and version history

**Undo / redo**: **↶ ↷** above the preview, or **Ctrl+Z** / **Ctrl+Y** (Ctrl+Shift+Z) outside a text field. Every change can be undone: a card, a hotkey, the theme, an Activity… Quick changes in a row (typing a colour, moving a slider) count as one step. It works before saving, and after too: undo, then **Save to device** again.

**Version history (🕘)**: the remote keeps **every save** — from the builder or from its web page — in `/sdcard/astrion/history`: the last 30, plus the versions you **pin**. For each version: date, number of pages and cards, your note, and:

| Action | Does |
| :--- | :--- |
| **Open in the editor** | Loads that version in the builder to look at it. Nothing changes on the remote until you **Save to device**; ↶ brings back what you had. |
| **Restore on the remote** | Puts that version back on the remote right away. The current one stays in the history, so a restore can be undone too. |
| **Download** | Saves it as a `.json` file, a backup like any other. |
| **Pin** | Never deleted automatically. Pin *"my config that works"*. |
| **Note** | Type in the field to describe the version. |
| **Delete** | Removes it from the history. |

A change made outside the web page (a setting changed on the remote, a file copied by hand) is kept too, as a version marked *changed outside the builder*, before the next save replaces it.

> 💡 Try anything: if you don't like it, **↶**, or **Restore** the version from before.

Sends from the [Astrion Config Manager](Astrion-Config-Manager) add-on are kept in this history too.

**Direct links**: `http://<remote-ip>:8080/builder/#page=Living%20room` opens the builder on that page, `…&card=2` on that card's form, `#activity=watch_tv` on an Activity, `#hotkeys` on the keys, `#history` on the history. Handy in a bookmark, or from tools: see [Web API](Web-API#opening-the-builder-at-the-right-place).

## Tips

- **Start small**: one page, one card, *Save to device*, check on the remote. Then grow.
- The preview uses **live Home Assistant data** when opened from the remote, and example data otherwise.
- Want to edit `dashboard.json` by hand? See the reference: [EN](GUIDE_dashboard_json_EN) · [FR](GUIDE_dashboard_json_FR) · [DE](ANLEITUNG_dashboard_json_DE) · [IT](GUIDA_dashboard_json_IT) · [ES](GUIA_dashboard_json_ES).
