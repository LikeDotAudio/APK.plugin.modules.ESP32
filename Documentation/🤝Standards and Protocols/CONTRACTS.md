# Contracts — DATA.ESP32

Every entry, one by one: [Manifest tables](COMMAND-TABLES.md).

← [Wiki home](../README.md)

## Manifest file format (schema version 1)

Kept by `SRC/ocabin/src/reader.rs`.

| Rule | Line |
|---|---|
| One top-level key; `type` is `OcaBin` | `111-125` |
| The key names the file. Space, `-`, `.`, `:` fold to `_`; case ignored | `56-63`, `119-122` |
| `schema_version` is `1` | `10`, `126-129` |
| `phase` is `planned` or `live`; `live` needs a non-empty `implemented_by` | `130-136` |
| `blocks.Identity.fields.topic.lbl` is under `APK.audio/System/BareMetal/<target>/<placeholder>` and parses as a `bareMetal` topic of that target | `83-108`, `137-143` |
| Every widget `topic` is under the module topic and in the contract | `144-156` |
| One manifest at the root, one per folder named after the folder, no stray files | `171-193` |
| No two manifests share a topic | `197-207` |

Optional keys the manifests carry: `implements` (a source file), `description.En`, `behavior.overflow_ns`. Blocks: `Identity`, and `Control` and/or `Telemetry`. Widgets: `_Label`, `_ValueBox`, `_SmartToggle`, `_GuiActuator`, with AES70 class names in `AES70`.

## The build step

`build::compile_manifests()` (`SRC/ocabin/src/build.rs`) reads `CARGO_MANIFEST_DIR`, writes `$OUT_DIR/manifests.rs` with three statics: `MANIFESTS`, `FOLDERS`, `STRAYS`. It skips dot entries, `target`, `src` and any folder with its own `Cargo.toml`.

## Rust library `apkaudio-ocabin` 2.0.0

| Item | Kept at |
|---|---|
| `SCHEMA_VERSION` | `reader.rs:10` |
| `enum Phase { Planned, Live }` | `reader.rs:13-19` |
| `struct Module` (`path`, `key`, `interface`, `topic`, `blocks`, `widget_topics`, `phase`, `implemented_by`) | `reader.rs:22-40` |
| `struct Tree` (`target`, `placeholder`, `manifests`, `folders`, `strays`) | `reader.rs:46-54` |
| `topic_root()`, `in_contract()`, `read_one()`, `check_layout()`, `read()`, `bind()` | `reader.rs:77-226` |
| feature `reader` (default); a build script uses `default-features = false` | `SRC/ocabin/Cargo.toml` |

`bind(modules, topic)` returns the module whose topic is the longest prefix of a concrete topic.

## Rust library `apkaudio-plugin-modules-esp32` 2.0.0

`TARGET` = `"ESP32"`, `NODE_PLACEHOLDER` = `"{node}"`, `TREE`, `topic_root()`, `read()` (`SRC/src/lib.rs`).

## Command line

`cargo run` prints `path  phase  topic  interface` per manifest; exit 1 on a broken one (`SRC/src/main.rs`).

## MQTT topics

Root `APK.audio/System/BareMetal/ESP32/{node}`. Live topics, published by firmware 0.3.0 (`LikeDotAudio/APK.firmware.ESP32_Beskar2d2`, `lib/beskar_core/src/bus_topics.h`):

`identity/heartbeat`, `gpio/sensors/proximity`, `gpio/sensors/accelerometer`, `gpio/sensors/hall`, `gpio/sensors/voltage_current`, `gpio/motors/bldc` (with `/enable` and `/command`), `time/uptime`, `network/wifi_station`, `diagnostics/heap_and_task_monitor`.

The test `a_node_announcement_binds_to_its_manifest` (`SRC/src/lib.rs`) holds that exactly these nine are live. The firmware tool `APK_PARITY=1 tools/check_bus_topics.py <DATA.ESP32/SRC>` holds the other side.

The `mqtt_agent.py --demo` device under `APK.audio/System/BareMetal/ESP32_Beskar2d2` is a different target. No manifest binds to it (`SRC/src/lib.rs:64`).

The build script reads `CARGO_MANIFEST_DIR` and `OUT_DIR` (`SRC/ocabin/src/build.rs:64-73`).

## Dependencies and standards

`apkaudio-contracts` tag `sdk-v2.5` (topic grammar, `SRC/ocabin/Cargo.toml`). AES70 class names. Release tags of this repository (`esp32-v*`) are what `DATA.NETWORK`, `DATA.NTP` and `DATA.PI` depend on.

## Names in the source that are not contracts

The source holds these names. Each one is not a contract, for the reason given.

| Name | File and line | Why |
|---|---|---|
| `APK.audio/Gui/Chat/Message` | `SRC/ocabin/src/reader.rs:292` | test value: a topic that the unit test expects `in_contract` to refuse |
| `APK.audio/System/BareMetal/ESP32_Beskar2d2/telemetry` | `SRC/src/lib.rs:64` | test value: the `mqtt_agent.py --demo` device, which the unit test expects no manifest to bind |

## Widget kinds and fields in the manifests

The 124 manifests use four widgets more than `_Label` and `_ValueBox`: `_SmartToggle`, `_GuiActuator`, `_SmartKnob` (the `setpoint` field) and `_SmartMeter` (the `level` field). Control field sets: `enable`, `invoke` (with an optional `setpoint` or `level`), or `level` alone. Every `Telemetry` table has the headers `node`, `key`, `value`, `unit`, `quality`, `last_seen`. Topics of control widgets are the module topic plus `/enable` or `/command` (for example `SRC/AUDIO/AUDIO.json:61`, `:101`). Toggle options are `ON` and `OFF`.

## Audit coverage

Read for this audit (comment-only and blank lines and test modules skipped): `README.md`, `SRC/Cargo.toml`, `SRC/build.rs`, `SRC/src/{lib,main}.rs`, `SRC/ocabin/Cargo.toml`, `SRC/ocabin/src/{lib,build,reader}.rs`, and as samples `SRC/ESP32.json`, `SRC/AUDIO/AUDIO.json`, `SRC/OTA/HTTP OTA/HTTP OTA.json`, `SRC/IDENTITY/Heartbeat/Heartbeat.json`. A script read all 124 manifests for keys, widget types, headers, phases and live topics.

Not read line by line: the other 120 manifest JSON files (bulk data). Also not read: lock files and test modules.
