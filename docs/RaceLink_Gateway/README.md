# RaceLink Gateway

Firmware for the **RaceLink USB Gateway**.

This repository contains the embedded gateway firmware used within the **RaceLink** ecosystem. The gateway acts as the bridge between the wireless RaceLink nodes and the host software running on a computer or Raspberry Pi.

In a typical setup:

- **RaceLink_WLED** provides wireless nodes based on WLED
- **RaceLink_Gateway** sends commands to those nodes and receives their responses and telemetry
- **RaceLink_Host** communicates with the gateway over USB and provides higher-level control, logic, and user interfaces

This repository is focused on the **gateway firmware only**. It does **not** contain WLED node firmware and it does **not** contain the host-side application.

---

## What this repository provides

- firmware for the **RaceLink USB Gateway**
- a **wireless-to-USB bridge** for the RaceLink system
- radio transport handling for RaceLink packets
- USB framing for communication with the host software
- board-specific configuration for supported gateway hardware
- optional local status/debug output on the integrated OLED display

---

## Role in the RaceLink ecosystem

The RaceLink Gateway sits between the host and the wireless devices.
For the system-level diagram and component table, see the top-level
[the home page](../index.md) §"System overview".

Typical responsibilities of the gateway:

- receiving commands from **RaceLink_Host** over USB
- sending those commands over the wireless link
- opening and managing receive windows after transmissions
- receiving packets from wireless nodes
- forwarding received packets, RSSI and SNR metadata, and transport events back to the host over USB

---

## Current project structure

The current repository is organized as a PlatformIO project with the usual directories:

```text
RaceLink_Gateway/
├─ include/
├─ lib/
├─ src/
│  ├─ main.cpp
│  ├─ racelink_proto.h
│  └─ racelink_transport_core.h
├─ test/
└─ platformio.ini
```

---

## Hardware and build target

> For the supported gateway boards themselves — manufacturer links, the
> complete pin map with the function of every GPIO, and the buy-time
> constraints — see
> [Supported hardware](../reference/hardware.md) §"Gateways". This
> section covers the build side only.

The current `platformio.ini` defines two PlatformIO environments:

- `WirelessStickV3-ESP32S3` — Heltec Wireless Stick V3 (0.49″ 64×32 OLED)
- `HeltecWiFiLoRa32V4-ESP32S3` — Heltec WiFi LoRa 32 V4 (0.96″ 128×64 OLED)

Both share the `[common]` section — same ESP32-S3 target, same radio and
OLED pin map — and differ in the OLED panel geometry, in the
`ARDUINO_USB_CDC_ON_BOOT=1` flag the V4 needs for its native USB, and in
`RACELINK_FEM_HELTEC_V4=1` for its
[amplifier](../reference/hardware.md#gateway-pin-map).

The configuration is currently based on an **ESP32-S3** target and includes:

- SX1262 radio support
- OLED support via **U8g2**
- USB serial communication to the host
- board-specific pin definitions through compile-time build flags

The current build configuration also defines the gateway as:

- `DEV_TYPE=1`
- `DEV_TYPE_STR="RaceLink_Gateway_v4"`

---

## Communication overview

The gateway bridges two transports: USB framing toward the host and a
RaceLink packet protocol over LoRa toward the wireless nodes. Both are
specified in the cross-component spec — see
[Wire protocol](../reference/wire-protocol.md) for USB framing,
opcodes, header layout, and the gateway state machine.

LoRa radio defaults (frequency, bandwidth, SF, coding rate, sync word)
live in the firmware source and are surfaced for operators in
[Gateway operator setup](operator-setup.md).

---

## Display and local status output

The current firmware supports a small OLED display and can show status/debug information locally. The project uses **U8g2** for the display implementation.

Typical locally shown information includes transmission and reception counters as well as temporary packet debug output.

---

## Requirements

Before building, make sure you have:

- **PlatformIO** installed  
  Either through **VS Code + PlatformIO extension** or a standalone PlatformIO installation
- a supported gateway hardware platform compatible with the configured environment
- the required USB connection for flashing and host communication

---

## Quick start

### 1. Clone the repository

```bash
git clone https://github.com/PSi86/RaceLink_Gateway.git
```

### 2. Open it in PlatformIO

Open the project in **VS Code** with the **PlatformIO** extension installed.

### 3. Build the firmware

Build the current gateway firmware with:

```bash
pio run -e WirelessStickV3-ESP32S3
```

### 4. Flash the firmware

Flash the firmware to the target board using PlatformIO or your preferred upload workflow.

If you do not want to build at all, the releases page publishes
pre-built binaries for both gateway environments — see
[Flashing firmware from a release](../flashing.md) for the
`esptool` / web-flasher procedure on Windows and Linux.

### 5. Connect it to the host

After flashing, connect the gateway to the machine running **RaceLink_Host** via USB.

---

## Dependencies

The current `platformio.ini` declares these external libraries:

- `jgromes/RadioLib`
- `olikraus/U8g2`

These are used for:

- radio communication
- OLED rendering

---

## Configuration notes

At the moment, the project uses compile-time definitions in `platformio.ini` for hardware-specific settings such as:

- radio pin mapping
- OLED pin mapping
- gateway device type
- board-level options
- selected radio module type

If you port the gateway firmware to different hardware, you will most likely need to adjust those build flags.

---

## Example hardware-specific settings currently defined

The current configuration includes compile-time definitions for:

- radio pins such as `RACELINK_CS`, `RACELINK_SCK`, `RACELINK_MOSI`, `RACELINK_MISO`, `RACELINK_RST`, `RACELINK_BUSY`, and `RACELINK_DIO1`
- OLED pins such as `OLED_SDA`, `OLED_SCL`, and `OLED_RST`
- `PIN_VEXT`
- `RX_STICKY`
- the gateway device type and device type string

The source also checks that these required definitions are present at build time.

---

## Integration with other RaceLink repositories

For the full component table and repository URLs, see the top-level
[the home page](../index.md). For operator-side gateway setup, see
[`operator-setup.md`](operator-setup.md).

---

## Customizing for your own hardware

If your gateway hardware differs from the currently configured target, you will most likely need to adjust:

- board type in `platformio.ini`
- radio module selection
- radio SPI pins
- OLED pins
- power enable pin definitions
- upload and monitor settings
- optional debug and display behavior

For derived boards, it is usually best to duplicate the current PlatformIO environment and modify only the necessary values.

---

## Troubleshooting

### Build fails because a pin definition is missing
Check the build flags in `platformio.ini`. The source explicitly requires several radio and OLED pin definitions at compile time.

### The gateway builds but cannot communicate with nodes
Verify the selected radio module, pin mapping, and radio parameters such as frequency, bandwidth, spreading factor, and sync word.

### The gateway works over radio but not over USB
Check the USB serial connection, baud rate, and host-side framing expectations.

### The OLED remains blank
Verify the OLED pin definitions and display wiring.

---

## Intended audience

This repository is mainly intended for:

- RaceLink gateway firmware development
- custom gateway hardware for the RaceLink ecosystem
- developers integrating RaceLink wireless nodes with host-side software

---

## Related repositories

See the consolidated component table in
[the home page](../index.md).

---

## Notes

This repository provides the **gateway firmware layer** of the RaceLink project.

It is intended to be used together with the corresponding node firmware and host software, but it remains a separate repository so that gateway development, hardware adaptation, and firmware distribution can be managed independently.
