# Proposal

## Why

The PlayerInfo Thunder plugin has no OpenSpec capability spec, so its externally observable behavior (codec/resolution/audio queries, Dolby output, lifecycle, build/config) is only documented in code and generated API docs. A baseline spec gives a durable contract for future changes.

## What Changes

- Add a single `playerinfo` capability spec describing the existing plugin behavior; no code changes.
- Cover plugin lifecycle and failure handling, JSON-RPC player properties, the legacy HTTP GET endpoint, Dolby output properties and notification, build-variant behavior (GStreamer vs DeviceSettings), L2-test-only methods, and build/configuration options.

## Capabilities

### New Capabilities
- `playerinfo`: Thunder PlayerInfo plugin (callsign `org.rdk.PlayerInfo`) exposing audio/video codec support, playback resolution, audio equivalence, and Dolby output controls, across the GStreamer and DeviceSettings platform implementations.

### Modified Capabilities

## Impact

- Documentation only: adds `openspec/specs/playerinfo/spec.md` after sync.
- No change to `plugin/` sources, APIs, or dependencies.
