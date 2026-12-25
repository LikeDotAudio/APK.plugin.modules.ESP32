# DATA.ESP32 — manual

← [Wiki home](../README.md)

## Purpose

This repository describes what an ESP32 node can carry. It holds 124 manifest files: one for the node, 13 for the domains and 110 for the modules. It also holds `apkaudio-ocabin`, the reader that all DATA trees use. It is data. No container runs from it.

A manifest tells you the hardware interface, the bus topic and the telemetry table of one module.

## Before you start

- You need the APK.audio monorepo, or access to GitHub for the pinned dependencies.
- You need Rust to run the reader.

## Find a module

1. Open `SRC/`.
2. Open the domain folder.
3. Open the module folder.
4. Read the JSON file that has the name of the folder.

The picture shows the module count of each domain.

![Number of module manifests in each of the 13 domains](../📸Shots/domains.png)

## Find the modules that a node publishes

1. Look for `"phase": "live"` in a manifest.
2. Read `implemented_by`. It names the publisher.

Nine modules are live. Firmware 0.3.0 publishes them. The picture shows their names, topics and blocks.

![The nine live modules with their topics and blocks](../📸Shots/live-modules.png)

## Check the tree

1. Go to `PODS/POD.THICK/DISCOVERY.Engine/SRC`.
2. Run the tests:

```bash
cargo test -p apkaudio-plugin-modules-esp32 -p apkaudio-ocabin
```

3. Print the catalogue:

```bash
cargo run -q -p apkaudio-plugin-modules-esp32
```

## Add a module

1. Make a folder below the domain folder.
2. Add one JSON file with the same name as the folder.
3. Give it one `OcaBin` with `schema_version: 1` and `"phase": "planned"`.
4. Add an `Identity` block with `interface` and `topic`.
5. Run the tests.

CAUTION: Do not set `"phase": "live"` before a publisher exists.

## Troubleshooting

| Problem | Cause | Action |
|---|---|---|
| `key ... does not name the file` | The top key and the file name differ | Make them the same |
| `not a manifest` | A module folder holds another file | Remove the file |
| `topic ... is not under ...` | The topic is outside the node root | Start it with `APK.audio/System/BareMetal/ESP32/{node}` |
| `topic ... already used by` | Two manifests declare one topic | Change one topic |
| The test `a_node_announcement_binds_to_its_manifest` fails | The set of live modules changed | Change the test list and the firmware together |

## Limits

- A manifest describes a module. It does not make the module work.
- The firmware is in a different repository, `APK.firmware.ESP32_Beskar2d2`.
- `{node}` is a placeholder. The program that binds the manifest puts the node name in it.
