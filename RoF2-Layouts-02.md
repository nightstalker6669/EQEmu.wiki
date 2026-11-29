[Protocol home](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Protocol) · [Opcode index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcode-Index) · [Layout index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layout-Index) · [Serialized formats](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Wire-Formats)

## RoF2 patch layouts · AnnoyingZoneUnknown_Struct to BandolierItem_Struct_Old

Fields are shown in declaration order. Unknown fields retain their source names.

### AnnoyingZoneUnknown_Struct L4690

Struct · Source-defined layout · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4690-L4693)

- `+0` `uint32 entity_id;`
- `+4` `uint32 value;` — always 4

### Anonymous enum at L3268 L3268

Enum · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3268-L3282)

- `BazaarTrader_StartTraderMode = 1`
- `BazaarTrader_EndTraderMode = 2`
- `BazaarTrader_UpdatePrice = 3`
- `BazaarTrader_EndTransaction = 4`
- `BazaarSearchResults = 7`
- `BazaarWelcome = 9`
- `BazaarBuyItem = 10`
- `BazaarTrader_ShowItems = 11`
- `BazaarSearchDone = 12`
- `BazaarTrader_CustomerBrowsing = 13`
- `BazaarInspectItem = 18`
- `BazaarSearchDone2 = 19`
- `BazaarTrader_StartTraderMode2 = 22`

### Anonymous enum at L3284 L3284

Enum · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3284-L3289)

- `BazaarPriceChange_Fail = 0`
- `BazaarPriceChange_UpdatePrice = 1`
- `BazaarPriceChange_RemoveItem = 2`
- `BazaarPriceChange_AddItem = 3`

### Anonymous enum at L4489 L4489

Enum · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4489-L4494)

- `bandolierCreate = 0`
- `bandolierRemove`
- `bandolierSet`

### Anonymous enum at L936 L936

Enum · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L936-L942)

- `bandolierPrimary = 0`
- `bandolierSecondary`
- `bandolierRange`
- `bandolierAmmo`

### Anonymous struct at L1023 L1023

Struct · Source-defined layout · 64 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L1023-L1040)

- `+0` `uint32 raidAAMarkNPC;`
- `+4` `uint32 raidAANPCHealth;`
- `+8` `uint32 raidAADelegateMainAssist;`
- `+12` `uint32 raidAADelegateMarkNPC;`
- `+16` `uint32 raidAA4;`
- `+20` `uint32 raidAA5;`
- `+24` `uint32 raidAA6;`
- `+28` `uint32 raidAASpellAwareness;`
- `+32` `uint32 raidAAOffenseEnhancement;`
- `+36` `uint32 raidAAManaEnhancement;`
- `+40` `uint32 raidAAHealthEnhancement;`
- `+44` `uint32 raidAAHealthRegeneration;`
- `+48` `uint32 raidAAFindPathToPC;`
- `+52` `uint32 raidAAHealthOfTargetsTarget;`
- `+56` `uint32 raidAA14;`
- `+60` `uint32 raidAA15;`

### Anonymous struct at L1047 L1047

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L1047-L1050)

- `GroupLeadershipAA_Struct group;`
- `RaidLeadershipAA_Struct raid;`

### Anonymous struct at L1091 L1091

Struct · Source-defined layout · 440 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L1091-L1116)

- `+0` `Texture_Struct equip_helmet;` — Equipment: Helmet visual
- `+20` `Texture_Struct equip_chest;` — Equipment: Chest visual
- `+40` `Texture_Struct equip_arms;` — Equipment: Arms visual
- `+60` `Texture_Struct equip_bracers;` — Equipment: Wrist visual
- `+80` `Texture_Struct equip_hands;` — Equipment: Hands visual
- `+100` `Texture_Struct equip_legs;` — Equipment: Legs visual
- `+120` `Texture_Struct equip_feet;` — Equipment: Boots visual
- `+140` `Texture_Struct equip_primary;` — Equipment: Main visual
- `+160` `Texture_Struct equip_secondary;` — Equipment: Off visual
- `+180` `Texture_Struct equip_charm;` — Equipment: Non-visual
- `+200` `Texture_Struct equip_ear1;` — Equipment: Non-visual
- `+220` `Texture_Struct equip_ear2;` — Equipment: Non-visual
- `+240` `Texture_Struct equip_face;` — Equipment: Non-visual
- `+260` `Texture_Struct equip_neck;` — Equipment: Non-visual
- `+280` `Texture_Struct equip_shoulder;` — Equipment: Non-visual
- `+300` `Texture_Struct equip_bracer2;` — Equipment: Non-visual
- `+320` `Texture_Struct equip_range;` — Equipment: Non-visual
- `+340` `Texture_Struct equip_ring1;` — Equipment: Non-visual
- `+360` `Texture_Struct equip_ring2;` — Equipment: Non-visual
- `+380` `Texture_Struct equip_waist;` — Equipment: Non-visual
- `+400` `Texture_Struct equip_powersource;` — Equipment: Non-visual
- `+420` `Texture_Struct equip_ammo;` — Equipment: Non-visual

