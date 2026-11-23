# Getting Started

## Requirements

- Windows 11 x64.
- Star Citizen PTU only; LIVE is unsupported. The PTU installation checked on
  Nov 22, 2026 reports build `5.0.202.10025` (changelist `13248297`; manifest
  dated Nov 20, 2026). The gateway's telemetry mapping was recovered from PTU
  `5.0.202.205` (changelist `13238477`), so compatibility with other builds is
  not guaranteed.
- A trusted local network if you plan to use the phone/tablet MFD.

The application is distributed as a self-contained Windows installer; a
separate .NET runtime is not required. Current preview releases are unsigned
and may show a Windows publisher or SmartScreen warning. See the
[installation and update guide](https://github.com/zolij/verse-data-gateway/blob/main/docs/INSTALLATION.md).

If you installed an earlier version under the previous project name, uninstall
it and install Verse Data Gateway manually. Previous settings, keys, profiles,
and device permissions are not imported automatically.

## Install and enable game telemetry

1. Download `Setup.exe` from [GitHub Releases](https://github.com/zolij/verse-data-gateway/releases),
   install it for your Windows user, and launch the app.
2. Configure the local telemetry service persistently in `user.cfg`. For the
   supported PTU build, create or edit the file in the build folder's root,
   usually `...\Roberts Space Industries\StarCitizen\PTU\user.cfg` (not inside
   the `USER` subfolder). Keep any existing settings and add one assignment
   per line:

   ```text
   grpc.client.server.port = 29420
   grpc.client.server.external = 0
   server.game.telemetry.enabled = 1
   ```

   These settings do the following:

   - `grpc.client.server.port` chooses the local gRPC telemetry port. The
     gateway's **Settings > Game > Game port** must match it. The gateway
     defaults to `29420`, which is used in this example. Saved port settings
     are preserved on upgrade, so check the gateway setting and `user.cfg`
     together.
   - `grpc.client.server.external = 0` keeps the game service from accepting
     external network connections. The gateway connects to `127.0.0.1` on the
     same PC, so leave this set to `0`.
   - `server.game.telemetry.enabled = 1` enables the game's telemetry stream.
     Set it to `0` to disable that stream.

   Save the file and restart Star Citizen so it reads the settings at launch.
   Entering the same commands in the in-game console is useful for a quick
   current-session test; `user.cfg` is the recommended persistent setup.
3. In the gateway dashboard, check that **Settings > Game > Game port** matches
   the configured port.
4. Choose **Start collection** when you are ready. Collection is paused on
   every application launch and is never resumed automatically.

The gateway reads telemetry from the local game service. It does not issue game
actions or expose game-control RPCs.

## PC dashboard

![Windows desktop dashboard of Verse Data Gateway](https://raw.githubusercontent.com/wiki/zolij/verse-data-gateway/assets/sample-desktop-dashboard.png)

This screenshot shows the earlier PC-approval pairing interface. It uses
temporary synthetic settings, with collection paused and no game telemetry
connected; the unreleased QR-pairing dashboard differs.

## Use a phone or tablet MFD

> These pairing instructions describe the unreleased
> `feature/mfd-qr-pairing-permissions` branch. Earlier releases require a
> separate PC approval and pairings do not survive a gateway restart. In those
> releases, open the PC dashboard's browser URL, create a pairing code on the
> PC, enter the code and a device label in the browser, then approve the
> pending request on the PC.

1. In **Settings > Local MFD**, choose a network interface and port on a
   trusted network, select the fields under **MFD fields**, and enable local
   MFD access. The default MFD port is `29421`. No interface or fields are
   selected by default.
2. Apply settings, then start collection.
3. Create a pairing code in the PC dashboard. On a device on the same network,
   scan the displayed QR code, or open the dashboard's browser URL and enter
   the code manually. Either method authorizes the display immediately.
4. Create an MFD profile and add the instruments you want.

The local MFD uses unencrypted HTTP and WebSocket traffic. Do not expose its
port to an untrusted network or forward it through your router. See
[Local MFD](https://github.com/zolij/verse-data-gateway/wiki/Local-MFD) for profile and network details.

## Optional remote upload

Remote forwarding is independent of the MFD. Configure a WSS endpoint and API
key under **Settings > Remote upload**, choose fields under **Remote fields**,
apply settings, and start collection explicitly. You must provide a receiver
that implements the [protocol and acknowledgement contract](https://github.com/zolij/verse-data-gateway/blob/main/docs/PROTOCOL.md).
The remote field selection does not change the MFD selection.
