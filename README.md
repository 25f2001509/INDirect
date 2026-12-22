<p align="center"><img src="images/icon.png" width="128" alt="INDirect icon"></p>

<h1 align="center">INDirect</h1>

An IPTV player for Mac, Windows and Android (TVs, phones and tablets) [vibecoded] in the style of TiviMate: a TV guide
with a live preview, full-screen zapping, catch-up, movies and series, recording, multi-view, and playback of
DRM-protected channels (ClearKey and Widevine) from your own playlists.

INDirect doesn't come with any channels. Add the playlist your provider gave you: an M3U link or file, an Xtream Codes
login, or a Stalker portal.

## Download

**[Get the newest version](https://github.com/25f2001509/INDirect/releases/latest)** and pick the file for your device:

| Device | File |
| --- | --- |
| Mac with Apple silicon (M1 or newer), macOS 13 or later | the one ending in `arm64.dmg` |
| Windows 10 or 11, 64-bit and 32-bit | the one ending in `windows.exe` |
| Android TV, Fire TV, TV boxes, phones and tablets, Android 7.1 or later | the one ending in `android.apk` |

GitHub adds "Source code" files to every release by itself. They only contain this page and the playlist guide, not the
app.

## Install

### Mac

1. Open the `.dmg` and drag **INDirect** to Applications.
2. Open INDirect. It isn't notarised by Apple, so macOS may say it can't verify the app. Then go to **System Settings →
   Privacy & Security**, click **Open Anyway** next to the INDirect message, and confirm. On macOS 14 or earlier you can
   also right-click the app and choose **Open**.

The first start takes a few seconds longer, because INDirect downloads Google's Widevine module (about 10 MB) for
protected channels.

### Windows

1. Open the `.exe`. It installs INDirect just for you, needs no administrator rights, and starts the app when it's done.
2. The installer has no paid certificate, so Windows may say **Windows protected your PC**. Click **More info**, then
   **Run anyway**.

### Android TV, Fire TV, phones and tablets

One APK works on all of them. It isn't in the Play Store, so Android asks once whether the app you open it with may
install apps.

- **Phone or tablet:** open the APK you downloaded.
- **TV:** open the link of the APK with the free app **Downloader**, or put the APK on a USB stick and open it with a file
  manager.

Some TV boxes don't say that they are a TV and get the phone's screens. Press **On a TV? Turn on TV mode** on the login
screen.

## First start

INDirect asks you to log in with Telegram: scan the code with your phone, or open Telegram on the same device. Then go to
**Settings** and choose **Add playlist**.

## Your own playlists

[PLAYLISTS.md](PLAYLISTS.md) explains how to write an M3U playlist for INDirect: movies and series, protected channels,
headers, backup links, YouTube channels and a provider logo. The folder [examples](examples) has two playlists to start
from.

## Licence

INDirect is under the MIT licence: see [LICENSE](LICENSE). The apps also contain FFmpeg, which is under the GNU LGPL 2.1
or later. Its unchanged source code and the scripts that build it are in the `ffmpeg-source.zip` of each release.
