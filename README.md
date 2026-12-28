# EifelRP — Companion Mod for Assetto Corsa EVO

An external, strictly **read-only** smartphone overlay companion and career RP layer for **Assetto Corsa EVO (0.10+)** Eifel Free Roam.

> **100% Read-Only & Multiplayer-Safe:** Reads Assetto Corsa EVO's official Windows shared memory (`FILE_MAP_READ` on `Local\acevo_pmf_*`) only. Zero DLL injection, zero DX12 hooking, zero game memory writes, and zero modifications to game files.

---

## Features

### Pull-Up Smartphone Overlay (`EifelOS`)
- Frameless Windows Edge WebView2 smartphone overlay that slides up over **Fullscreen, Borderless, Windowed, and Triple-Screen** setups.
- Automatically activates only inside **Eifel Free Roam** and hides cleanly on Alt+Tab, main menus, replays, or other game modes.
- Opens ready for mouse clicks by default (**Auto-Mouse on Open**), anchored at **Bottom-Left** so it never covers ACE's default bottom-right gauges (`F10` to show/hide, `ALT+M` to toggle click-through Driving Mode) — plus smooth GPU-accelerated app transitions, real Back navigation history, frosted-glass Home quick-status chips, live **Phone Scale**, **Text Size**, & **Opacity** sliders, click-and-drag repositioning, customizable in-app keybinds, selectable **Speed-Trap Sound** (*Radar Detector*, *Police Siren*, or *Off*), **GPS Voice (beta)**, a first-launch **Quick-Start Checklist**, and a **Driver Profile & Career Rank** screen.
- Built-in **Real Phone / Tablet Wi-Fi QR Code** pairing in Settings lets you mount your iPhone or Android on your sim rig as a synced touchscreen companion & wireless FM Radio remote for your PC speakers/headset.

### Live GPS Maps & Turn-by-Turn Routing
- **World Map** (ACE-styled OpenFreeMap vector roads, forests, buildings, and villages) + **Satellite** imagery toggle in crisp top-down bird's-eye Sat-Nav mode.
- Smooth auto-follow GPS with Heading-Up / North-Up toggle, manual pan with auto re-center while driving, right-click (or touch press-and-hold) anywhere to set a navigation waypoint, and natural offline Female/Male **GPS Voice (beta)** with smooth FM Radio voice ducking.
- Live **German StVO Speed Limit Sign** with attached Speed Camera warning/braking countdown — automatically swapping to a **60 fps Motorsport G-Force Meter** on the Nordschleife (and clickable on public roads to toggle anytime).
- Grade-separated bridge/underpass & highway off-ramp road routing across the Eifel region + 27 pre-mapped POIs (gas stations, garages, restaurants, landmarks, and speed cameras).

### EifelBank Economy
- Persistent SQLite career starting at **€5,000**.
- **Speeding Tickets:** Progressive German-style speed-camera fines (capped at €750) and license points with a 4-second warning grace window (automatically disabled while driving on the Nordschleife).
- **Fuel & Repairs:** Automatic per-click pump billing when refueling at Eifel gas stations and capped repair billing on Garage repairs or `Esc → Car Reset`.
- Click any transaction to inspect full details, or open the **Summary** tab for net income/expense breakdowns.

### Zero-to-Hero Virtual Garage, Dealership & EifelRentals
- All **77 Assetto Corsa EVO 0.10 cars** across 28 manufacturers and 5 tiers (7 curated Tier-1 €0 starters, scaling payout multipliers up to `2.0×`).
- Tap any owned vehicle for its full **Driving History Logbook** (odometer, clean km %, top speed, tickets/fines, fuel/repair costs, career earnings, best BTG lap, and recent runs) alongside full vehicle specs and editable Performance Index.
- **EifelRentals (Touristenfahrten Track Rentals):** Rent any unowned Tier 2–5 car for **1 / 2 / 4 BTG lap packs** from the **Garage → Rentals** tab (book ahead or 1-tap quick-rent at Touristenfahrten Garage) — counts toward BTG Personal Bests & NurbTaxi Exam laps, with reset-proof proportional damage deductibles (`€0` clean return), `+1 Lap` add-ons, automatic car-swap returns, and a live Track-Only geofence.
- Buy, trade in (70% resale), or visit an in-game ACE garage to swap into your owned vehicles.

### Courier & Passenger Rides
- **Courier:** Short, Mid, Long, and Express deliveries across Eifel POIs with clean-delivery, time, and escalating **Clean-Driving Streak** bonuses (`+5%` per consecutive clean courier run/ride up to `+25%`).
- **Passenger Rides:** Chill Scenic, Business VIP, and Thrill Seeker passengers with live G-force / speed satisfaction meters, star ratings, off-road/wrong-way passenger reactions, and a 20-minute in-game refresh cooldown.

