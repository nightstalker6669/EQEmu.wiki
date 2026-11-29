[Protocol home](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Protocol) · [Opcode index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcode-Index) · [Layout index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layout-Index) · [Serialized formats](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Wire-Formats)

## Serialized payloads and layout caveats

A packet can have several payload shapes under one opcode. Fixed headers may be followed by counted rows, strings, or action-dependent tails. A packed C++ declaration gives an in-memory layout under the declared packing. Array placeholders, dynamic containers and serializer-specific encodings can change the packet’s length. The index gives a size only when the declaration is statically asserted or uses conservatively countable fixed-width packed fields.

**Translator workflow.** The RoF2 strategy identifies the patch, loads its opcode map and registers translation hooks. Encode means server representation to client wire form. Decode means client wire form to server representation. A direct translator can name both an internal and a RoF2 type. A forwarded or serialized packet can require reading another routine or a field-by-field writer. Shared types are shown for comparison.

[RoF2 translator](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp) · [Translation registrations](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h) · [RoF2 packet declarations](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h) · [Shared packet declarations](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h)

### Housing

[Serializer / parser](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/housing/plot_find_wire.h) · [Protocol evidence](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/extensions/rof2/housing/protocol/housing-wire-reference.json)

### Fellowships

[Serializer / parser](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/fellowship/rof2_wire.h) · [Protocol evidence](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/extensions/rof2/fellowship/protocol/recovered-layouts.json)

### Mercenaries

[Serializer / parser](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/mercenary/rof2_wire.h) · [Protocol evidence](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/mercenary/PROTOCOL.md)

### Spirit Shrouds

[Serializer / parser](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/shroud/wire.h) · [Protocol evidence](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/extensions/rof2/spirit-shrouds/protocol/opcodes.json)

### Guild banners

[Serializer / parser](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/guild_banner_wire.h)

### Monster missions

[Serializer / parser](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/rof2_monster_task_wire.h)

### Additional feature layouts

- [common/fellowship/rof2_wire.h](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/fellowship/rof2_wire.h) · [RoF2-Feature-Layouts-01](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-01)
- [common/fungal_item_operation_wire.h](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/fungal_item_operation_wire.h) · [RoF2-Feature-Layouts-01](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-01)
- [common/guild_banner_wire.h](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/guild_banner_wire.h) · [RoF2-Feature-Layouts-01](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-01)
- [common/housing/escrow_wire.h](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/housing/escrow_wire.h) · [RoF2-Feature-Layouts-01](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-01)
- [common/housing/estate_wire.h](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/housing/estate_wire.h) · [RoF2-Feature-Layouts-01](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-01)
- [common/housing/guild_trophy_wire.h](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/housing/guild_trophy_wire.h) · [RoF2-Feature-Layouts-01](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-01)
- [common/housing/interaction_wire.h](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/housing/interaction_wire.h) · [RoF2-Feature-Layouts-01](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-01)
- [common/housing/item_list_wire.h](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/housing/item_list_wire.h) · [RoF2-Feature-Layouts-01](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-01)
- [common/housing/item_wire.h](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/housing/item_wire.h) · [RoF2-Feature-Layouts-01](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-01), [RoF2-Feature-Layouts-02](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-02)
- [common/housing/layout_wire.h](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/housing/layout_wire.h) · [RoF2-Feature-Layouts-02](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-02)
- [common/housing/neighborhood_wire.h](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/housing/neighborhood_wire.h) · [RoF2-Feature-Layouts-02](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-02)
- [common/housing/ownership_transfer_wire.h](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/housing/ownership_transfer_wire.h) · [RoF2-Feature-Layouts-02](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-02)
- [common/housing/permission_wire.h](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/housing/permission_wire.h) · [RoF2-Feature-Layouts-02](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-02)
- [common/housing/placement_wire.h](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/housing/placement_wire.h) · [RoF2-Feature-Layouts-02](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-02)
- [common/housing/plot_find_wire.h](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/housing/plot_find_wire.h) · [RoF2-Feature-Layouts-02](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-02)
- [common/housing/region_wire.h](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/housing/region_wire.h) · [RoF2-Feature-Layouts-02](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-02)
- [common/housing/sale_wire.h](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/housing/sale_wire.h) · [RoF2-Feature-Layouts-02](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-02)
- [common/housing/transfer_consent_wire.h](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/housing/transfer_consent_wire.h)
- [common/housing/trophy_anchor_wire.h](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/housing/trophy_anchor_wire.h) · [RoF2-Feature-Layouts-02](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-02)
- [common/housing/upkeep_refresh_wire.h](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/housing/upkeep_refresh_wire.h)
- [common/mercenary/rof2_wire.h](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/mercenary/rof2_wire.h) · [RoF2-Feature-Layouts-02](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-02)
- [common/reward_selection_wire_identity.h](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/reward_selection_wire_identity.h)
- [common/rof2_monster_task_wire.h](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/rof2_monster_task_wire.h) · [RoF2-Feature-Layouts-02](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-02)
- [common/shroud/wire.h](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/shroud/wire.h) · [RoF2-Feature-Layouts-02](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-02), [RoF2-Feature-Layouts-03](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-03)
