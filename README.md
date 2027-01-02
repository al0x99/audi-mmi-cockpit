<h1 align="center">Audi MMI and virtual cockpit</h1>

<p align="center">Sourced Audi MMI software index, binary comparison of MIB3 CarPlay settings (P3853 vs P4398), and an original Audi A3 8Y J285 virtual cockpit running in QEMU on Linux.</p>

<p align="center"><img src="docs/media/hero.webp" width="960" alt="The emulated cluster goes from the music page to navigation, pulls away to 48 km/h and shows an incoming call"></p>

<p align="center">
<a href="https://al0x99.github.io/audi-mmi-cockpit/"><b>Find your Audi</b></a> | <a href="https://al0x99.github.io/audi-mmi-cockpit/models/"><b>306 model records</b></a> | <a href="https://al0x99.github.io/audi-mmi-cockpit/navigation/"><b>Navigation reports</b></a> | <a href="https://al0x99.github.io/audi-mmi-cockpit/drive/"><b>Driving demo</b></a><br>
<a href="docs/firmware.md">MMI versions</a> | <a href="docs/how-it-works.md">How it works</a> | <a href="docs/results.md">Results</a> | <a href="docs/dead-ends.md">Dead ends</a> | <a href="#try-a-pixel-check">Run a pixel check</a>
</p>

