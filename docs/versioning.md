# Versioning & Compatibility

RaceLink is split across four source repositories. Since **1.0.0** their
versions belong together, see [Which versions fit together](#which-versions-fit-together).
Each repository stores its own number:

* `racelink-host` — Python wheel, version exposed as
  `racelink.__version__` and via `racelink-host-version`.
* `RaceLink_Gateway` — ESP32-S3 firmware. Version stored in
  `version.json` and part of the file names of a release.
* `RaceLink_WLED` — WLED usermod + build profiles. Version stored
  in `version.json` and part of the file names; firmware artefacts
  published per profile.
* `RaceLink_RH_Plugin` — RotorHazard plugin. Plugin version stored in
  `custom_plugins/racelink_rh_plugin/manifest.json`; the embedded
  host wheel is pinned per release.

## Which versions fit together

* **The first two numbers are the same in all four repositories.** Parts
  with the same first two numbers are made for each other, whatever their
  third number is: host 1.0.3 and gateway 1.0.0, for example.
* **The third number counts per repository,** and only where something has
  changed. A fix in the gateway firmware alone is gateway 1.0.1, the others
  stay at 1.0.0. The RotorHazard plugin carries the host with it, so a new
  host needs a new plugin too.
* **A new version such as 1.2.0 is released for all four,** even for those
  that have not changed. The [changelog](changelog.md) says which devices
  need the new firmware and which can keep what they have.

Before 1.0.0 every repository counted on its own. The last versions of that
time are host 0.1.9, plugin 0.2.19, gateway 0.1.10 and
RaceLink_WLED 0.1.14.

The web flasher and the website carry the same first two numbers in their
`package.json`. They have no releases, and neither does this documentation:
what is on their `main` is published.

## Wire-protocol version

The wire format carries a separate, **wire-only** version pair in
`racelink_proto.h`:

```c
PROTO_VER_MAJOR = 2
PROTO_VER_MINOR = 2
```

Bump rules:

* **Bump `MINOR`** for backward-compatible additions: a new opcode
  whose absence is harmless, a new optional flag bit, etc.
* **Bump `MAJOR`** for breaking changes: a struct reshape, an opcode
  reused with new semantics, etc.

`racelink_proto.h` belongs to `RaceLink_Host`. `RaceLink_Gateway` and
`RaceLink_WLED` carry a copy with the same content. A protocol change
starts in the host repository and is committed in all three. The other
shared headers belong to `RaceLink_WLED`, see
[Shared headers](RaceLink_Host/developer-guide.md#shared-headers) for the
list and the test that compares them.

## Cross-component compatibility

No part checks the release version of another one. What two parts
understand of each other is decided at the wire-protocol layer: a host
targeting `PROTO_VER_MAJOR=2` interoperates with any gateway/WLED that also
targets `PROTO_VER_MAJOR=2`. The protocol version is not the release
version, RaceLink 1.0.0 speaks protocol 2.2.

A practical rule of thumb:

| Direction | Compatibility expectation |
|---|---|
| Host ↔ Gateway | Major-version-aligned. `OPC_SYNC` extends from 4 → 5 bytes; older gateways accept the 5 B form, but a node flashed with old firmware rejects the trailing flags byte. **Synchronised rollout required** for the 5-byte SYNC form. |
| Host ↔ WLED node | Major-version-aligned. Older nodes silently drop unknown opcodes; new opcodes on a host running an old node fleet are no-ops. |
| Gateway ↔ WLED node | Same. |
| Host ↔ RH plugin | Plugin imports `racelink-host` as a package; the plugin manifest pins an immutable host wheel. A new host reaches users of the plugin only with a new plugin release. |

## Release flows

Every workflow has a field `version`. Left empty it counts up the third number.
For a common version enter the same number in all four.

* **Host wheel.** `.github/workflows/release.yml` (Actions UI). See
  [`RaceLink_Host/README.md`](RaceLink_Host/README.md) §Release artifacts. Output:
  `racelink_host-<version>-py3-none-any.whl`,
  `racelink-host-<version>.tar.gz`,
  `racelink-host-<version>-sha256.txt`.
* **Gateway firmware.** `.github/workflows/release.yml` in
  `RaceLink_Gateway`. Runs the tests, builds the firmware for both
  supported boards and publishes it as a GitHub release; the version comes
  from `version.json`. To build it yourself see
  [`RaceLink_Gateway/README.md`](RaceLink_Gateway/README.md).
* **WLED firmware.** `.github/workflows/release.yml` in
  `RaceLink_WLED`. Builds on the WLED release named in
  `wled_source.json` unless a `wled_ref` override is supplied, with the
  patches named there; puts the version from `version.json` into the
  file names. See [`RaceLink_WLED/README.md`](RaceLink_WLED/README.md)
  §"GitHub release workflow".
* **RH plugin.** `.github/workflows/offline-release.yaml` in
  `RaceLink_RH_Plugin`. Resolves the latest published `RaceLink_Host`
  release (or an explicit override), bumps the manifest version,
  builds the offline ZIP. See
  [`RaceLink_RH_Plugin/release-playbook.md`](RaceLink_RH_Plugin/release-playbook.md).

## Gateway / firmware version reporting

Gateways and nodes do not report their release version yet. The column *FW* of
the device table shows the first number of the wire protocol, 2 for every
device. Which release is on a device is known only from the file it was flashed
with.

* The **gateway** identifies itself via `GW_CMD_IDENTIFY` (a
  USB-only command); the reply carries an identity string with the
  device type (`DEV_TYPE_STR="RaceLink_Gateway_v4"`).
* **WLED nodes** carry `WLED_RELEASE_NAME` baked at build time. WLED's
  `/json/info` endpoint returns it; the host's OTA workflow uses it
  to validate firmware compatibility (Gate 4 of the OTA acceptance
  check — see
  [`RaceLink_Host/developer-guide.md`](RaceLink_Host/developer-guide.md) §"WLED
  OTA gate matrix").

## When to bump what

| Change | Bump |
|---|---|
| Add a new opcode (backward compatible) | `PROTO_VER_MINOR` + the next second number in all four repositories; coordinated PR across the three repos that carry the protocol |
| Reshape a struct or reuse an opcode value | `PROTO_VER_MAJOR` + the next first number in all four repositories, released together |
| Add a feature that needs new versions of several parts | the next second number in all four repositories |
| Add a host-only feature (no wire change) | host patch version |
| Fix a host-only bug | host patch version |
| WLED usermod-only change | RaceLink_WLED patch version |
| Gateway firmware-only change | gateway patch version |
| RH plugin glue change | plugin patch version (host wheel pin can stay the same) |
| New host for users of the plugin | plugin patch version, with the new host wheel |
