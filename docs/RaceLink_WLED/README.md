# RaceLink WLED Usermod

A custom WLED usermod for **RaceLink wireless nodes**.

This repository contains the RaceLink-specific WLED usermod code as well as ready-to-use **build profiles** for supported hardware variants. It is intended for users who want to build WLED firmware with RaceLink support **without depending on a custom WLED fork**.

In a typical setup:

- **RaceLink_WLED** provides the wireless node firmware
- **RaceLink_Gateway** sends commands to those nodes, receives their responses, and bridges the wireless link to USB
- **RaceLink_Host** communicates with the gateway over USB and provides higher-level control logic, integrations, and web interfaces

This repository is focused on the **WLED-based node side** of the RaceLink ecosystem. It does **not** contain the gateway firmware and it does **not** contain the host-side application.

> **Status:** Testing.

---

## What this repository provides

- the **RaceLink WLED usermod**
- ready-to-use **PlatformIO build profiles** for supported hardware variants
- board-specific compile-time settings such as:
  - wireless modem selection
  - SPI pin **defaults** (overridable at runtime — see below)
  - LED pin and strip configuration
  - selected WLED feature flags
  - battery usermod configuration
  - optional e-paper display support

The radio control pins and the optional e-paper bus and control pins are now **runtime-configurable** through the WLED settings UI. The build-profile `-D RACELINK_PIN_*` and `-D RACELINK_EPAPER_*` flags become per-target *defaults* — first boot on a freshly-flashed device picks the correct pins automatically, and operators can override individual pins later without re-flashing. See [`pin-config.md`](pin-config.md) for the operator-facing flow.

The radio chip family (SX1262 vs LLCC68) remains a compile-time choice; see the [radio-modules developer guide](radio-modules.md) for the rationale and how to extend support.

---

## Role in the RaceLink ecosystem

RaceLink_WLED provides the wireless node firmware layer of the
RaceLink system. For the system-level diagram and component table,
see the top-level [the home page](../index.md) §"System overview".

Typical responsibilities of the WLED-based node firmware:

- receiving RaceLink packets over the wireless link
- applying control and configuration commands on the node
- driving one or more LED outputs through WLED
- participating in synchronization flows
- reporting node responses and device-specific status back through the gateway to the host
- optionally supporting battery monitoring and e-paper display features on supported hardware

---

## Current project structure

The repository currently contains the RaceLink WLED usermod sources plus build-profile files for supported hardware variants:

```text
RaceLink_WLED/
├─ build_profiles/          board profiles, one per hardware variant
├─ data/                    rf_channels.json, the channel plan the nodes share
├─ docs/                    design notes for individual features
├─ scripts/                 release tooling (staging, versioning, WLED patching)
├─ tests/                   tests for the tooling and for logic that runs without a device
├─ library.json             PlatformIO manifest for the usermod
├─ wled_source.json         the pinned WLED ref and upstream patches
├─ version.json             the RaceLink_WLED release version
├─ racelink_wled.h/.cpp     the usermod itself
├─ racelink_proto.h         the RaceLink wire protocol
├─ racelink_channel_label.h which channel number a node shows at boot
├─ racelink_transport_*.h   radio and Ethernet transports
├─ racelink_w5500_udp.h     W5500 UDP driver for the Ethernet node
├─ racelink_headless.h      headless-master mode
├─ racelink_indicators.h    LED feedback patterns
├─ racelink_track_fx.h      soft overlays in a seat's colour during a race
├─ racelink_epaper.h/.cpp   optional e-paper display support
├─ *_nvs.h                  persisted LED and radio configuration
└─ readme.md
```

This layout combines the usermod source itself with the hardware-specific PlatformIO override profiles required to build supported RaceLink node variants.

---

## Supported hardware profiles

> For the boards themselves — which product each profile targets, who
> makes it, and the complete pin map with the function of every GPIO —
> see [Supported hardware](../reference/hardware.md) §"Nodes". This
> section lists the build profiles.

The repository currently includes the following build profiles:

- `RaceLink_Node_v1_c3_ct62.platformio_override.ini`
- `RaceLink_Node_v3_s2_llcc68.platformio_override.ini`
- `RaceLink_Node_v3_s2_llcc68_epaper.platformio_override.ini`
- `RaceLink_Node_v4_s3_llcc68.platformio_override.ini`
- `RaceLink_Node_v5_s3_eth.platformio_override.ini`
- `RaceLink_Node_v6_s3_heltec_wpaper.platformio_override.ini`
- `bak_RaceLink_Node_v3_s2_llcc68.platformio_override.ini`
- `all_profiles.platformio_override.ini`