### Nordschleife BTG License & NurbTaxi
- Pull up to the **Touristenfahrten toll gates** to take the **€40/lap NurbTaxi Exam** — complete **3 clean Bridge-to-Gantry laps** (with calibrated real-time German corner callouts across all 39 Nordschleife sections and consecutive-lap auto-recharge) to earn your license.
- Unlocks high-payout **NurbTaxi** clients (**Tourist Co-Drive**, **Trackday Hotlap**, and strict **VIP Pro Lap** with a 40-damage cap and `<2` off-track fault limit) with a 20-minute in-game client refresh cooldown and full run briefings/receipts logged in **Messages → NurbTaxi Dispatch**.

### Messages & Special Quests
- Milestone-driven inbox messages from Eifel contacts unlocking **8 Special Quests** (multi-stop deliveries, scenic tours, timed sprints, and Nordschleife challenges), plus live SMS threads from **NurbTaxi Dispatch** and **EifelRentals**.

### EifelOS FM Radio
- **11 Local Eifel / Nürburgring FM Presets** (including **Radio Nürburgring @ RPR1. 87.7 FM**, SWR3, RPR1. Koblenz, SWR1 RP, bigFM, Rockland Radio, Radio Euskirchen, Antenne Koblenz, 1LIVE, WDR 2, and Deutschlandfunk) annotated with live GPS distance from your car.
- **GPS Local Station Discovery & Global Search:** Discover live stations around your car's GPS position, search any real-world city, ZIP code, station name, or genre, save favorites, or add custom `https://` stream URLs.
- Includes a **Home Screen mini-player & separate volume slider**, keeps streaming when the phone is pocketed (`F10`), and automatically pauses/resumes when Alt-Tabbing or leaving Free Roam (toggleable).

---

## Requirements

