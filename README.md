# Cralert

A macOS menu bar app for Grafana alerts and Uptime Kuma monitors. It shows what is firing and what fired in the last 48 hours. When a critical alert fires or resolves, it shows a popup and plays a sound.

![Firing](docs/firing.png)

<p>
  <img src="docs/menu-bar.png" width="49%" alt="Menu bar">
  <img src="docs/popups.png" width="49%" alt="Popups">
</p>

![History](docs/history.png)
![Settings](docs/settings.png)

## Install

Requires macOS 26 on Apple silicon. Download `Cralert.zip` from [Releases](../../releases), unzip it, move `Cralert.app` to Applications, then run this once, because the app is not notarized:

```sh
xattr -dr com.apple.quarantine /Applications/Cralert.app
```

To build it yourself (needs Xcode 26):

```sh
./build.sh install   # dev build with developer mode, copied to /Applications and opened
./build.sh release   # production build, zipped to build/Cralert.zip
```

In Settings, set your Grafana URL and a service account token with read access to alerting and annotations. The token is kept in Keychain. Dev builds add a developer mode with mock alerts, so you can work on the UI without Grafana.

## Uptime Kuma

Cralert can also watch Uptime Kuma (tested with 2.x). It reads the `/metrics` endpoint, and shows each monitor that is down as a critical alert, with the same popup and sound as a critical Grafana alert. It shows a "resolved" popup when the monitor is up again. Pending and paused monitors do not show.

In Settings, under Uptime Kuma, set:

- **URL**: the Uptime Kuma address, for example `https://uptime.example.com`.
- **API key**: make one in Uptime Kuma under Settings, API Keys. It is kept in Keychain.

If Cralert cannot get an answer from one source, it keeps the last alerts from that source and shows an error line. It does not show false "resolved" popups. The History tab shows only Grafana alerts. Uptime Kuma 1.x does not send monitor IDs, so on 1.x a click does not open the monitor.

`CrAlert --selftest` runs the built-in checks. `CrAlert --screenshots docs` renders these images from mock data.