These profiles contain the required compile-time configuration for the currently supported RaceLink node hardware.

Two of the profiles are special variants:

- **`RaceLink_Node_v5_s3_eth`** builds the node with the Ethernet
  backend (`-D RACELINK_ETH`) for an ESP32-S3 + Wiznet W5500 module
  instead of a LoRa radio. See the host-side
  [Ethernet networks](../RaceLink_Host/ethernet-networks.md) guide.
- **`RaceLink_Node_v6_s3_heltec_wpaper`** targets the Heltec Wireless
  Paper board (ESP32-S3 + SX1262 + a built-in 2.13″ e-paper panel,
  device type 51) and builds as a **starting-block** node, sharing the
  v3 startblock's pilot-slot / e-paper feature set. Heltec ships this
  board with two different panels, so the GxEPD2 panel class is
  compile-time selectable (`RACELINK_EPAPER_PANEL_E0213A367` / `_FC1` /
  default `GDEY037T03`).

---

## Requirements

> **You may not need to build at all.** Every shipping profile below is
> published as a pre-built binary on the releases page. If you only want
> to commission hardware, go straight to
> [Flashing firmware from a release](../flashing.md) — it covers
> `esptool` and browser-based flashers on Windows and Linux. Build from
> source when you need custom hardware or firmware changes.
>
> **A non-EU frequency is no longer a reason to build.** The channel is
> written into the image by the
> [web flasher](../flashing.md#the-web-flasher-fwracelinkdev), or set
> afterwards from the host; the firmware accepts 863–928 MHz at runtime
> regardless of what the build compiled in. What you cannot change in
> software is the band the board's LoRa module is populated for — match
> that to your region when you buy.

Before building, make sure you have:

- a local checkout of the official **WLED** repository
- **PlatformIO** installed  
  Either through **VS Code + PlatformIO extension** or a standalone PlatformIO installation
- a supported ESP32-based target board
- the matching RaceLink build profile for your hardware

For GitHub-hosted release builds, this repository now also contains a release workflow that checks out the official `wled/WLED` source tree automatically. Maintainers do not need to vendor the WLED codebase into this repository.

---

## Quick start

### 1. Get the official WLED repository

Clone or download the official WLED repository:

```bash
git clone https://github.com/wled/WLED.git
```

You can also fork it on GitHub first and then clone your fork.

### 2. Get this RaceLink repository

Clone or download this repository:

```bash
git clone https://github.com/PSi86/RaceLink_WLED.git
```

### 3. Select the matching build profile

Choose the `.platformio_override.ini` file that best matches your hardware from the `build_profiles` directory.

### 4. Copy it into the WLED root directory

Copy the selected profile into the root of your local WLED checkout and rename it to:

```text
platformio_override.ini
```

WLED loads this file automatically via its PlatformIO configuration.

### 5. Build the firmware

Run PlatformIO with the environment defined in the selected profile:

```bash
pio run -e <envname>
```

or build it directly from **VS Code / PlatformIO**.

---

## Example build commands

Depending on the selected profile, typical build commands may look like this:

```bash
pio run -e RaceLink_Node_v1_c3_ct62
pio run -e RaceLink_Node_v3_s2_llcc68
pio run -e RaceLink_Node_v3_s2_llcc68_epaper
pio run -e RaceLink_Node_v4_s3_llcc68
pio run -e RaceLink_Node_v5_s3_eth
pio run -e RaceLink_Node_v6_s3_heltec_wpaper
```

---

## GitHub release workflow

The supported path for publishing firmware artifacts is the manual GitHub Actions workflow in `.github/workflows/release.yml`.

That workflow:

- uses this repository as the canonical source for the RaceLink usermod and release version
- checks out the official `wled/WLED` repository into a temporary build directory
- checks out the WLED release named in `wled_source.json`, unless a specific `wled_ref` is entered in the workflow UI
- applies the patches named there, at present one: it lets the battery usermod export its readings
- stages the local RaceLink usermod into the checked-out WLED tree
- stages each shipping `platformio_override.ini` profile and builds only the `[env:...]` targets defined in that profile
- publishes the resulting firmware artifacts plus a checksum manifest into a GitHub release

### Release versioning

Release versioning follows the same pattern used by `RaceLink_Host` and `RaceLink_RH_Plugin`:

- `version.json` is the canonical source of the RaceLink_WLED release version. `scripts/bump_release_version.py` writes it into `racelink_version.h`, which the firmware reports to the host and shows on its info page
- the workflow accepts an optional `version` override
- if `version` is empty, the workflow increments the current patch version automatically
- the workflow commits both files, creates the `v<version>` tag, pushes the selected branch and tag, and then publishes the GitHub release

### Manual release flow

1. Open GitHub Actions and run `.github/workflows/release.yml`.
2. Set `target_branch` to the branch you want to release from.
3. Optionally set `version`.
4. Optionally set `wled_ref`. If it is left empty, the workflow uses the release named in `wled_source.json`.
5. The workflow builds the shipping RaceLink profiles, uploads the firmware binaries plus a checksum manifest, commits the release metadata, creates the release tag, and publishes the GitHub release.

### Local development vs release builds

Local development builds still follow the normal manual process described earlier in this README: you work against your own WLED checkout and copy a selected profile to `platformio_override.ini`.

GitHub-hosted release builds are different:

- they always start from a fresh official WLED checkout
- they stage the current RaceLink_WLED branch contents into that checkout
- they package release-ready binaries for all shipping RaceLink profiles in one release

---

## Build profile notes

The provided build profiles currently define hardware-specific values such as:

- modem type (`RACELINK_SX1262` or `RACELINK_LLCC68`)
- SPI pin mapping for the radio
- radio parameters such as frequency, bandwidth, spreading factor, and TX power
- LED data pins and bus configuration
- battery measurement settings
- optional e-paper display pin mapping

This means that users should **start with the closest matching profile** and then adjust it if their hardware differs.

---

## Using this repository as an external usermod source

The intended usage model is:

1. keep your local WLED checkout based on the **official WLED repository**
2. reference this repository through `custom_usermods`
3. keep all RaceLink-specific board settings inside `platformio_override.ini`

This avoids the need for a dedicated WLED fork just to build RaceLink-enabled firmware.

---

## Integration with other RaceLink repositories

For the full component table and repository URLs, see the top-level
[the home page](../index.md). The official upstream WLED source is
at https://github.com/wled/WLED. For operator-side WLED-node setup,
see [`operator-setup.md`](operator-setup.md).

---

## Customizing for your own hardware

If your hardware differs from the provided profiles, you will most likely need to adjust:

- radio SPI pins
- modem type
- LED pin definitions
- button pin
- battery measurement pin and scaling
- optional e-paper pins
- selected WLED feature flags

For derived hardware, it is usually easiest to duplicate the closest matching profile and modify only the necessary values.

---

## Troubleshooting

### Build fails because the environment name does not exist

Make sure the environment name passed to `pio run -e ...` matches the `[env:...]` section inside the selected profile.

### Usermod is not found

Verify that the selected profile contains the correct `custom_usermods` entry and that the referenced repository or local path is available.

### Wrong pin mapping or non-working radio

The radio pins are runtime-overridable via **Config → Usermod Settings → RaceLink → pins** in the WLED Web UI; see [`pin-config.md`](pin-config.md). If the saved values look correct and the radio still fails to initialise, check the `RACELINK_PIN_*` defaults and the modem selection (`-D RACELINK_SX1262` vs `-D RACELINK_LLCC68`) in the chosen build profile.

If the WLED **Info** panel shows `RaceLink Init: FAIL` immediately after boot, this is usually a PinManager conflict — another WLED feature (most often an LED bus) has already claimed one of the configured pins. Resolution steps are in [`pin-config.md`](pin-config.md) §"PinManager conflict troubleshooting".

### Wrong battery reading

Review the battery measurement pin and voltage multiplier settings in the profile.

### The firmware builds but does not behave as expected in the RaceLink system

Check that the node build profile matches the actual hardware and that the gateway and host components in the rest of the system are using compatible settings and firmware versions.

---

## Intended audience

This repository is mainly intended for:

- RaceLink node firmware builds
- custom WLED-based RaceLink hardware
- development and testing of RaceLink-compatible wireless nodes
- developers building complete RaceLink systems from host to gateway to node

---

## Related repositories

See the consolidated component table in
[the home page](../index.md). Upstream WLED:
https://github.com/wled/WLED.

---

## Notes

This repository provides the **WLED-based wireless node layer** of the RaceLink project.

It does not replace the official WLED repository, but extends it with RaceLink-specific functionality and hardware profiles so that RaceLink-compatible wireless nodes can be built and integrated into the larger RaceLink system.
