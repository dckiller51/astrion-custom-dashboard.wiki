Home Assistant is optional. Astrion can run on Harmony, IR or Apple TV alone. With it, the remote can show and control any entity, live.

The remote talks to Home Assistant **directly**, over its WebSocket API, with a long-lived token. Nothing goes through the cloud.

## 1. Create a token

In Home Assistant:

1. Click your **profile** (bottom left) › **Security** tab.
2. Under **Long-lived access tokens**, click **Create token**.
3. Name it after the remote, e.g. `Astrion living room`, and **copy it now**. It's only shown once.

> 🔒 The token works like a password: don't share it or paste it in `dashboard.json`. It stays on the remote and is **not** included in backups.

### Which user?

- A normal user is enough to show and control entities.
- To use **Home Assistant event** hotkeys (`astrion_button`, see [Hotkeys](Hotkeys)), the token must belong to an **administrator**. Home Assistant only lets administrators fire events. Without it, event hotkeys are refused (it's in the remote's logs) and everything else keeps working.

## 2. Connect the remote

On the remote's [web page](Web-Page) › **Home Assistant** › **Connection settings**:

| Field | Example |
| :--- | :--- |
| **URL** | `http://192.168.1.10:8123` or `https://ha.example.com` |
| **Long-lived access token** | the token from step 1 |
| **Webhook id** *(optional)* | given by the [Home Assistant integration](HA-Integration), see below |

Save. The remote reconnects in a few seconds. The bar at the top of the remote shows a banner while it isn't connected.

> 💡 For the first test, use Home Assistant's **local IP address** rather than a hostname. If the IP works and the name doesn't, it's a DNS issue on your network, not Astrion.

## 3. Add your devices

Still under **Home Assistant**, **+ Add device**: pick a type, the entity, and a name, e.g. *Living room TV*.

The [builder](Builder)'s card forms then offer these names instead of raw entity ids. Apple TVs paired [directly](Apple-TV) appear in this list automatically.

## The webhook (push)

By default, the [Home Assistant integration](HA-Integration) asks the remote for its state from time to time. With a **webhook id** set on the remote, the remote **tells** Home Assistant as things happen instead:

- the page shown and the Activities started or stopped;
- the battery level and charging state;
- button presses set to **Home Assistant event**.

It is faster, and it saves battery: each poll wakes the remote's Wi-Fi, so with the webhook the integration polls only every 5 minutes instead of every 10 seconds.

**Where to find the id**: Home Assistant › *Settings › Devices & services › Astrion Custom Dashboard* › **Configure**. Copy the **webhook id** shown there into the remote's **Webhook id** field. *(integration 2026.10.0+ for battery and button events.)*

## Battery: quiet mode while the screen is off

A busy Home Assistant sends hundreds of state changes per minute, and receiving them all night drains the remote. So, a little while after the screen goes off (30 s by default), the remote **stops listening** to state changes, and catches up instantly when the screen comes back on.

If something must keep reaching the remote with its screen off, list it in builder › **5. Standby & battery** › **Entities kept live while quiet**. "Find my remote" doesn't need it. See [Standby & battery](Standby-and-Battery).

## HTTPS with a self-signed certificate

Plain `http://` is fine on your home network, and a certificate from a real authority (Let's Encrypt, Nabu Casa) works with nothing to install. This section is for Home Assistant on **https with your own certificate** (mkcert, your own CA): the remote must trust that certificate's authority. Since 1.6.2, Astrion trusts the certificates you add to Android.

> 🙏 Steps worked out and tested by a member of the community. Your mileage may vary.

**Good to know first**

- Connect with the **IP address** (`https://192.168.1.15:8123`): the remote doesn't resolve `.local` names. So the certificate must include that IP.
- Copy only the authority's **certificate** (`rootCA.pem`) to the remote, **never its key** (`rootCA-key.pem`): with that key, anyone could make certificates your devices trust.

### 1. Make the certificate (on your computer, with [mkcert](https://github.com/FiloSottile/mkcert))

1. `mkcert homeassistant.local 192.168.1.15` (your Home Assistant's IP): makes `homeassistant.local+1.pem` and `homeassistant.local+1-key.pem`.
2. Put them in Home Assistant's `/ssl` folder and turn https on, then restart:
   - Home Assistant **2026.8 and later**: *Settings › System › Network › HTTP server*, the certificate and key files.
   - Before 2026.8, in `configuration.yaml`:
     ```yaml
     http:
       ssl_certificate: /ssl/homeassistant.local+1.pem
       ssl_key: /ssl/homeassistant.local+1-key.pem
     ```
   Once https is on, Home Assistant answers **only** on https: anything that needs plain http (some tools, scripts) stops working. To keep both, leave Home Assistant on http and put the certificate on a reverse proxy in front of it (e.g. the NGINX SSL proxy add-on), trusted in the same *HTTP server* settings.
3. `mkcert -CAROOT` shows the folder of mkcert's authority: take **`rootCA.pem`** from it.

### 2. Install the authority on the remote (Android asks for a PIN)

1. Copy `rootCA.pem` to the remote, e.g. `adb push rootCA.pem /sdcard/Download/rootCA.crt` (if the installer doesn't offer a `.pem`, name it `.crt`).
2. On the remote: Android **Settings › Security & location › Encryption & credentials › Install from SD card**, pick the file.
3. Android asks for a screen lock: set a PIN (e.g. `1234`).
4. In Astrion, set the URL to `https://<IP>:8123`: it connects.

That's enough, but the PIN stays. Android keeps the certificates you add only while a screen lock is set.

### 3. Optional: no PIN (moves the certificate into the system store, needs root)

Needs `adb root`. This changes the system partition: a firmware update can undo it (then do it again).

1. `adb shell ls -l /data/misc/user/0/cacerts-added`: one file, named like `12345678.0`. Note its name.
2. `adb root`, then `adb remount` (the system store is read-only).
3. Copy it to the system store (replace `12345678.0` with the real name):
   ```
   adb shell 'src=/data/misc/user/0/cacerts-added/12345678.0 dst=/system/etc/security/cacerts/12345678.0; test ! -e "$dst" && cp "$src" "$dst" && chown 0:0 "$dst" && chmod 0644 "$dst" && restorecon "$dst"'
   ```
4. On the remote: **Encryption & credentials › Trusted credentials › User** tab: delete the certificate. Then **User credentials**: delete it there too if it's listed.
5. `adb shell locksettings clear --old 1234` (your PIN), then `adb reboot`.

The certificate is now trusted by the system, with no screen lock.

## Troubleshooting

| Symptom | Check |
| :--- | :--- |
| "Auth failed — check token" banner | The token was revoked or mistyped: create a new one. |
| "Connecting…" or "Connection error — retrying" forever | The URL (http vs https, port 8123). Can the remote reach it? Try the IP. Is a reverse proxy blocking WebSockets? |
| Event hotkeys do nothing | The token's user must be an **administrator**. Check the logs at `http://<remote-ip>:8080/logs`. |
| Cards show stale values after waking | Normal for a second or two: the remote re-reads every state when the screen comes on. |

See also: [Home Assistant integration](HA-Integration) · [Several remotes](Multiple-Remotes)
