# Privacy and Safety

The application reads Star Citizen telemetry from its local gRPC service.
Collection starts only after the user selects **Start collection**. The app
does not control the game and does not write telemetry values to disk.

Each destination has an independent field selection. Local MFD access and
remote upload are disabled until configured and enabled; neither selects
fields automatically. Review selected fields before sharing them.

## Local MFD

The phone/tablet MFD uses unencrypted HTTP and WebSocket traffic on a selected
LAN interface. Network clients may observe or modify pairing codes, credentials,
and telemetry. Use only a trusted network, configure Windows Firewall, and do
not forward the MFD port through your router.

In the unreleased `feature/mfd-qr-pairing-permissions` branch, possession of
an unexpired one-use pairing code immediately authorizes a display. The browser
keeps its token and a generated browser identifier in local storage; the PC
stores approved-device records and token hashes under
`%LOCALAPPDATA%\StarCitizenTelemetryGateway`. Permissions persist until
revoked in the dashboard. Neither the code nor the token makes LAN traffic
confidential.

## Remote upload

Remote upload uses a user-configured WSS receiver and API key. Only selected
fields are sent, but once a receiver accepts data its operator controls access
and retention. The receiver URL, API key, and game telemetry are not sent to
the application's usage-statistics service or the GitHub update check.

The API key is protected with Windows DPAPI for the current user. Settings and
the encrypted key are stored under
`%LOCALAPPDATA%\StarCitizenTelemetryGateway`; do not share these files.

## Application usage statistics

On first launch of a version supporting this feature, the app shows a separate
notice. The default choice is enabled; choose **No** or turn off **Send
application usage statistics** under **Settings > Privacy** to stop reports.
This feature is separate from game telemetry and does not start collection.

When enabled, reports contain a random installation ID, app version, and
whether the user-started collection process is running. They do not contain
game telemetry, player names, receiver addresses, API keys, or hardware IDs.
The ID is pseudonymous, not anonymous. Cloudflare sees normal network metadata,
including the IP address. See [Usage statistics](https://github.com/zolij/sc-telemetry-gateway/blob/main/docs/USAGE-STATISTICS.md)
for processing, retention, and limitations.

## Updates

Installed copies can check public GitHub Releases. Checks send normal request
metadata such as the IP address and User-Agent, not telemetry values or the
receiver URL/API key. Automatic checks only notify; downloading and installation
each require confirmation. Unsigned preview updates require an explicit opt-in.
See the [installation and update guide](https://github.com/zolij/sc-telemetry-gateway/blob/main/docs/INSTALLATION.md).
