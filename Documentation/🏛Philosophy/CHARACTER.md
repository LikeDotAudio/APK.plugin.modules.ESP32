# Character — DATA.ESP32

← [Wiki home](../README.md)

A catalogue of everything a small board could ever do, kept honest by a strict clerk that counts nothing by hand.

## What it cares about

**Write the reader first.** The crate header opens with it:

> "The reader for this repository's OcaBin manifests (Bare Metal rule 1: write the reader first)." (`SRC/src/lib.rs:1-2`)

**A live claim must name its publisher.** Of 110 modules, nine say `live`. The test comment says where the other side is held: "the firmware's `tools/check_bus_topics.py` holds the other side" (`SRC/src/lib.rs`).

**No hand-kept counts.** The layout rule, one JSON per folder, "replaced the hand-kept `EXPECTED_FILES` counts" (`SRC/ocabin/src/lib.rs`).

## Its voice

Short, physical descriptions with an emoji each:

> "🌀 Brushless drive with commutation and RPM telemetry — fans, blowers, spin rigs." (`SRC/GPIO/MOTORS/BLDC/BLDC.json`)

> "🖥️ Local truth at the rack, for the times nobody has a browser open." (`SRC/DISPLAY/DISPLAY.json`)

The interface line names real parts: `I²S RX, ES8388 / PCM1808`.

## Odd choices, and their scars

- **The shared reader lives inside one of its users.** `apkaudio-ocabin` sits in this repository because this tree is already copied into every image that builds the engine workspace, so no image needs a new `COPY` line.
- **The reader accepts any `bareMetal` family.** It reads the parse's serde tag and does not name variants. The comment explains: the contract grew `ESP32/{node}/identity/heartbeat` as its own family, and "a reader that named variants would refuse each new one — or fail to compile against an older SDK tag that lacks it" (`reader.rs:85-92`; fix `df4559e`).
- **`phase`, not `status`.** `status` already means bus liveness: "not `status`: that key is the bus liveness vocabulary" (`reader.rs:36`; fix `294f56f`).
- **A demo topic is excluded on purpose.** `mqtt_agent.py --demo` uses `BareMetal/ESP32_Beskar2d2`; a test holds that it does not bind to this tree.
