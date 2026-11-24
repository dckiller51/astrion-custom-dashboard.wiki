Astrion can **control a gaming or media PC running [Playnite](https://playnite.link)**, without Home Assistant: the game running with its cover, your games, starting one, and turning the PC on and off, from the [media player](Card-MediaPlayer) and [media remote](Card-MediaRemote) cards, buttons, hotkeys and [Activities](Activities).

It needs a small free extension in Playnite: **[Astrion Custom Dashboard for Playnite](https://github.com/dckiller51/astrion-custom-dashboard-playnite)**.

<table>
  <tr>
    <td align="center"><img src="images/playnite/playnite_media_player.png" width="220" alt="Media player card showing the game running on the PC, with its cover" /><br><em>The game running, with its cover</em></td>
    <td align="center"><img src="images/playnite/playnite_sources_covers.png" width="220" alt="Sources pop-up showing the PC's games as covers" /><br><em>Sources: your games as covers</em></td>
    <td align="center"><img src="images/playnite/playnite_source_select.png" width="220" alt="Media player and source select cards for the PC" /><br><em>With a source select card</em></td>
  </tr>
</table>

## Add a PC

### 1. Install the extension in Playnite

1. Download `AstrionCustomDashboard.pext` from the [extension's releases](https://github.com/dckiller51/astrion-custom-dashboard-playnite/releases/latest) and open it: Playnite asks to install it. Restart Playnite.
2. Playnite shows a notification with a **6-digit code**. In desktop mode it's also in *Extensions › Astrion Custom Dashboard › Show the code for the remote*.
3. Let the remote reach the PC on port **8095**, once, in a command prompt opened **as administrator**:
   ```
   netsh advfirewall firewall add rule name="Astrion Custom Dashboard Playnite" dir=in action=allow protocol=TCP localport=8095 profile=private
   ```
   (Or allow Playnite on **private networks** when Windows asks. The PC's network must be set to *Private*.)

### 2. Add it on the remote's web page

*Devices › Direct devices › **Players** › **+ Add a PC (Playnite)***: the PC's IP address, the code, and a name. The PC becomes `media_player.playnite_<name>`.

## What you get

| | |
|---|---|
| **State** | `playing` (a game runs), `on` (Playnite answers), `off` (the PC is off, asleep, or Playnite isn't running) |
| **What plays** | The game's name and its cover, from Playnite's library |
| **Sources** | Your installed games (not hidden), most recently played first (100 at most). Picking one starts it. The **Sources** pop-up shows them **as covers**, sorted by most recent or A–Z |
| **Game sheet** | A tap on a cover opens the game's sheet: background, year, studio, genres, scores, play time, last session, description, and **Launch** (**Turn on and launch** while the PC is off). Needs the extension 0.1.2 |
| **Turn on** | Wake-on-LAN (see below) |
| **Turn off** | Shuts the PC down |

While the PC is off, the games last seen stay in the sources: **picking one wakes the PC**, waits for Playnite to answer (4 minutes at most: Windows, then Playnite), then starts the game.

The covers are copied to the remote, made small, a few at a time while the PC is on (about half a minute for 100 games): the cover view then shows at once, even while the PC is off. A game with no cover shows its name on a coloured tile.

Use it like any player: a [media player card](Card-MediaPlayer) for the cover, a [source select card](Card-SourceSelect) for the games, and an [Activity](Activities) "Play on PC" that turns on the PC, the TV and the receiver on the right inputs.

## Wake-on-LAN

The extension gives the MAC address of the PC's wired network card (0.1.1+), and the remote updates it each time the PC answers. It shows under the PC on the web page; **⏻** corrects it by hand (`ipconfig /all` on the PC: the *Physical Address* of the Ethernet card).

The PC itself must accept it: Wake-on-LAN on in the BIOS / UEFI, *Wake on Magic Packet* on in the network card's properties (*Device Manager › Network adapters › Power Management / Advanced*), and Windows' *Fast startup* off. Wi-Fi rarely wakes a PC: use a cable.

## Good to know

- **Windows sign-in**: Playnite starts after you sign in. If Windows asks for a PIN at start-up, the remote can wake the PC but the game only starts once you're signed in.
- **The code**: kept by the extension in its data folder (`code.txt`). Delete that file and restart Playnite for a new one, then add the PC again.
- **What it opens**: a small HTTP server on port 8095, for your local network. Everything but the PC's name and the covers needs the code.

## Troubleshooting

| What you see | What to do |
|---|---|
| *Playnite doesn't answer at …* when adding | Playnite open? Extension installed (Add-ons › Extensions)? Port 8095 allowed (the `netsh` command above)? Network set to *Private*? |
| *⚠ code refused* | The code changed: add the PC again with the code Playnite shows |
| The PC doesn't wake | Check the MAC address (⏻) and the PC's Wake-on-LAN settings above |
| A game doesn't start | Playnite must be running and signed in to Windows |

Logs: the remote's (*Settings › Save the log*, lines `Playnite`) and Playnite's `%AppData%\Playnite\extensions.log` (lines `Astrion Custom Dashboard:`).
