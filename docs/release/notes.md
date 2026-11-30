A phone-first control app for the Elegoo Centauri Carbon. It talks to the printer directly on your
local network: no cloud account, no relay server, no telemetry.

## New in v0.2.6

Includes v0.2.4 and v0.2.5, which were not released separately.

- **Re-level from the bed report** (Care tab): runs the printer's normal auto-levelling without
  printing (it heats the bed to 60 °C and the nozzle, purges, wipes, probes), then lifts and parks
  the head. Or warm the bed for longer first, then re-level, and compare the two runs.
- **Retake a point**: re-probe a tapped point, or the worst flagged ones, 5 times each. The app reads
  the new readings back and says whether the first reading was dirt, the bed really is shaped like
  that, or the point is still noisy. Clean the nozzle tip by hand first: the printer cannot wipe it
  from a job file.
- **Probe false triggers named**: touches that stop in mid-air, well above the bed, are counted and
  blamed on loose bed screws (the probe is four load cells under the bed), not dirt. Both jobs and
  this check were tested on a real Centauri Carbon.
- **Sliders need a confirm tap** on the Control tab (speed, flow, fans): nothing is sent until you tap
  "Set ... to N%", and a swipe that starts on a slider scrolls the page.
- **Version and build shown in Settings**, so it is clear which copy is installed.
- Bed map labelled BACK / FRONT / LEFT / RIGHT; maintenance counters start from the printer's
  existing hours on first sync instead of showing everything overdue.

## New in v0.2.3

- **Bed levelling report in the app** (Care tab, Android app, OpenCentauri-patched firmware): each
  recent levelling run as a heat map, with the problem areas named ("Low: all edges", "Probe
  retried: front-left"), squares more than 0.1 mm off outlined, and points where the probe had to
  retry marked. Tap a square for its readings and what they suggest. Compares the last two runs and
  shows the saved mesh. Read-only: the app can only run a fixed set of read commands on the printer,
  and not during a print.
- Runs logged before the printer last restarted are kept apart instead of being merged (also fixed
  in `tools/bedmesh.py`).

## New in v0.2.2

- **Warm up, then level and print** (Print dialog): heats only the bed, waits until it is at
  temperature, soaks for the minutes you choose, then starts the print with auto-levelling. The
  nozzle stays cold, so no PETG oozes onto it before probing. Countdown, Cancel and Start now on Status.
- **Pause after layer N**, in the Print dialog or on Status during a print, to check the first layers.
- **Bed mesh report** (`tools/bedmesh.py`, in the printer package as well): a read-only script for
  OpenCentauri-patched printers that draws every levelling run from the printer's log as a heatmap,
  marks points where the probe had to retry, and compares the last two runs.

## New in v0.2.1

- **Camera right under the status** on the Status tab.
- **Full-screen zoom**: pinch, double-tap or + lifts the picture out and zooms it over the whole
  screen, Instagram-style. It stays zoomed so you can drag around; pinch back, double-tap or ✕ to return.
- **Floating player goes where you put it**: drag it from anywhere on the picture and it stays
  exactly there. Fling it and it glides, stopping at the screen edge.
- **Pinned camera gets its own space**: pinned to the top or bottom, the page scrolls in the space
  left over instead of underneath it.
- **Reconnect button** at the top right whenever the app is not connected; tap it to try again now.

## New in v0.2.0

- **Camera zoom**: pinch, double-tap or + / −, up to 12x. Drag to look around while zoomed.
- **Camera anywhere**: on the Status tab, in a floating mini player on every tab, or pinned to the
  top or bottom of the screen.
- **Filament colour tuning**: tap the colour dot on the picture, pick your filament colour, and
  optionally highlight it so stray strands stand out.
- **Are you sure?** before Pause and Stop.
- **Filament runout alert**: a pause the app did not ask for is reported as a possible runout.
- **Much better reconnecting**: a dead connection is noticed within about 14 s and replaced, the app
  reconnects as soon as you come back to it, there is a Reconnect button at the top right while
  offline, and you can pull down from the top of a page to reconnect.
- **Notifications on Android**: if Android has blocked them, Settings now says so and opens the
  right system page to turn them on.

## Which download do I want?

| File | For |
|---|---|
| `CentauriControl-<version>.apk` | **Android phones and tablets.** Download it on the phone, open it, and allow installing from that source when asked. Then Settings > enter the printer's IP > Save and connect. |
| `CentauriControl-<version>-printer.zip` | **Put the app on the printer itself** (OpenCentauri Patched firmware only). Then any device on your network opens it at `http://<printer-ip>/cc/`. Needs Python on a computer once; see `README.txt` inside. |
| `CentauriControl-<version>-web.zip` | **Run it from your own computer** with any static web server, e.g. `python -m http.server 4173` inside the unzipped folder, then open `http://<computer-ip>:4173`. Open it over `http://`, not `https://`. |

## Before you rely on it

- Tested against one real printer (OpenCentauri-patched firmware 1.4.49). Other versions may differ.
- The COSMOS / Klipper path has not been tested on real hardware.
- Z offset uses an undocumented command. The first time you use it during a print, try one small step and check the value changes.
- The APK is a debug build. If an older version is installed and the new one will not install over it, uninstall the old one first (its settings are lost).
- The printer has no password. Never port-forward it; use a VPN to reach it from outside.

Unofficial hobby project, not affiliated with Elegoo or OpenCentauri. Use at your own risk. See the
[README](https://github.com/mrmarks1-blip/CarbonCents-3DPrint#readme) for the full list of features and limits.
