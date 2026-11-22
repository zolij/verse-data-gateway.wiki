# Getting Started

## Requirements

- Windows 11 x64.
- Star Citizen with its local gRPC telemetry service available.
- A trusted local network if you plan to use the phone/tablet MFD.

The application is distributed as a self-contained Windows installer; a
separate .NET runtime is not required. Current preview releases are unsigned
and may show a Windows publisher or SmartScreen warning. See the
[installation and update guide](https://github.com/zolij/sc-telemetry-gateway/blob/main/docs/INSTALLATION.md).

## Install and enable game telemetry

1. Download `Setup.exe` from [GitHub Releases](https://github.com/zolij/sc-telemetry-gateway/releases),
   install it for your Windows user, and launch the app.
2. In the Star Citizen console, configure and enable the local telemetry
   service:

   ```text
   grpc.client.server.port 50051
   grpc.client.server.external 0
   server.game.telemetry.enabled 1
   ```

3. In the gateway dashboard, open **Settings** and check the game port under
   **Game**.
4. Choose **Start collection** when you are ready. Collection is paused on
   every application launch and is never resumed automatically.

The gateway reads telemetry from the local game service. It does not issue game
actions or expose game-control RPCs.

## PC dashboard

![Windows desktop dashboard of Star Citizen Telemetry Gateway](https://raw.githubusercontent.com/wiki/zolij/sc-telemetry-gateway/assets/sample-desktop-dashboard.png)

This screenshot comes from a fresh Windows x64 build. It uses temporary
synthetic settings, with collection paused and no game telemetry connected.

## Use a phone or tablet MFD

1. In **Settings > Local MFD**, choose a network interface and port on a
   trusted network, select the fields under **MFD fields**, and enable local
   MFD access. No interface or fields are selected by default.
2. Apply settings, then start collection.
3. Open the dashboard's browser URL on a device on the same network. Create a
   pairing code, enter it and a device label in the browser, then approve the
   pending request on the PC.
4. Create an MFD profile and add the instruments you want.

The local MFD uses unencrypted HTTP and WebSocket traffic. Do not expose its
port to an untrusted network or forward it through your router. See
[Local MFD](https://github.com/zolij/sc-telemetry-gateway/wiki/Local-MFD) for profile and network details.

## Optional remote upload

Remote forwarding is independent of the MFD. Configure a WSS endpoint and API
key under **Settings > Remote upload**, choose fields under **Remote fields**,
apply settings, and start collection explicitly. You must provide a receiver
that implements the [protocol and acknowledgement contract](https://github.com/zolij/sc-telemetry-gateway/blob/main/docs/PROTOCOL.md).
The remote field selection does not change the MFD selection.
