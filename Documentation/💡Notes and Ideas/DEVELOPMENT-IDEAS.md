# Design ideas and directions — DATA.ESP32

← [Wiki home](../README.md)

Ideas that the code, its comments and its history show. Roadmap items live only in the root `Documentation/🛣Roadmap/roadmap.htm`.

- **The whole board as a catalogue.** 110 modules in 13 domains are declared, 9 are published. The planned ones are a map: what a node can carry, with the interface and topic already chosen, so firmware only has to fill them.
- **Panels bind without a lookup table.** Every module names its own topic, and `bind()` finds the owner of any concrete topic by longest prefix.
- **One reader, four trees.** A rule is changed once, then released as an `esp32-v*` tag that the sibling trees pin (ROAD-3452, ROAD-3535, ROAD-3731 record the re-releases).
- **Standalone and engine member.** The crate has no workspace key and no `../` path; the engine adopts it through `members/DATA.ESP32` and a `[patch]`.
- **Firmware parity checked from both sides.** The nine live names are spelled in this test and in the firmware's `BUS_MODULE_*`.
