<!-- markdownlint-disable MD033 -->
<p align="center"><img src="https://raw.githubusercontent.com/dckiller51/astrion-custom-dashboard/main/docs/banner_astrion_custom_dashboard.png" alt="Astrion Custom Dashboard"></p>

**Astrion Custom Dashboard** turns the Sanytron Astrion HA100 remote into a dedicated smart-home and AV remote. It replaces the stock launcher with a swipeable dashboard of cards, and you build that dashboard in your browser. It talks to Home Assistant, Harmony, its own IR blaster, and Apple TV and Android TV directly.

This wiki explains how to install it, set it up and get the most out of it.

> 📌 **This wiki describes Astrion 1.6.0.** Everything on these pages is in that version: update the remote to 1.6.0 or later to get all of it.

> 📺 **Your Logitech Harmony died?** Start with **[Coming from Harmony](Coming-from-Harmony)**: what you find again, how to move over, what's different.

## New here? Start with these

| | |
| :--- | :--- |
| **1. [Installation](Installation)** | From the stock remote to a working dashboard, in about 15 minutes. |
| **2. [The remote's web page](Web-Page)** | `http://<remote-ip>:8080`: connect Home Assistant, add devices, back up, update. |
| **3. [The builder](Builder)** | Build pages, cards and key bindings visually, with a live preview. |
| **4. [Physical keys & hotkeys](Hotkeys)** | Make every button do what you want. |

## What can it do?

- **[Cards](Card-Light)**: lights, covers, climate, media, cameras, vacuums, Plex, scenes, remotes… 21 card types (see the sidebar).
- **[Activities](Activities)**: "Watch Apple TV" turns on the TV, the amp and the Apple TV, switches inputs, binds the volume keys and opens the right page.
- **Device control without Home Assistant**: [Harmony Hub](Harmony), the remote's own [IR blaster](IR-Devices) with an IR database, [network IR extenders](IR-Extenders), [Apple TV](Apple-TV), [Android TV](Android-TV), [LG](LG-TV) and [Samsung](Samsung-TV) TVs paired directly, [Zidoo and Eversolo players](Zidoo-and-Eversolo), [Sky boxes](Sky) [Denon / Marantz receivers](Denon-Marantz) and [Yamaha MusicCast devices](Yamaha-MusicCast) added by IP, [Philips Hue lights](Philips-Hue) through their bridge, [Spotify](Spotify), [Sonos speakers](Sonos), [Google Cast devices](Google-Cast), your [Jellyfin apps](Jellyfin) through your Jellyfin server, and a [gaming PC with Playnite](Playnite).
- **[Dock screen](Dock-Screen)**: a night clock with what's playing, while the remote charges.
- **[Battery-friendly standby](Standby-and-Battery)**: the remote stays responsive without draining overnight.
- **[Home Assistant integration](HA-Integration)**: each remote becomes a device in HA (battery, button events, "Find my remote"), and [several remotes](Multiple-Remotes) can share a home.

## Recipes

Short step-by-step guides for common setups, see **[Recipes](Recipes)**:

- A complete Apple TV page
- Open an AV popup with one key
- A Harmony-style "All off" button
- One remote per room with Home Assistant
- Show your amplifier's audio/video info

## dashboard.json reference

The builder writes `dashboard.json` for you. If you prefer editing it by hand, the full reference is here:
**[English](GUIDE_dashboard_json_EN)** · [Français](GUIDE_dashboard_json_FR) · [Deutsch](ANLEITUNG_dashboard_json_DE) · [Italiano](GUIDA_dashboard_json_IT) · [Español](GUIA_dashboard_json_ES)

## Need help?

1. Check the **[FAQ & troubleshooting](FAQ)**.
2. Search the [issues](https://github.com/dckiller51/astrion-custom-dashboard/issues), or open a new one. Include your app version and, if you can, the logs from `http://<remote-ip>:8080/logs`.
3. Come and chat on [Discord](https://discord.gg/jqsSAAXSxB): questions, ideas, beta news.

> 💡 The version you run is shown in the remote's **Settings › About** and on its web page. To update: [Update available](Settings#update-available).
