# STORK° Watch

**A bird-watcher for satellites.** Radio amateurs call satellites *birds* – and STORK° Watch keeps an eye on yours.

STORK° Watch turns the [M5Stack StopWatch](https://docs.m5stack.com/en/core/StopWatch) (ESP32-S3, 1.75" round AMOLED touch screen) into a wrist remote and status display for the [STORK° satellite rotator](https://github.com/sq5wbw/STORK-rotor).

> 🚧 **Work in progress.** The first firmware is being tested on the watch. Expect changes.

## What it does

- **Azimuth and elevation** as two big numbers, with the target while the rotor moves, and what STORK° is doing: *Tracking, Waiting, Holding, Paused, Moving, Parking, Idle, Parked*.
- **One big button** that does what makes sense right now: **Stop**, **Pause** (emergency handbrake while Gpredict steers), **Resume**, **Park**.
- **Yellow key = Stop**, always – even with the screen off.
- **A ring on the edge** shows where the antenna points: tap *Azimuth* or *Elevation* to choose.
- **Vibration** when the handbrake goes on, when the link to STORK° is lost or back, and when a move ends.
- **Wi-Fi like STORK°:** home network, then the field hotspot, then STORK°'s own network. Set up from a phone or computer – no code to edit.

Nothing has to change in STORK°: the watch talks to it over Wi-Fi exactly like the dashboard does.

## Quick start (for testers)

1. Install the firmware from the [`firmware/`](firmware/) folder (see its README).
2. The watch shows the name of its own network, **WATCH-XXXX**. Join it with a phone or computer – the setup page opens by itself (or open `http://192.168.4.1`).
3. Add your home network and STORK°'s address, tap **Save**. Later the setup page is at `http://watch.local`.

## Buttons

| | |
|---|---|
| **Yellow** (KEY A) | Stop / handbrake |
| **Blue** (KEY B) | wakes the screen · hold 5 s: the watch's own network opens for setup (10 min) |
| **Red** (power) | click: screen off / on · hold 1 s: power off |

## License

- **Firmware:** free to use with STORK° rotors and to share unmodified. The source code is not published. See [LICENSE](LICENSE).
- **Open-source components** inside the firmware and their licenses: [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

---

*Built by SQ5WBW. 73!*
