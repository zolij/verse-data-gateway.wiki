# Verse Data Gateway Wiki

Verse Data Gateway is an unofficial, independent community project for
Star Citizen. This read-only Windows telemetry gateway turns selected game
data into a customizable phone or tablet MFD (multi-function display). It can
also optionally forward separately selected, aggregated telemetry to a
WebSocket receiver you operate.

The gateway does not control the game. Collection and each network destination
require explicit user action; no telemetry fields are selected automatically.
The local MFD is unencrypted and should only be used on a trusted network.

> **Current Star Citizen compatibility: PTU only.** The PTU installation
> checked on Nov 22, 2026 reports build `5.0.202.10025` (changelist
> `13248297`; manifest dated Nov 20, 2026). The gateway's telemetry mapping
> was recovered from PTU `5.0.202.205` (changelist `13238477`), so compatibility
> with other builds is not guaranteed. LIVE is not supported.

## Guides

- [Getting started](https://github.com/zolij/verse-data-gateway/wiki/Getting-Started): install the app, enable the game
  telemetry service, and start a local session.
- [Local phone/tablet MFD](https://github.com/zolij/verse-data-gateway/wiki/Local-MFD): network setup, pairing, profiles,
  widgets, and automatic page switching.
- [Remote receiver](https://github.com/zolij/verse-data-gateway/wiki/Remote-Receiver): optional WSS forwarding and receiver
  requirements.
- [Privacy and safety](https://github.com/zolij/verse-data-gateway/wiki/Privacy-and-Safety): network exposure, local data,
  update checks, and optional application usage statistics.
- [Troubleshooting](https://github.com/zolij/verse-data-gateway/wiki/Troubleshooting): common setup and connection issues.

## Project documentation

For version-specific details, see the [README](https://github.com/zolij/verse-data-gateway/blob/main/README.md), the
[installation and update guide](https://github.com/zolij/verse-data-gateway/blob/main/docs/INSTALLATION.md), the
[receiver and local MFD protocol](https://github.com/zolij/verse-data-gateway/blob/main/docs/PROTOCOL.md), and the
[usage statistics documentation](https://github.com/zolij/verse-data-gateway/blob/main/docs/USAGE-STATISTICS.md).

Star Citizen and related marks belong to their respective owners. This is an
independent community project and is not affiliated with or endorsed by Cloud
Imperium Games. The telemetry protocol is build-specific and is not an
official or stable SDK.
