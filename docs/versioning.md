# Versioning & Compatibility

RaceLink is split across four source repositories. Since **1.0.0** their
versions belong together, see [Which versions fit together](#which-versions-fit-together).
Each repository stores its own number:

* `racelink-host` — Python wheel, version exposed as
  `racelink.__version__` and via `racelink-host-version`.
* `RaceLink_Gateway` — ESP32-S3 firmware. Version stored in
  `version.json`, part of the file names of a release and reported to the
  host.
* `RaceLink_WLED` — WLED usermod + build profiles. Version stored
  in `version.json`, part of the file names and reported to the host;
  firmware artefacts published per profile.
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

## The wire protocol has no version of its own

Until 1.0.0 `racelink_proto.h` had a version pair, 2.0 at last in a release.
Nothing compared it. Since the first two numbers of the releases say what fits
together, it is gone.

`racelink_proto.h` belongs to `RaceLink_Host`. `RaceLink_Gateway` and
`RaceLink_WLED` carry a copy with the same content. A protocol change
starts in the host repository and is committed in all three. The other
shared headers belong to `RaceLink_WLED`, see
[Shared headers](RaceLink_Host/developer-guide.md#shared-headers) for the
list and the test that compares them.

## Cross-component compatibility

The host compares the first two numbers of its own version with those of every
gateway and node and marks the ones that do not fit, see
[Firmware versions](RaceLink_Host/webui-overview.md#firmware-versions). It only
says so. A device that does not fit can still be used and updated.

A practical rule of thumb:

| Direction | Compatibility expectation |
|---|---|
| Host ↔ Gateway | Same first two numbers. `OPC_SYNC` extends from 4 → 5 bytes; older gateways accept the 5 B form, but a node flashed with old firmware rejects the trailing flags byte. **Synchronised rollout required** for the 5-byte SYNC form. |
| Host ↔ WLED node | Same first two numbers. Older nodes silently drop unknown opcodes; new opcodes on a host running an old node fleet are no-ops. |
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

* **Nodes** report the first two numbers with every answer to a search and
  after every start, and show the whole version on their WLED info page as
  *RaceLink Version*.
* **Gateways** report the whole version after every connect.
* Devices before 1.0.0 report no release. The host recognises them and shows
  *before 1.0*.

Besides the version:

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
| Add a new opcode (backward compatible) | the next second number in all four repositories; coordinated PR across the three repos that carry the protocol |
| Reshape a struct or reuse an opcode value | the next first number in all four repositories, released together |
| Add a feature that needs new versions of several parts | the next second number in all four repositories |
| Add a host-only feature (no wire change) | host patch version |
| Fix a host-only bug | host patch version |
| WLED usermod-only change | RaceLink_WLED patch version |
| Gateway firmware-only change | gateway patch version |
| RH plugin glue change | plugin patch version (host wheel pin can stay the same) |
| New host for users of the plugin | plugin patch version, with the new host wheel |