### Anonymous struct at L173 L173

Struct · Source-defined layout · 4 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L173-L178)

- `+0` `uint8 Blue;`
- `+1` `uint8 Green;`
- `+2` `uint8 Red;`
- `+3` `uint8 UseTint;` — if there's a tint this is FF

### Anonymous struct at L186 L186

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L186-L196)

- `Tint_Struct Head;`
- `Tint_Struct Chest;`
- `Tint_Struct Arms;`
- `Tint_Struct Wrist;`
- `Tint_Struct Hands;`
- `Tint_Struct Legs;`
- `Tint_Struct Feet;`
- `Tint_Struct Primary;`
- `Tint_Struct Secondary;`

### Anonymous struct at L493 L493

Struct · Source-defined layout · 180 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L493-L504)

- `+0` `Texture_Struct equip_helmet;` — Equiptment: Helmet visual
- `+20` `Texture_Struct equip_chest;` — Equiptment: Chest visual
- `+40` `Texture_Struct equip_arms;` — Equiptment: Arms visual
- `+60` `Texture_Struct equip_bracers;` — Equiptment: Wrist visual
- `+80` `Texture_Struct equip_hands;` — Equiptment: Hands visual
- `+100` `Texture_Struct equip_legs;` — Equiptment: Legs visual
- `+120` `Texture_Struct equip_feet;` — Equiptment: Boots visual
- `+140` `Texture_Struct equip_primary;` — Equiptment: Main visual
- `+160` `Texture_Struct equip_secondary;` — Equiptment: Off visual

### Anonymous struct at L999 L999

Struct · Source-defined layout · 64 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L999-L1016)

- `+0` `uint32 groupAAMarkNPC;`
- `+4` `uint32 groupAANPCHealth;`
- `+8` `uint32 groupAADelegateMainAssist;`
- `+12` `uint32 groupAADelegateMarkNPC;`
- `+16` `uint32 groupAA4;`
- `+20` `uint32 groupAA5;`
- `+24` `uint32 groupAAInspectBuffs;`
- `+28` `uint32 groupAA7;`
- `+32` `uint32 groupAASpellAwareness;`
- `+36` `uint32 groupAAOffenseEnhancement;`
- `+40` `uint32 groupAAManaEnhancement;`
- `+44` `uint32 groupAAHealthEnhancement;`
- `+48` `uint32 groupAAHealthRegeneration;`
- `+52` `uint32 groupAAFindPathToPC;`
- `+56` `uint32 groupAAHealthOfTargetsTarget;`
- `+60` `uint32 groupAA15;`

### ApplyPoison_Struct L4725

Struct · Source-defined layout · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4725-L4729)

Referenced by: [OP_ApplyPoison](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General-Later#op_applypoison)

- `+0` `TypelessInventorySlot_Struct inventorySlot;`
- `+8` `uint32 success;`

### ApproveWorld_Struct L3462

Struct · Source-defined layout · 544 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3462-L3466)

- `+0` `uint8 unknown544[544];`

### ApproveZone_Struct L3853

Struct · Source-defined layout · 72 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3853-L3857)

- `+0` `char name[64];`
- `+64` `uint32 zoneid;`
- `+68` `uint32 approve;`

### Arrow_Struct L4519

Struct · Source-defined layout · 116 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4519-L4544)

Referenced by: [OP_SomeItemPacketMaybe](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General-Later#op_someitempacketmaybe)

- `+0` `float src_y;`
- `+4` `float src_x;`
- `+8` `float src_z;`
- `+12` `uint8 unknown012[12];`
- `+24` `float velocity;` — 4 is normal, 20 is quite fast
- `+28` `float launch_angle;` — 0-450ish, not sure the units, 140ish is straight
- `+32` `float tilt;` — on the order of 125
- `+36` `uint8 unknown036[8];`
- `+44` `float arc;`
- `+48` `uint32 source_id;`
- `+52` `uint32 target_id;` — entity ID
- `+56` `uint32 item_id;`
- `+60` `uint32 unknown060;`
- `+64` `uint32 unknown064;`
- `+68` `uint8 unknown068;`
- `+69` `uint8 unknown069;`
- `+70` `uint8 unknown070;`
- `+71` `uint8 unknown071;`
- `+72` `uint8 unknown072;`
- `+73` `uint8 skill;`
- `+74` `uint8 item_type;`
- `+75` `uint8 unknown075[14];`
- `+89` `char model_name[27];`

### AugmentInfo_Struct L5062

Struct · Source-defined layout · 76 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L5062-L5068)