- **Windows 10 / 11** (Edge WebView2 Runtime is built into Windows 10/11)
- **Display:** Fullscreen, Borderless, Windowed, or Triple-Screen monitor *(native VR headset overlay is not yet supported; VR users can try pinning `start_browser_only.bat` via OpenKneeboard / OVR Toolkit — untested)*
- **Python 3.10 or newer** — download from [python.org](https://www.python.org/downloads/) and check **"Add python.exe to PATH"**
- **Assetto Corsa EVO (0.10+)**

---

## Quick Start

You can place the `EifelRP` folder **anywhere** on your PC (e.g. `C:\Games\EifelRP` or your Desktop) — it does not need to live inside your Assetto Corsa EVO install or Documents folder.

1. **Download or clone** this repository to any folder on your PC.
2. **Double-click `start_eifelrp.bat`**.
   - On the first run, it automatically installs `pywebview` (the only external dependency) and downloads the local Eifel vector road map (~2–3 seconds).
3. **Launch Assetto Corsa EVO** and enter **Eifel Free Roam**.
   - The phone overlay activates automatically once you're on the map.

### Alternative Launch Modes

| Mode | Command / Launcher | Notes |
| :--- | :--- | :--- |
| **Smartphone Overlay** (default) | Double-click `start_eifelrp.bat` | Native pull-up smartphone overlay over ACE |
| **Real Phone / Tablet on Wi-Fi** | **Phone → Settings → Real Phone (Wi-Fi QR)** *(or `start_eifelrp.bat --lan`)* | 1-tap enable + scan QR code with your iPhone/Android camera |
| **Browser-Only / 2nd Monitor** | Double-click `start_browser_only.bat` | Zero pip dependencies — open `http://127.0.0.1:8765/` |
| **Demo Mode (no game needed)** | `start_eifelrp.bat --demo` | Synthetic Eifel drive for testing UI & settings |

### Real Phone / Tablet Setup (Wi-Fi QR Code)
1. Launch EifelRP normally (`start_eifelrp.bat`) and open **Settings → Real Phone (Wi-Fi QR)** on the phone overlay.
2. Tap **Enable Wi-Fi Access & Unlock QR** *(applies live with no restart, and stays saved for future sessions — or start via `start_eifelrp.bat --lan`)*.
3. Make sure your PC and phone are on the **same home router** *(Ethernet PC + Wi-Fi phone works — just avoid Guest Wi-Fi / AP isolation)*.
4. Point your iPhone or Android camera at the **QR code** to open `http://<your-PC-IP>:<port>/phone.html` *(do not use `127.0.0.1`, which only points to the phone itself)*.
5. If Windows Defender Firewall asks for permission the first time, check **Private networks** and click **Allow**.

### Updating & Uninstalling

- **Updating (keep your save):** Extract the new release ZIP directly over your existing `EifelRP` folder and overwrite when prompted. Release archives never include `data/eifel_rpg.db`, so your balance, cars, rank, license, and FM Radio favorites stay intact.
- **Clean Uninstall:** EifelRP never modifies Assetto Corsa EVO or Windows Registry — just close the EifelRP window and delete your `EifelRP` folder. *(Optional: run `py -3 -m pip uninstall pywebview` in Command Prompt if you also want to remove the single Python package it installs.)*

---

## Controls & Hotkeys

| Input | Action |
| :--- | :--- |
| **`F10`** *(customizable in Settings)* | Show / **Hide** smartphone (opens clickable by default; FM Radio keeps playing while hidden) |
| **`ALT+M`** *(customizable in Settings)* | Toggle **Driving Mode** (click-through) ↔ **Mouse Mode** (click, drag map, type search) |
| **Settings → Auto-Mouse on Open** | Enabled by default for 1-key mouse use (`F10` opens clickable, `F10` again hides & restores ACE focus) |
| **`Drag` Phone Top Bar** | Click & drag the top status bar to move the phone anywhere on screen (saves automatically; reset anytime via Settings → Screen Anchor) |
| **`Ctrl` + `Drag`** | Move the phone by grabbing it anywhere, over buttons and the map alike; also works in Driving Mode |
| **`Right-Click` on Phone Map** | Set a turn-by-turn GPS waypoint anywhere on the Eifel map |
| **`--pin-key F8`** *(optional CLI flag)* | Enable global quick-pin hotkey to drop custom POIs at your car's exact coordinates |

Additional CLI flags for `backend/overlay.py`:
- `--phone-key F10` / `--mouse-key ALT+M` — Override saved keybinds (`F6`–`F12`, `INSERT`, `HOME`, `END`, `PGUP`, `PGDN`, `PAUSE`, `ALT+P`, `ALT+M`, `ALT+O`)
- `--port 8765` — Change local server port
- `--start-hidden` — Launch pocketed (press `F10` when ready)
- `--always-show` — Keep overlay visible even when ACE isn't focused

---

## Project Structure

```text
EifelRP/
├── start_eifelrp.bat           # One-click launcher (auto-installs pywebview if needed)
├── start_browser_only.bat      # Zero-dependency browser dashboard launcher
├── requirements.txt            # Only pywebview>=5.0 (backend is pure Python stdlib)
├── backend/
│   ├── overlay.py              # Native Windows Edge WebView2 pull-up smartphone host
│   ├── window_anchor.py        # Multi-monitor / triple-screen / Win32 window anchoring
│   ├── server.py               # Local HTTP + WebSocket companion server & telemetry loop
│   ├── telemetry.py            # Verified ACE 0.10 read-only shared-memory bridge
│   ├── database.py             # SQLite persistence (data/eifel_rpg.db)
│   ├── economy.py              # Speeding tickets, fuel pump billing & garage/reset repairs
│   ├── contracts.py            # Courier jobs, passenger rides & NurbTaxi contract engine
│   ├── nordschleife.py         # BTG lap tracker, €40 toll-gate exam & corner callouts
│   ├── garage.py               # Virtual dealership, ownership tracking, logbooks & car tiers
│   ├── rentals.py              # EifelRentals Touristenfahrten track rental engine & geofence
│   ├── car_catalog.py          # All 77 ACE 0.10 vehicle specs, tiers & payout multipliers
│   ├── messages.py             # NPC contacts, NurbTaxi/EifelRentals SMS & 8 special quests
│   ├── carplay.py              # Local Eifel FM presets & Radio Browser / Photon GPS sync
│   ├── eifel_vectors.py        # OpenFreeMap z=14 vector tile decoder & local cache
│   ├── router.py               # Layer-aware Eifel road router (bridges/underpasses/ramps)
│   ├── seed_pois.py            # 27 verified starter Eifel POIs
│   ├── hotkeys.py              # Win32 hotkey watcher & soft PCM notification chimes
│   ├── qr.py                   # Zero-dependency ISO/IEC 18004 QR code SVG generator
│   └── ws_server.py            # Pure-stdlib asyncio HTTP + RFC 6455 WebSocket server
├── frontend/
│   ├── phone.html / phone.css / js/phone.js   # EifelOS smartphone UI
│   ├── js/phone/               # Modular audio, GPS voice, FM radio, map artwork & transitions
│   ├── index.html / styles.css / js/app.js    # Full desktop second-monitor map dashboard
│   └── js/                     # Shared radar, vector map, tile layer & HUD modules
├── data/                       # Created at runtime: SQLite save DB & cached map vectors
└── tools/                      # Read-only shared-memory & directory inspection utilities
```

---

## Credits & Data Sources

- **Map Vectors & Geocoding:** [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors (`© OpenStreetMap`) via [OpenFreeMap](https://openfreemap.org/), [Photon](https://photon.komoot.io/), and Nominatim.
- **Aerial / Satellite Imagery:** 20 cm Digital Orthophotos (`rp_dop20`) © GeoBasis-DE / [LVermGeo Rheinland-Pfalz](https://www.lvermgeo.rlp.de/), licensed under [Data Licence Germany – Attribution 2.0 (`dl-de/by-2-0`)](https://www.govdata.de/dl-de/by-2-0).
- **Global Radio Directory:** [Radio Browser](https://www.radio-browser.info/) open community API, plus unmodified public streams from regional German broadcasters.
- **GPS Voice Packs:** Offline natural Female & Male turn-by-turn voice clips synthesized using [Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M) (Apache 2.0 License).

## Disclaimer

EifelRP is an unofficial, fan-made open-source companion tool and is not affiliated with, endorsed by, or connected to Kunos Simulazioni, 505 Games, or Nürburgring 1927 GmbH & Co. KG. EifelRP's source code is released under the [MIT License](LICENSE); third-party map data, imagery, and radio streams remain under their respective licenses and belong to their respective owners.

## License

Released free and open source under the [MIT License](LICENSE).
