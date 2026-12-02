# SmartSocks — real-time foot-pressure monitoring

[![CI](https://github.com/4oy3eh/smart-socks-pressure-monitor/actions/workflows/ci.yml/badge.svg)](https://github.com/4oy3eh/smart-socks-pressure-monitor/actions/workflows/ci.yml)
![Kotlin](https://img.shields.io/badge/Kotlin-2.4-7F52FF?logo=kotlin&logoColor=white)
![Compose Multiplatform](https://img.shields.io/badge/Compose_Multiplatform-1.12-4285F4?logo=jetpackcompose&logoColor=white)
![Platforms](https://img.shields.io/badge/platforms-Android_%7C_Windows-3DDC84)
![Tests](https://img.shields.io/badge/tests-555-success)

A cross-platform app for smart textile socks with pressure sensors knitted into the sole. It streams 12 sensors
(six per foot) over Bluetooth at up to 200 Hz and shows plantar pressure, center of pressure (COP) and left/right
balance live. It can record a session and replay it frame by frame.

I built it alone in Kotlin Multiplatform: one codebase for Android and Windows. The first version was my bachelor's
thesis, and that app was used in a peer-reviewed study published in *Sensors* (2022), which I co-authored.

![Live COP view: both insoles coloured by load, COP trails and left/right balance](docs/images/live-cop.png)

## At a glance

|  |  |
|---|---|
| **Role** | Sole developer: requirements, architecture, UI, signal processing, tests and CI |
| **Stack** | Kotlin 2.4 · Kotlin Multiplatform · Compose Multiplatform · Coroutines and Flow · Bluetooth Classic (Android RFCOMM, jSerialComm on Windows) · Gradle · GitHub Actions |
| **Size** | ~19k lines of Kotlin plus ~12k lines of tests (555 tests) across 6 Gradle modules |
| **Research** | The original app was used in [a usability study with athletes](https://doi.org/10.3390/s22134779) (*Sensors*, 2022) |

## Engineering highlights

- **One codebase, two platforms.** The protocol, signal processing, recording and playback live in a pure-Kotlin
  `core` module with no platform dependencies. Android and Windows only add a Bluetooth transport and a launcher.
- **Real-time pipeline that never blocks the UI.** The sensor stream (up to 200 Hz per channel) runs independently
  of rendering. The UI takes the latest state once per display frame, so a slow frame never drops or delays data.
- **Allocation-free hot path.** Packet decoding reuses one buffer, and the per-sample analytics (baseline tracking,
  calibration accumulators, the gait simulator) allocate nothing per sample.
- **Developed and tested without the hardware.** Every device sits behind one transport interface. A gait simulator
  and a replay of recorded raw data plug in like a real sock, so the whole app runs and is tested without socks.
- **Resilient connections.** Each foot is an independent session that reconnects automatically after a dropout.
  Recording survives reconnects and keeps running in the background on Android (foreground service).
- **Signal processing.** FSR conductance as the load signal, automatic zeroing during walking, contact detection
  with hysteresis, a 1€ filter on the COP and left/right sensitivity calibration from a 10-second weight shift.
- **Quality gates.** 555 unit and integration tests, including coroutine tests on virtual time. ktlint formatting
  through Spotless, and CI runs the full check on every push and pull request.

## Features

- **Live views.** *COP*: both insoles with each sensor coloured by load, a fading COP trail per foot, the combined
  COP and the left/right balance. *Chart*: scrolling 5/10/30 s plots per foot or per sensor, plus the heel-to-toe
  COP path. *Numbers*: each sensor's load, resistance and share, with totals and stream health.
- **Calibration.** Zero point (lift the foot for 2 s), automatic zeroing while walking, and left/right balance
  calibration that keeps the user's real asymmetry visible.
- **Recording.** Processed data to CSV and raw packets alongside it, with markers. A foot that connects late joins
  the running recording.
- **Player.** Opens a recording like a video: time slider, 0.1×–4× speed, frame stepping, jump to the next heel
  strike or marker, A–B loop and an overview strip of the whole session.
- **No hardware needed.** Pick the simulator (walking, standing, lifted, weight shifting) or replay a recorded raw
  dump as if it were a live sock.

| Chart | Numbers | Player |
|---|---|---|
| ![Chart](docs/images/live-chart.png) | ![Numbers](docs/images/live-numbers.png) | ![Player](docs/images/player.png) |

## Architecture

```mermaid
flowchart LR
    subgraph Platform
        AD[app-desktop<br/>Windows launcher]
        AA[app-android<br/>Activity, foreground service]
        TD[transport-desktop<br/>COM port via jSerialComm]
        TA[transport-android<br/>RFCOMM socket]
    end
    APP[app<br/>shared Compose UI and controllers]
    CORE[core<br/>protocol · analytics · simulator<br/>session · recording · playback]

    AD --> APP
    AA --> APP
    AA --> TA
    APP --> TD
    APP --> TA
    APP --> CORE
    TD --> CORE
    TA --> CORE
```

| Module | Contents |
|---|---|
| `core/` | Platform-independent and fully unit-tested: packet protocol and decoder, calibration, load, COP, filters, balance, simulator and raw-dump replay, sessions, recording format and the playback engine. |
| `app/` | The shared Compose Multiplatform UI and the controllers for live mode, recording and playback. |
| `transport-desktop/`, `transport-android/` | The Bluetooth sock as a serial COM port (Windows) and as an RFCOMM socket (Android). |
| `app-desktop/`, `app-android/` | Thin platform entry points. |

## Run it

You need **JDK 21**, plus the **Android SDK** for the Android build. Gradle comes with the wrapper.

```bash
./gradlew :app-desktop:run            # desktop app; both feet start on the simulator
./gradlew :app-android:installDebug   # install on a connected device or emulator (Android 8.0+)
./gradlew check                       # formatting (ktlint) and all tests
```

To use real socks, pair them in the system Bluetooth settings first, then pick them under the gear icon. On Windows a
paired sock appears as a COM port.

## How it works

**Hardware.** Each sock has six force-sensitive resistors (FSR): medial and lateral under the forefoot, midfoot and
heel. A clip-on unit samples up to 8 channels at up to 200 Hz and streams them over Bluetooth Serial Port Profile.

**From raw counts to COP:**

1. Each packet carries a 16-bit count per channel, which is converted to resistance using the sock's measurement range.
2. FSR conductance (1/R) grows roughly linearly with force, so the load is the conductance in µS minus the unloaded
   baseline.
3. A foot is on the ground when its total load crosses an upper threshold and lifted when it falls below a lower one.
4. The COP is the load-weighted mean of the sensor positions, smoothed with a 1€ filter.
5. Each foot's share of the combined load gives the left/right balance.

Loads are relative units (µS), not newtons. The app is a measurement and feedback tool, not a medical device. Protocol
and formula notes (in Russian): [docs/legacy-analysis.md](docs/legacy-analysis.md).

## Background

This repository is a from-scratch rewrite of my bachelor's thesis app, which was single-foot and Android-only
(archived as [SensorApplication](https://github.com/4oy3eh/SensorApplication)). The rewrite connects both feet at
once, runs on Android and Windows, and is covered by automated tests.

The original app was used in this study, where athletes did single-leg squats and corrected their foot position from
the app's COP feedback:

> G. Semjonova, A. Davidovica, N. Kozlovskis, A. Okss, A. Katashevs.
> **Smart Textile Sock System for Athletes' Self-Correction during Functional Tasks: Formative Usability Evaluation.**
> *Sensors* 2022, 22(13), 4779. [doi:10.3390/s22134779](https://doi.org/10.3390/s22134779) ·
> [PMC9268753](https://pmc.ncbi.nlm.nih.gov/articles/PMC9268753/)

<details>
<summary>BibTeX</summary>

```bibtex
@article{semjonova2022smartsocks,
  title   = {Smart Textile Sock System for Athletes' Self-Correction during Functional Tasks: Formative Usability Evaluation},
  author  = {Semjonova, Guna and Davidovica, Anna and Kozlovskis, Nikita and Okss, Aleksandrs and Katashevs, Aleksejs},
  journal = {Sensors},
  volume  = {22},
  number  = {13},
  pages   = {4779},
  year    = {2022},
  doi     = {10.3390/s22134779}
}
```

</details>

## Status

The app is feature-complete and tested on the simulator and on replayed recordings. It has not yet been run end to
end with real socks, so a few protocol details still need confirming on the hardware: the start command order, some
unknown packet bytes and which Bluetooth connection method works best.
