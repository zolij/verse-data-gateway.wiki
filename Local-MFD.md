# Local Phone/Tablet MFD

The gateway serves a browser-based, customizable MFD over a local network. It
has no built-in layouts: each browser can choose its active profile and page,
while profiles are stored on the PC and shared with approved displays.

> **Game compatibility: PTU only; LIVE is unsupported.** The PTU installation
> checked on Nov 22, 2026 reports build `5.0.202.10025` (changelist
> `13248297`). The gateway's telemetry mapping was recovered from PTU
> `5.0.202.205` (changelist `13238477`), so compatibility with other builds is
> not guaranteed.

## Enable and pair

1. In **Settings > Local MFD**, select a network interface and port, select
   fields under **MFD fields**, and enable local MFD access.
2. Apply settings and explicitly start collection.
3. Open the displayed browser URL from a device on the same trusted network.
4. Create a pairing code in the browser, enter a device label, and approve the
   pending request in the PC dashboard.

Pairing codes are single-use and expire after two minutes. Approved devices
can be revoked from the dashboard. Pairing credentials are kept in running
service memory and browser session storage; devices must pair again after the
gateway restarts. The gateway supports up to eight active approved browser
sessions.

Local MFD traffic is unencrypted HTTP and WebSocket. The browser connection,
pairing codes, credentials, and telemetry can be observed or modified by
clients on the network. Use only a trusted network, configure Windows Firewall
yourself, and do not forward the port on your router. No TLS, login page, CDN,
analytics service, or runtime asset download is used for this local interface.

## Example display

![Custom flight deck displaying sample speed, shield, hydrogen, and hull values](https://raw.githubusercontent.com/wiki/zolij/sc-telemetry-gateway/assets/sample-flight-deck.png)

This is the actual MFD interface rendered with synthetic example values in a
local browser preview. It is not a live game capture; the displayed **LIVE**
indicator reflects only the mocked preview connection.

## Create and edit layouts

Create a profile and add pages. In **Edit**, search the shared-field library
and add:

- **Value** tiles for scalar fields.
- **Status** tiles with exact raw-value labels and a fixed color palette.
- **List** tiles for repeated fields.

![MFD profile editor with a sample layout and shared-field library](https://raw.githubusercontent.com/wiki/zolij/sc-telemetry-gateway/assets/sample-profile-editor.png)

This editor screenshot also uses synthetic values and fields. Changes shown in
the editor are a draft until **Save to PC**.

Configure labels, decimal precision, and normal, wide, or large tile sizes.
Rearrange tiles using their move handles, arrow keys, or the Left/Right
buttons. There are no graphs, arbitrary formulas, or game controls.

Changes remain a draft until **Save to PC**; **Cancel** discards the draft.
Every approved display can edit or delete shared profiles. If another display
saves a profile first, the outdated draft is retained rather than overwriting
the newer saved version. Reload the saved profile or save the draft as a new
profile.

Profiles can be duplicated, exported, and imported. Imports create new
profiles and never enable telemetry fields. Limits are 32 profiles, 16 pages
per profile, 64 tiles per page, 512 KiB per profile/import, and 16 MiB for the
complete profile store.

## Values and formats

Missing numeric protobuf values are shown as **Unknown**, not zero. Proto3 may
omit genuine zeros as well, so those can also appear unknown. Boolean defaults
remain false; empty text is shown as **Empty**. Disconnected, stale, and
last-known values are visibly marked.

**Automatic** value formatting uses known ratio or current/max mappings for
some fields. Other fields remain raw. Quantum fuel's 0–100 interpretation has
not been verified in the sampled game stream. A current/max gauge requires
both fields to be enabled and received with matching timestamps and connection
state; missing or invalid maxima are shown as unavailable. Formatting changes
only display values and never changes the gateway's field allowlist.

## Focus and event-driven pages

On a saved profile, **Focus Mode** hides editing and management controls.
Multi-page profiles retain their page switcher. Fullscreen depends on browser
support; on iPhone/iPad, adding the page to the Home Screen and launching it
there can provide a standalone display. Exit Focus, Escape, or the browser's
fullscreen exit returns to the normal view.

In the profile editor, assign known game events to pages with **Auto-switch to
this page**. Enable `events.events.type` in PC MFD settings and restart
collection for event data. Events assigned to a page are unique within that
profile. Only new events switch pages; events received while editing or
disconnected are not replayed later. See the
[protocol guide](https://github.com/zolij/sc-telemetry-gateway/blob/main/docs/PROTOCOL.md#custom-mfd-profiles) for the API and
profile rules.
