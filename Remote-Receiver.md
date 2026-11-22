# Remote Receiver

Remote upload is optional and separate from the local MFD. The gateway sends
only explicitly selected telemetry to a receiver that you operate. No receiver
is included with the application.

> **Game compatibility: PTU only; LIVE is unsupported.** The PTU installation
> checked on Nov 22, 2026 reports build `5.0.202.10025` (changelist
> `13248297`). The gateway's telemetry mapping was recovered from PTU
> `5.0.202.205` (changelist `13238477`), so compatibility with other builds is
> not guaranteed.

## Configure

In **Settings > Remote upload**, enable remote upload and enter a full `wss://`
URL and API key. Choose the upload fields separately under **Remote fields**,
apply settings, and start collection explicitly. The destination does not
start automatically. The configurable batch interval is 1–300 seconds and
defaults to five seconds.

The client sends selected snapshots, statistics over samples in each window,
and buffered game events. The receiver must authenticate the WebSocket
upgrade using `Authorization: Bearer <api-key>`, accept the
[`telemetry.batch` protocol](https://github.com/zolij/sc-telemetry-gateway/blob/main/docs/PROTOCOL.md), persist or queue the whole
batch according to its contract, and send a matching acknowledgement.

The client retries eligible network and server failures. Replayed batches keep
the same batch ID and exact serialized payload, so the receiver must deduplicate
atomically by API principal and batch ID. An acknowledgement means accepted,
not exactly-once delivery or completed downstream processing.

## Delivery limits

The bounded in-memory queue holds at most 60 batches or 10 MiB, including the
in-flight batch. Each batch is limited to 1 MiB and events are capped at 1,024
per aggregation window. Overflow, oversized batches, exit, pause, or settings
changes can discard unsent data. The dashboard reports drops during a run;
the queue is not persisted to disk.

Permanent receiver or protocol errors are visible in collection status. When
the MFD is also enabled, remote delivery can stop while local MFD collection
continues. API keys are protected using Windows DPAPI for the current user.

## Build or deploy a receiver

Implement the protocol directly or use a WebSocket-capable reverse proxy. The
receiver's WSS endpoint and authentication policy are yours to operate; the
gateway does not require Cloudflare. See the
[protocol specification](https://github.com/zolij/sc-telemetry-gateway/blob/main/docs/PROTOCOL.md),
[JSON Schema](https://github.com/zolij/sc-telemetry-gateway/blob/main/docs/telemetry.schema.json), and
[deployment guide](https://github.com/zolij/sc-telemetry-gateway/blob/main/docs/DEPLOYMENT.md).

Forwarding telemetry is a separate privacy decision. The receiver operator
controls data access and retention after receipt.