Referenced by: [OP_AugmentInfo](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General-Later#op_augmentinfo)

- `+0` `uint32 itemid;` — id of the solvent needed
- `+4` `uint32 window;` — window to display the information in
- `+8` `char augment_info[64];` — total packet length 76, all the rest were always 00
- `+72` `uint32 unknown072;`

### AugmentItem_Struct L2799

Struct · Source-defined layout · 40 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2799-L2808)

Referenced by: [OP_AugmentItem](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General-Later#op_augmentitem)

- `+0` `uint32 dest_inst_id;` — The unique serial number for the item instance that is being augmented
- `+4` `uint32 container_index;` — Seen 0
- `+8` `InventorySlot_Struct container_slot;` — Slot of the item being augmented
- `+20` `uint32 augment_index;` — Seen 0
- `+24` `InventorySlot_Struct augment_slot;` — Slot of the distiller to use (if one applies)
- `+36` `int32 augment_action;` — Guessed - 0 = augment, 1 = remove with distiller, 3 = delete aug

### AugSlotStruct L4886

Struct · Source-defined layout · 6 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4886-L4891)

- `+0` `uint32 type;`
- `+4` `uint8 visible;`
- `+5` `uint8 unknown;`

### AvailableTaskData1_Struct L4230

Struct · Source-defined layout · 16 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4230-L4235)

- `+0` `uint32 TaskID;`
- `+4` `uint32 unknown1;`
- `+8` `uint32 TimeLimit;`
- `+12` `uint32 unknown2;`

### AvailableTaskData2_Struct L4237

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4237-L4239)

- `uint32 unknown1,unknown2,unknown3,unknown4;`

### AvailableTaskHeader_Struct L4224

Struct · Source-defined layout · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4224-L4228)

- `+0` `uint32 TaskCount;`
- `+4` `uint32 unknown1;`
- `+8` `uint32 TaskGiver;`

### AvailableTaskTrailer_Struct L4241

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4241-L4245)

- `uint32 ItemCount;`
- `uint32 unknown1, unknown2;`
- `uint32 StartZone;`

### AvaliableTask_Struct L4200

Struct · Source-defined layout · Inactive example · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4200-L4217)

- `uint32 task_index;` — no idea, seen 0x1
- `uint32 task_master_id;` — entity ID
- `uint32 task_id;`
- `uint32 unknown012;`
- `uint32 activity_count;` — not sure, seen 2
- `char desc[1];` — variable length, 0 terminated
- `uint32 reward_platinum;` — not sure on these
- `uint32 reward_gold;`
- `uint32 reward_silver;`
- `uint32 reward_copper;`
- `char some_name[1];` — variable length, 0 terminated
- `uint8 unknown1;`
- `uint32 unknown2;` — 0xFFFFFFFF
- `uint32 unknown3;` — 0xFFFFFFFF
- `uint32 unknown4;` — seen 0x16
- `uint8 unknown5;`

### Bandolier_Struct L960

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L960-L964)

- `char Name[1];` — Variable Length
- `BandolierItem_Struct Items[profile::BANDOLIER_ITEM_COUNT];`

### Bandolier_Struct_Old L966

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L966-L970)

- `char Name[32];`
- `BandolierItem_Struct Items[profile::BANDOLIER_ITEM_COUNT];`

### BandolierCreate_Struct L4496

Struct · Source-defined layout · 40 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4496-L4503)

- `+0` `uint32 Action;` — 0 for create
- `+4` `uint8 Number;`
- `+5` `char Name[32];`
- `+37` `uint16 Unknown37;` — seen 0x93FD
- `+39` `uint8 Unknown39;`

### BandolierDelete_Struct L4505

Struct · Source-defined layout · 40 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4505-L4510)

- `+0` `uint32 Action;`
- `+4` `uint8 Number;`
- `+5` `uint8 Unknown05[35];`

### BandolierItem_Struct L944

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L944-L949)

- `char Name[1];` — Variable Length
- `uint32 ID;`
- `uint32 Icon;`

### BandolierItem_Struct_Old L952

Struct · Source-defined layout · 72 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L952-L957)

- `+0` `uint32 ID;`
- `+4` `uint32 Icon;`
- `+8` `char Name[64];`
