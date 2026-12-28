# Status bar in apps — Patchmanager patch for Sailfish OS (notch phones)

Keeps the Sailfish OS status bar visible **inside applications**, in the notch band that apps already leave empty in portrait. The bar is hidden for full-screen photos and videos.

Tested only on the **Jolla Phone (2026)** with **Sailfish OS 5.2.0.22**. It applies unchanged to **5.2.0.23**, which my phone runs now.

Discussion and feedback: https://forum.sailfishos.org/t/37249

![Status bar inside the Clock app](screenshots/1-app-statusbar.png)

## Behaviour

| Where | What happens |
|---|---|
| Any app, portrait | the status bar stays visible in the notch band: battery, profile, time **with seconds** on the left; VPN, Bluetooth, Wi-Fi, mobile data, SIMs on the right |
| Full-screen photo or video (Gallery, Nextcloud…) | the bar fades out, so nothing covers the picture |
| Apps that disable system gestures (games) | the bar is hidden too |
| Home screen, lock screen, apps | same layout everywhere: icons slightly smaller (the size of the clock), each block vertically centred on the notch and horizontally centred in its own zone (edge → notch, notch → edge); the blocks re-centre themselves when an icon appears or disappears |
| Landscape | unchanged (the notch moves to the side and the bar would cover the content) |
| Tapping the top of an app | unchanged: the bar does not catch touches |

![Before and after](screenshots/2-before-after.png)

Full-screen video in portrait, no status bar (film: *Elephants Dream*, © 2006 Blender Foundation / Netherlands Media Art Institute, CC-BY 2.5, www.elephantsdream.org):

<img src="screenshots/3-fullscreen-video.png" width="300" alt="Full-screen video, no status bar">

## How it works

The patch touches four QML files:

- `/usr/share/lipstick-jolla-home-qt5/compositor.qml`: an extra `StatusBar` drawn above the application layer.
- `/usr/share/lipstick-jolla-home-qt5/statusarea/StatusArea.qml` and `StatusBar.qml`: the inline clock with seconds, the common scale and the centring.
- `/usr/lib64/qt5/qml/Sailfish/Silica/ApplicationWindow.qml`: when the current page is full screen (`CutoutMode.FullScreen`, which is what `FullscreenContentPage` uses), the window sets `Qt.WindowStaysOnTopHint`. The compositor reads this window flag to hide the bar. As far as I can see, lipstick does not use that flag for anything else.

## Install

1. Install [Patchmanager](https://openrepos.net/content/patchmanager/patchmanager) 3.x.
2. As root, copy the `patch` folder to `/usr/share/patchmanager/patches/bigbob.fun-statusbar-apps/` (it must contain `patch.json` and `unified_diff.patch`).

   In a terminal on the phone, open a root shell with `devel-su`, then:

   ```
   mkdir -p /usr/share/patchmanager/patches/bigbob.fun-statusbar-apps && cd /usr/share/patchmanager/patches/bigbob.fun-statusbar-apps
   curl -fLO https://raw.githubusercontent.com/bigbob-fun/sailfishos-patch-statusbar-apps/HEAD/patch/patch.json
   curl -fLO https://raw.githubusercontent.com/bigbob-fun/sailfishos-patch-statusbar-apps/HEAD/patch/unified_diff.patch
   ```
3. In Settings → Patchmanager, apply **Status bar in apps (bigbob.fun)**.
4. Restart the home screen (Patchmanager offers it). This closes the running apps.

To remove it, unapply the patch in Patchmanager and restart the home screen.

## Limits

- Only tested on the Jolla Phone (2026), Sailfish OS 5.2.0.22; applies unchanged to 5.2.0.23. The patch declares only these versions as compatible.
- On a phone without a notch, apps do not leave that band free, so the bar would cover the top of the pages.
- Browser full-screen video was not tested.

## Licence

My changes are released under the BSD 3-Clause licence. The context lines inside `unified_diff.patch` come from Jolla's files and remain under their original licences (Silica: BSD; lipstick-jolla-home: proprietary, © Jolla Ltd.).

---

*AI disclosure: prepared interactively with Claude Code (Anthropic's AI coding assistant). Every action was requested, reviewed and approved by me; nothing was decided or published autonomously.*
