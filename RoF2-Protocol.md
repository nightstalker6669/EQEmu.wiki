[Protocol home](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Protocol) · [Opcode index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcode-Index) · [Layout index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layout-Index) · [Serialized formats](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Wire-Formats)

## May 10, 2013 RoF2 protocol reference

This reference describes the public EQEmu implementation shipped in [r47](https://github.com/nightstalker6669/EQEmu/releases/tag/rof2-ci-r47-a1-d7ac36f9b3a6), pinned to `d7ac36f9b3a63a107e105f2a0399a49dcba69b29`. Use the opcode index to search by name or hex and the layout index to search by type.

- [Opcode index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcode-Index) covers **759 mapping rows**, including **651 nonzero assignments** and **108 zero placeholders**. **3 nonzero values** appear under more than one name.
- [Layout index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layout-Index) covers **480 RoF2 declarations**, **611 shared header declarations**, and **62 declarations in dedicated feature wire headers**. Counts include nested records, enums and marked inactive examples.
- [Serialized formats and layout caveats](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Wire-Formats) links feature protocol evidence, serializer code and shared layouts.

### Browse by packet family

- [World login and character select](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-World)
- [Zone entry and startup](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Zone-Entry)
- [Achievements, guild and GM](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Achievements-Guild-GM)
- [General gameplay and system messages](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General)
- [More gameplay and system messages](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General-Later)
- [Expeditions and mercenaries](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Expeditions-Mercenaries)
- [Loot, items, trade and merchants](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce)
- [Tribute, adventures, groups and raids](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Groups-Adventures)
- [Commands, tasks, titles and mail](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Tasks-Social)
- [Legacy, petitions, login and raw messages](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Legacy-Login)
- [Housing and trophies](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Housing)
- [Fellowships, mercenary management and shrouds](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Fellowship-Shrouds)

### Reading the evidence

A nonzero assignment is a mapping. A zero row supplies no usable opcode. Shared values can have different meanings by direction, session phase or payload. A translator or handler link shows a code path, with no gameplay acceptance implied. Where direction or layout has no established evidence, the entry leaves it undetermined. Shared emulator names and structs can apply to multiple clients.

[Reproduce this inventory](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Protocol-Inventory-Method) · [Canonical map](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf) · [Server opcode names](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h) · [Canonical RoF2 layouts](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h)
