# DashPilot Energy Flow

Custom Energy Flow web dash for [DashPilot](https://github.com/softwiredtech/dashpilot) / [DashKit](https://cardashkit.com). Built for a 2020 Tesla Model Y on stock DashKit firmware.

This repository is only the dash itself: a static web app. It does not include APKs, signing keys, or vehicle data.

```
index.html      self-contained (inline CSS/JS, no CDNs)
manifest.json   id: "energy"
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

**Front motor, rear motor, seats, climate, battery heat, and other consumers** stay on **—** until DashPilot starts sending the fields below. Missing or null fields leave that card on **—** and do not break the rest. The look of an empty card is unchanged.

When those values arrive, the six cards fill on their own:

| Card | DashValues fields | How the number is made |
|---|---|---|
| Front motor | `frontMotorKw` (`frontMotorKwAvailable`) | kW as sent (DIS_elecPower) |
| Rear motor | `rearMotorKw` (`rearMotorKwAvailable`) | kW as sent (DI_elecPower) |
| Seat heating | `seatHeatLevelFL` / `FR` / `RL` / `RC` / `RR` (`seatHeatLevelAvailable`) | **Estimate** from the 0–3 heat levels. Assumed watts per level are placeholders to be calibrated; they are not a measurement. Or a ready-made `seatHeatKw` if no levels are sent. |
| Climate | `compressorKw`, `ptcHeaterKw` (or `ptcVoltageHV` × left/right current) | Compressor watts plus heater watts, in kW |
| Battery heating | `frontHeatPowerKw`, `rearHeatPowerKw`, plus `bmsKeepWarmRequest`, `bmsActiveHeatingWorthwhile`, `bmsHvacPowerRequest`, `bmsPowerDissipation`, `bmsInletActiveHeatTarget`, `coolantWasteHeatRequestType`, `coolantFlowBatActual` | DI + DIS `heatPowerActual`, shown only when the BMS/coolant state says battery heat is on. Otherwise 0. Without that state, the card stays on **—**. |
| Other consumers | derived, or `otherKw` | Pack kW minus the other five cards, never below 0. Only once pack power and those five cards are all known. |

`0` is a real value when the field (or its `*Available` flag) is present, for example a motor at rest. A missing getter, `null`, or `Available: false` keeps the card on **—**.

Stock DashPilot does not send these fields yet. This dash is ready for them ahead of the app and firmware updates.

To preview a filled dash in a browser, add `?mock=1` to the URL. That flag is only for checking the layout; it does not run in the car.

## Bridge contract

The page follows the stock web-dash contract:

- **Android:** `window.onCarStateUpdate()` plus `window.NativeCarState.getX()` / `isX()`.
- **iOS:** `window.receiveMessage(state)` with the flat CarState + DashState object.

`window.updateEnergyFlow(state)` remains as a direct API for tests and the standalone simulator.
