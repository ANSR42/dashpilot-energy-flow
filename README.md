# DashPilot Energy Flow

Custom Energy Flow web dash for [DashPilot](https://github.com/softwiredtech/dashpilot) / [DashKit](https://cardashkit.com). Built for a 2020 Tesla Model Y on stock DashKit firmware.

This repository is only the dash itself: a static web app. It does not include APKs, signing keys, or vehicle data.

```
index.html      self-contained (inline CSS/JS, no CDNs)
manifest.json   id: "energy"
preview.jpg     catalog thumbnail
```

## Load it in DashPilot by URL

DashPilot's developer settings can only load a **published web app**. Enter an `http://` or `https://` URL. A zip file or a file from Google Drive will not work (you may see "press Drive", then a black screen).

Enter the HTTPS production URL of this dash (index.html is at the site root). A Vercel production URL will be added here once the project is deployed with deployment protection off.

1. Open **DashPilot → Settings → Developer**.
2. Under **Load dash app from URL**, enter the production URL, for example:

   `https://dashpilot-energy-flow.vercel.app/`

   (or the same URL with `/index.html`).
3. Tap **Load**, then **Drive**.
4. On the home screen, select your **DashKit** data source for live car data. If you are not in the car, pick **Demo** — that still uses the real DashPilot bridge.

The in-page simulator (presets / Auto Drive) only runs when this page is opened in a standalone browser with no DashPilot bridge. Add `?demo=1` if you need the simulator on top of a bridge (debug only).

## What is live on stock DashKit firmware

When the dash is open inside DashPilot and a real data source is connected (`dashkit`, `comma`, or DashPilot's Demo source), numbers come from the WebView bridge. **No values are invented.**

| On screen | Source | Notes |
|---|---|---|
| Speed | `egoSpeed` | Shown in the user's unit (MPH / KM/H from `isImperial`) |
| Theme | `darkMode` | |
| Units / battery temp | `isImperial`, `packTMin` / `packTMax` | Average of min/max. `0` is treated as unknown |
| State of charge + fill | pack energy fields | `0` means unknown — shown as — |
| Pack kW + regen/power bar | `packVoltage * packCurrent / 1000` (preferred), else `powerLevel` | This is **total pack power**, which is all stock firmware provides |
| Autopilot badge | `adasOn` (and `selfdriveActive` on iOS) | Engaged → active; otherwise off |
| Blind-spot glows | `leftBlindSpot` / `rightBlindSpot` | Honors `alwaysOnBlindSpotMonitor` |
| Session kWh | Integrated from known pack discharge | Reset with the refresh button |

**Front motor, rear motor, seats, climate, battery heat, and other consumers are not in stock CarState.** On a live connection those six cards show **—**, stay visually idle, and their energy lines stay disconnected. Pack kW is not split across them.

## Bridge contract

The page follows the stock web-dash contract:

- **Android:** `window.onCarStateUpdate()` plus `window.NativeCarState.getX()` / `isX()`.
- **iOS:** `window.receiveMessage(state)` with the flat CarState + DashState object.

`window.updateEnergyFlow(state)` remains as a direct API for tests and the standalone simulator.
