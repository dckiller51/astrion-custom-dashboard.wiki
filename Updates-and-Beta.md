After the first install, **no cable is needed any more**: the remote updates itself from [GitHub Releases](https://github.com/dckiller51/astrion-custom-dashboard/releases).

## Updating

The remote checks for new versions by itself. When one is out:

- **On the remote**: a line at the top of **Settings** says *Update available: v1.x.y*. Tap it.
- **On the web page** (`http://<remote-ip>:8080/`) › **Updates** *(1.5.5; before, in the builder's header)*: your version and an **Install this official update** button. A newer version is pointed out under the home page's title and in the builder's header.

The remote downloads the new version and opens Android's installer: confirm with **Install**.

> **First time only**: Android asks to allow **"Install unknown apps"** for Astrion Custom. Allow it, go back, and start the update again. After that, it's two taps.

Your dashboard, devices and settings are kept: an update replaces only the app.

## The beta

The beta gets fixes and new features **before** they reach an official release. It's updated often, sometimes several times a day while something is being tested.

- Every change on the `dev` branch is published as the pre-release **`dev-latest`**, replaced at each new push.
- The beta is a **separate app** (`com.custom.astrion.debug`) installed **next to** the official one. No need to uninstall either to switch.
- It has **its own settings**: the first time, set up Home Assistant and your devices again. Restore a [backup](Web-Page#backup-and-restore) to get your dashboard.
- The official updater **never** installs a beta by itself.

### Installing the beta

- **From the web page**: **Updates**, tick **Also the beta (dev)**, then **Install this beta update**.
- **Or manually**: download the APK from the [`dev-latest`](https://github.com/dckiller51/astrion-custom-dashboard/releases/tag/dev-latest) release and install it (adb, or open it on the remote).

Then pick **which app is the launcher**: on the next press of Home, Android asks. Pick the beta to test it, or the official app to go back.

### Updating the beta

Keep **Also the beta** ticked in the beta's own web page (Updates). It offers each new beta build, by comparing the build's date with the installed one. On the remote, **Settings** shows *Beta available*.

**Reinstall** *(1.5.5)*: next to the version installed, the Updates view offers to install it again — e.g. a new beta build with the same version number.

## Test builds

*(1.5.5)* To try one precise fix before it goes into a beta, a **test build** is published for a few testers only: a pre-release tagged `test-latest` (or `test-samsung`, `test-denon`… when several run at once). Neither the official nor the beta updates ever offer it.

- **Installing it**: on the remote's web page, **Updates › 🔬 Test build…**, type the tag you were given (`test-latest` by default, remembered), confirm. It installs whatever the version, as often as needed.
- It replaces the **beta** app (same app, settings kept). The **next beta** is offered as usual and replaces it: nothing to undo.

### Going back to the official version

Choose the official app as the launcher again (Android *Settings › Apps › Default apps › Home*). You can uninstall the beta: `adb uninstall com.custom.astrion.debug`, or from Android's app list.

## What changed?

Every version is described in the **[CHANGELOG](https://github.com/dckiller51/astrion-custom-dashboard/blob/main/CHANGELOG.md)**, and announced on [Discord](https://discord.gg/jqsSAAXSxB).

Found a bug in the beta? Please [open an issue](https://github.com/dckiller51/astrion-custom-dashboard/issues) with the version (Settings › About) and the logs (`http://<remote-ip>:8080/logs`). That's what the beta is for 🙏
