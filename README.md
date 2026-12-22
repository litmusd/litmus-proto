# litmus-proto

Shared Protobuf schemas for the **Litmus** multi-agent stack (`litmus-mods`, `litmus-engine`, and future services).

## Layout

```text
litmus-proto/
└── litmus/
    ├── engine/v1/engine.proto  # Go controller ↔ Rust engine
    └── server/
        └── v1/
            └── server.proto
```

## Controller protocol

`litmus/engine/v1/engine.proto` is independent of the Minecraft protocol. Send a nonzero-ID `authenticate` request first, then correlate replies by ID. Zero-ID events are live notifications only, not a journal. Get a bot's `Target` before issuing a command. A successful start means admission, not completion; observe events or the bot's latest result. Coordinates for `move_to` are integer feet cells, not the supporting blocks.

## Usage

`litmus-proto` is mounted as a Git submodule at `proto/` in both `mods` (`litmus-mods`) and `litmus-engine`:

```bash
git submodule update --init
```

For local cross-repo iteration against a single shared checkout, you can also clone this repository as a sibling directory next to `mods` and `litmus-engine` and override the path via `LITMUS_PROTO_DIR` (or `-PlitmusProtoDir=...` in Gradle):

```text
litmus/
├── litmus-proto/
├── litmus-engine/
└── mods/
```