- **Sourced version index:** [306 records across 47 Audi models](https://al0x99.github.io/audi-mmi-cockpit/models/) covering MIB2, MH2p, MIB3 (MHI3/MPR3) and PPC/PPE software trains, MU numbers, J285 cluster versions and NHTSA bulletins, downloadable as [JSON](docs/models/records.json).
- **P3853 vs P4398 binary comparison:** side-by-side settings and binary analysis of `dio_manager`, `libairplay.so`, `tbt_renderer`, `gal` and `mcp_displaymanager`, plus a local [config reader](tools/mmi_config.py) (`Python 3.8+`).
- **Emulated J285 cluster on Linux:** the clip above shows original Audi A3 8Y cluster firmware (`SW0088`) drawing dials, needles and menus in QEMU at 1920 × 720, fed by a simulated phone and vehicle model.
- **Browser driving demo:** try the Python vehicle model directly in the [browser demo](https://al0x99.github.io/audi-mmi-cockpit/drive/) with a separately drawn Canvas dashboard and no Audi firmware.

## Find a version or a display result

The [model index](https://al0x99.github.io/audi-mmi-cockpit/models/) contains **306 records across 47 model names**. Each row links to its source. The index draws on driver reports, Audi publications, two package inspections and my bench. Bench results come from one cluster, [an A3 8Y unit](docs/how-it-works.md). They may not apply to other models.

| What do you have? | Where to start |
|---|---|
| A model and year | [Choose your car](https://al0x99.github.io/audi-mmi-cockpit/). Keep the year on **All years** to include undated reports. It reads **Unknown** when no report gives a year, as with the [three Q3 FJ readings in myAudi](docs/firmware.md#why-do-q3-drivers-see-0203-and-0213). |
| A number from the MMI | [Identify the version field](docs/firmware.md#which-number-should-i-report). The two Q2s on [MU 1325](docs/firmware.md#can-two-q2s-show-mu-1325-with-different-software-trains) had different full software identifiers. |
| A number from the cluster | Search [J285 0253](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-J285-0253) or [compare the R8 and TT](docs/firmware.md#do-the-r8-and-tt-share-a-cluster-version). |
| A route on CarPlay or Android Auto | Compare [a phone map](https://al0x99.github.io/audi-mmi-cockpit/navigation/#map=phone), [Audi's map](https://al0x99.github.io/audi-mmi-cockpit/navigation/#map=audi) and [turns without a map](https://al0x99.github.io/audi-mmi-cockpit/navigation/#cluster=shown&map=none). Check the head-up display (HUD) separately. |
| Two cars with the same version | [Cars on 4803](docs/firmware.md#four-reports-on-4803) include four navigation reports and one version reading. [A6 reports on 4397](docs/firmware.md#why-ask-about-the-dials-on-an-a6) gave different HUD results. |
| Two MMI packages | [Compare selected settings locally](docs/firmware.md#compare-two-packages) or [try two sample files](docs/firmware.md#try-a-comparison-without-firmware). |

**Can the phone send a map to the cluster?** Turn arrows and a distance can appear while the map still comes from Audi. [Compare the two screens](docs/how-it-works.md#can-the-cluster-show-a-carplay-map) and [check the app version](docs/firmware.md#reading-a-phone-report). On one [A3 with 4853](https://al0x99.github.io/audi-mmi-cockpit/navigation/#q=A3+4853), Google Maps directions disappeared with 26.x and returned with 25.x.

**What changed in P4398?** The [CarPlay settings](docs/firmware.md#navigation-settings) enable turn guidance and disable the alternate screen, and in `dio_manager` the alternate-display helpers have no callers. P3853 leaves both unspecified. I saw the [P4398 music player](docs/firmware.md#the-p4398-player-on-an-a3-cluster) on the bench cluster with P3853 services. I have yet to verify the cluster with P4398 services and interface together.

## What works

| | Measured result |
|---|---|
| **Full cluster image** | 1920 × 720, with speed and engine speed needles following simulated input |
| **100 cold starts in a row** | The cluster on its own reached a verified image every time, in about 20 seconds |
| **30 minutes of rendering** | 7,650 of 7,650 displayed frames matched their GPU memory, with no GPU reset |
| **Centre screen software** | P3853 services exchange menu state with the cluster. I tested both the P3853 and P4398 interfaces with those services. |
| **Video into the cluster** | Three radio station pages arrived with zero differences over 206,976 pixels each |
| **Navigation, music, calls** | A scripted drive passed 13 of 13 checks in six sessions |
| **Gear changes** | D3 to D4 and back on the display, 492 of 493 frames in agreement with the model |

## What does not

- **Speed.** Under pure emulation the cluster presents about 4 images per second. KVM on a faster PC presents 42 to 48, but nearly all of them repeat the previous image. In one 54 second run the picture changed only 47 times.
- **Response.** Under pure emulation the needle starts moving about 1 second after a command and settles in about 7.5 seconds. In [14 Classic readings](docs/results.md#do-the-digits-and-needles-agree-at-the-same-time), the digits changed 5.83 to 6.93 seconds before both needles settled.
- **Starting both units together.** Only [2 of 10 cold starts](docs/results.md#ten-cold-starts-with-the-centre-screen) reached both dials. On the other eight attempts the bench timed out waiting for the display service or the media players.
- **Switching menus.** Twice the trip computer came back on screen while the cluster still reported Audio. I recorded [the reply, status and image for each selection](docs/results.md#can-the-trip-computer-return-while-the-cluster-still-reports-audio).
- **A real phone.** No image from an iPhone has reached the bench. CarPlay tests use synthetic sources.

Of 60 goals, 10 pass, 32 are partial, 11 fail and 7 are untested. In [six two-hour attempts](docs/results.md#did-the-cluster-run-for-two-hours), no run met every check. In one, the cluster kept drawing the dials for [34 minutes after the last radio frame](docs/results.md#what-kept-running-after-the-last-radio-frame).

## Gallery

| | |
|---|---|
| <img src="docs/media/navigation.webp" alt="Turn instruction and route between the dials at 48 km/h"><br>Turn by turn navigation | <img src="docs/media/music.webp" alt="Album cover and track title between the dials at 50 km/h"><br>Music from the simulated phone |
| <img src="docs/media/video-parked.webp" alt="Video of a road between the dials with the car at a standstill"><br>Video while stationary | <img src="docs/media/stock-page.webp" alt="Date and time page in German with the car at 118 km/h"><br>A page drawn entirely by the firmware |

## Try the vehicle model

[![Driving demo with road, instrument cluster and controls](docs/media/drive-demo.webp)](https://al0x99.github.io/audi-mmi-cockpit/drive/)

The [driving demo](https://al0x99.github.io/audi-mmi-cockpit/drive/) runs the Python model that feeds the bench. It simulates the engine, seven gears, fuel, temperatures, gradient, wind, traffic and traffic lights. Use a keyboard, mouse, gamepad or touch.

To run the demo locally, start a server from the repository root.

```sh
python3 -m http.server 3000 --bind 127.0.0.1 --directory docs
```

Open <http://127.0.0.1:3000/drive/>. The page downloads the [Pyodide](https://pyodide.org) runtime from a CDN. Press Ctrl+C in the terminal to stop the server.

## Try a pixel check

From the repository root, use Python 3 and [uv](https://docs.astral.sh/uv/) to compare synthetic images. The first command creates 15 PNGs. If `samples` already contains those files, skip that command. The generator refuses to overwrite an existing folder. The first comparison may need a connection to download Pillow.

```sh
python3 tools/generate_frames.py samples
uv run --with pillow tools/count_changes.py samples/transport
uv run --with pillow tools/count_changes.py --box 0 0 1920 720 samples/transport
```

The whole image changes in **4 of 4** consecutive pairs. The visible area changes in **2 of 4**. The bottom two rows stand in for control data. [See the three sample folders](docs/results.md#try-the-frame-counter-check) or [match two recordings by a visible detail](docs/results.md#how-can-i-compare-recordings-that-start-at-different-times).

## How it fits together

```mermaid
flowchart LR
  model["Vehicle model<br>speed, gears, fuel"] -->|"signals over SPI"| cluster
  phone["Simulated phone<br>map, music, calls"] --> video
  mmi["Centre screen firmware<br>ARM64, Java, Angular"] --> video["Video link<br>LVDS, CSI-2"]
  mmi <-->|"menu state over UART"| cluster
  video --> cluster["Cluster firmware<br>x86, original"]
  cluster -->|"OpenGL draw calls"| gpu["Emulated<br>Intel Gen9 GPU"]
  gpu --> plane["Display plane<br>1920 × 720"]
```

Read [how it works](docs/how-it-works.md) for the path of a signal, the video link and the way each frame is verified.

## What is in this repository

| Path | Content |
|---|---|
| [`bench`](bench) | [Bench code](bench/README.md): QEMU devices, launchers, simulated phone and car, and the readers that measure a run |
| [`docs/drive`](docs/drive) | Python vehicle model, road in Three.js and dashboard in Canvas |
| [`docs/models`](docs/models) | [Public records in JSON](docs/models/records.json), indexed by model, software and type of evidence |
| [`docs/navigation`](docs/navigation) | Illustrated guide to turn arrows, built-in maps and phone maps, with sources for each report |
| [`docs`](docs) | [Bench design](docs/how-it-works.md), [results](docs/results.md), [failed approaches](docs/dead-ends.md) and [measurement files](docs/results.md#check-the-measurements) |
| [`tools`](tools) | [Read MMI settings](docs/firmware.md#read-your-own-configuration-locally), [compare PNGs](docs/results.md#choose-a-frame-comparison) and [rebuild the public tables](#questions-and-contributions) |

Firmware, memory dumps and files generated from them are not included, and I cannot provide them. You can run the demo and [build the bench's QEMU](bench/README.md#build-qemu-without-firmware) from this repository. Starting the original cluster takes your own copy of the exact firmware.

## Questions and contributions

**Know your MMI version?** [Share the current reading](https://github.com/al0x99/audi-mmi-cockpit/issues/new?template=version.yml) from your car or myAudi. Include the model and year if known. A [TT and a TT RS](docs/firmware.md#which-tt-version-goes-with-mu-1339) show why the full train helps even when the MU number is the same.

**What does your cluster show during a phone route?** [Share a CarPlay or Android Auto observation](https://github.com/al0x99/audi-mmi-cockpit/issues/new?template=navigation.yml). Give the [installed MMI version](docs/firmware.md#which-number-should-i-report) or write `unknown`. Describe the centre screen, cluster and HUD during the same turn. Use a previous observation or check while parked.

For other questions or corrections, [open an issue](https://github.com/al0x99/audi-mmi-cockpit/issues). Please leave out firmware, keys, logs and vehicle identifiers.

To contribute a sourced record, edit [`records.json`](docs/models/records.json). [Choose the evidence type and version fields](docs/firmware.md#contribute-a-record) before rebuilding the model picker and both tables from the repository root.

```sh
python3 tools/build_reports.py
python3 tools/build_reports.py --check
```

## Credits and licence

The code is under the [MIT licence](LICENSE), except for `bench`, which follows QEMU and LIVI under [GPL licences](bench/README.md#licences). The text in `docs` is under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The demo includes [Three.js](https://threejs.org) under its own [MIT licence](docs/drive/vendor/LICENSE).

Screenshots and the clip show Audi's user interface and document the research. They are not covered by these licences. Audi, Apple and CarPlay are trademarks of their owners. This project is independent and has no connection with them.
