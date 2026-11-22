# Troubleshooting

## The gateway does not receive game telemetry

The application currently supports **PTU only**; LIVE is unsupported. The PTU
installation checked on Nov 22, 2026 reports build `5.0.202.10025` (changelist
`13248297`). The gateway's telemetry mapping was recovered from PTU
`5.0.202.205` (changelist `13238477`), so compatibility with other builds is
not guaranteed. If the game is running LIVE, switch to the PTU build before
troubleshooting the connection.

- Confirm the game's local telemetry service is enabled using the persistent
  `user.cfg` setup in [Getting Started](https://github.com/zolij/sc-telemetry-gateway/wiki/Getting-Started#install-and-enable-game-telemetry).
  Check that its port matches **Settings > Game > Game port**. For a quick
  current-session test, the same settings can be entered in the game console.
- Select **Start collection**; collection is paused on launch and does not
  resume automatically.
- Confirm the expected fields are selected for the destination you are using.
  MFD and remote-upload field selections are independent.
- Some fields may be absent from the game stream until the corresponding game
  state exists. Missing values are shown as unavailable rather than fabricated
  as zero.

## A phone or tablet cannot open the MFD

- Enable local MFD access in **Settings > Local MFD**, choose a reachable
  network interface and port, and apply settings.
- Make sure the device is on the same trusted network and use the exact
  browser URL shown by the dashboard.
- Configure Windows Firewall to permit access on the intended trusted network.
  The gateway does not configure firewall rules for you.
- Do not forward the port through a router or use an untrusted network.

Pairing codes expire after two minutes and can be used once. Create a fresh
code if it expires. A pending request must be approved on the PC. After a
gateway restart, displays must pair again.

## A field is missing, unknown, or stale

Check that the field is selected under **MFD fields** and that it is available
in the shared-field library. A selected field may still be unavailable before
the game sends a value. Proto3 can omit genuine zero values, so the gateway
cannot always distinguish them from values omitted by the producer. Stale or
disconnected values are marked rather than presented as current.

For a current/max gauge, select both the current and matching maximum fields.
The values must be received with matching timestamps and connection state.

## Receiver upload is not progressing

- Confirm **Remote upload** is enabled, the WSS URL and API key are correct,
  **Remote fields** are selected, and collection was started after applying
  settings.
- Check the collection status for authentication, protocol, or network errors.
  A 401/403 or permanent protocol rejection requires user intervention.
- Ensure the receiver authenticates the WebSocket upgrade, accepts batches
  according to the [protocol](https://github.com/zolij/sc-telemetry-gateway/blob/main/docs/PROTOCOL.md), and acknowledges each
  matching batch ID.
- A disconnected receiver can cause backlog and eventual queue drops. The
  in-memory queue is bounded and is not a durable store.

## Settings or profile errors

Corrupt settings and invalid profile stores are reported rather than silently
replaced. Profile files are stored under
`%LOCALAPPDATA%\StarCitizenTelemetryGateway`; back up exported profiles before
moving to another PC. Do not share settings files because they may contain
sensitive configuration.

For install, update, and uninstall problems, see the
[installation guide](https://github.com/zolij/sc-telemetry-gateway/blob/main/docs/INSTALLATION.md).
