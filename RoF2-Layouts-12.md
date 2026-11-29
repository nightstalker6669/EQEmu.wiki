[Protocol home](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Protocol) · [Opcode index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcode-Index) · [Layout index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layout-Index) · [Serialized formats](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Wire-Formats)

## RoF2 patch layouts · PotionBelt_Struct_Old to SayLinkBodyFrame_Struct

Fields are shown in declaration order. Unknown fields retain their source names.

### PotionBelt_Struct_Old L992

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L992-L995)

- `PotionBeltItem_Struct_Old Items[profile::POTION_BELT_SIZE];`

### PotionBeltItem_Struct L972

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L972-L977)

- `char Name[1];` — Variable Length
- `uint32 ID;`
- `uint32 Icon;`

### PotionBeltItem_Struct_Old L980

Struct · Source-defined layout · 72 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L980-L985)

- `+0` `uint32 ID;`
- `+4` `uint32 Icon;`
- `+8` `char Name[64];`

### ProcEffectStruct L4968

Struct · Source-defined layout · 30 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4968-L4981)

- `+0` `int32 effect;`
- `+4` `uint8 level2;`
- `+5` `uint32 type;`
- `+9` `uint8 level;`
- `+10` `uint32 unknown1;` — poison?
- `+14` `uint32 unknown2;`
- `+18` `uint32 unknown3;`
- `+22` `uint32 unknown4;`
- `+26` `uint32 procrate;`

### RaidAdd_Struct L4427

Struct · Source-defined layout · 136 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4427-L4435)

- `+0` `uint32 action;`
- `+4` `char player_name[64];` — should both be the player's name
- `+68` `char leader_name[64];`
- `+132` `uint8 _class;`
- `+133` `uint8 level;`
- `+134` `uint8 has_group;`
- `+135` `uint8 unknown135;` — seems to be 0x42 or 0

### RaidAddMember_Struct L4399

Struct · Source-defined layout · 148 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4399-L4405)

Referenced by: [OP_RaidUpdate](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Groups-Adventures#op_raidupdate)

- `+0` `RaidGeneral_Struct raidGen;` — param = (group num-1); 0xFFFFFFFF = no group
- `+140` `uint8 _class;`
- `+141` `uint8 level;`
- `+142` `uint8 isGroupLeader;`
- `+143` `uint8 flags[5];` — no idea if these are needed...

### RaidCreate_Struct L4437

Struct · Source-defined layout · 72 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4437-L4441)

- `+0` `uint32 action;`
- `+4` `char leader_name[64];`
- `+68` `uint32 leader_id;`

### RaidDetails_Struct L4455

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4455-L4462)

- `uint32 action;` — =6,20
- `char leader_name[64];`
- `uint32 unknown68[4];`
- `LeadershipAA_Struct abilities;` — ranks in backwards byte order
- `uint8 unknown128[142];`
- `uint32 leader_id;`

### RaidGeneral_Struct L4391

Struct · Source-defined layout · 140 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4391-L4397)

Referenced by: [OP_RaidInvite](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Groups-Adventures#op_raidinvite), [OP_RaidJoin](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Groups-Adventures#op_raidjoin), [OP_RaidUpdate](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Groups-Adventures#op_raidupdate)

- `+0` `uint32 action;`
- `+4` `char player_name[64];`
- `+68` `uint32 unknown68;`
- `+72` `char leader_name[64];`
- `+136` `uint32 parameter;`

### RaidLeadershipAA_Struct L1021

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L1021-L1043)

- [RaidLeadershipAA_Struct anonymous union at L1022](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-12#raidleadershipaa_struct-anonymous-union-at-l1022-l1022)

### RaidLeadershipAA_Struct anonymous union at L1022 L1022

Union · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L1022-L1042)

- [Anonymous struct at L1023](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-02#anonymous-struct-at-l1023-l1023)
- `uint32 ranks[MAX_RAID_LEADERSHIP_AA_ARRAY];`

### RaidLeadershipUpdate_Struct L4417

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4417-L4425)

Referenced by: [OP_RaidUpdate](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Groups-Adventures#op_raidupdate)

- `uint32 action;`
- `char player_name[64];`
- `uint32 Unknown068;`
- `char leader_name[64];`
- `GroupLeadershipAA_Struct group;` — unneeded
- `RaidLeadershipAA_Struct raid;`
- `char Unknown264[128];`

### RaidMemberInfo_Struct L4443

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4443-L4453)

- `uint8 group_number;`
- `char member_name[1];` — dyanmic length, null terminated '\0'
- `uint8 unknown00;`
- `uint8 _class;`
- `uint8 level;`
- `uint8 is_raid_leader;`
- `uint8 is_group_leader;`
- `uint8 main_tank;` — not sure
- `uint8 unknown06[5];` — prolly more flags

### RaidMembers_Struct L4464

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4464-L4469)

- `RaidDetails_Struct details;`
- `uint32 member_count;` — including leader
- `RaidMemberInfo_Struct members[1];`
- `RaidMemberInfo_Struct empty;` — seem to have an extra member with a 0 length name on the end

### RaidMOTD_Struct L4412

Struct · Source-defined layout · 1164 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4412-L4415)

Referenced by: [OP_RaidInvite](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Groups-Adventures#op_raidinvite), [OP_RaidUpdate](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Groups-Adventures#op_raidupdate)

- `+0` `RaidGeneral_Struct general;`
- `+140` `char motd[1024];`

### RaidNote_Struct L4407

Struct · Source-defined layout · 204 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4407-L4410)

Referenced by: [OP_RaidInvite](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Groups-Adventures#op_raidinvite), [OP_RaidUpdate](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Groups-Adventures#op_raidupdate)

- `+0` `RaidGeneral_Struct general;`
- `+140` `char note[64];`

### RandomReply_Struct L2211

Struct · Source-defined layout · 76 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2211-L2217)

- `+0` `uint32 low;`
- `+4` `uint32 high;`
- `+8` `uint32 result;`
- `+12` `char name[64];`

### RandomReq_Struct L2205

Struct · Source-defined layout · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2205-L2208)

- `+0` `uint32 low;`
- `+4` `uint32 high;`

### RecipeAutoCombine_Struct L3997

Struct · Source-defined layout · 40 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3997-L4005)

Referenced by: [OP_RecipeAutoCombine](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce#op_recipeautocombine)

- `+0` `uint32 object_type;`
- `+4` `uint32 some_id;`
- `+8` `InventorySlot_Struct container_slot;` — echoed in reply - Was uint32 unknown1
- `+20` `InventorySlot_Struct unknown_slot;` — echoed in reply
- `+32` `uint32 recipe_id;`
- `+36` `uint32 reply_code;`

### RecipeReply_Struct L3986

Struct · Source-defined layout · 84 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3986-L3994)

- `+0` `uint32 object_type;`
- `+4` `uint32 some_id;` — same as in favorites
- `+8` `uint32 component_count;`
- `+12` `uint32 recipe_id;`
- `+16` `uint32 trivial;`
- `+20` `char recipe_name[64];`

### RecipesSearch_Struct L3974

Struct · Source-defined layout · 80 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3974-L3983)

- `+0` `uint32 object_type;` — same as in favorites
- `+4` `uint32 some_id;` — same as in favorites
- `+8` `uint32 mintrivial;`
- `+12` `uint32 maxtrivial;`
- `+16` `char query[56];`
- `+72` `uint32 unknown4;` — is set to 00 03 00 00
- `+76` `uint32 unknown5;` — is set to 4C DD 12 00

### RequestClientZoneChange_Struct L1440

Struct · Source-defined layout · 176 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L1440-L1452)

Referenced by: [OP_RequestClientZoneChange](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Zone-Entry#op_requestclientzonechange)

- `+0` `uint16 zone_id;`
- `+2` `uint16 instance_id;`
- `+4` `uint32 unknown004;`
- `+8` `float y;`
- `+12` `float x;`
- `+16` `float z;`
- `+20` `float heading;`
- `+24` `uint32 type;` — unknown... values
- `+28` `uint8 unknown032[144];`
- `+172` `uint32 unknown172;`

### RespawnOptions_Struct L1598

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L1598-L1607)

- `uint32 bind_number;` — Number of this bind in the iteration
- `uint32 bind_zone_id;` — ID of the zone for this bind point or resurect point
- `float x;` — X loc for this bind point
- `float y;` — Y loc for this bind point
- `float z;` — Z loc for this bind point
- `float heading;` — Heading for this bind point
- `char bind_zone_name[1];` — Or "Bind Location" or "Resurrect"
- `uint8 validity;` — 0 = valid choice, 1 = not a valid choice at this time (resurrection)

### RespawnWindow_Struct L1609

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L1609-L1616)

- `uint32 unknown000;` — Seen 0
- `uint32 time_remaining;` — Total time before respawn in milliseconds
- `uint32 unknown008;` — Seen 0
- `uint32 total_binds;` — Total Bind Point Options? - Seen 2
- `RespawnOptions_Struct bind_points;`

### Resurrect_Struct L3088

Struct · Source-defined layout · 236 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3088-L3106)

Referenced by: [OP_RezzAnswer](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General-Later#op_rezzanswer), [OP_RezzRequest](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General-Later#op_rezzrequest)

- `+0` `uint32 unknown000;`
- `+4` `uint16 zone_id;`
- `+6` `uint16 instance_id;`
- `+8` `float y;`
- `+12` `float x;`
- `+16` `float z;`
- `+20` `uint32 unknown020;`
- `+24` `char your_name[64];`
- `+88` `uint32 unknown088;`
- `+92` `char rezzer_name[64];`
- `+156` `int32 spellid;`
- `+160` `char corpse_name[64];`
- `+224` `uint32 action;`
- `+228` `uint32 unknown228;`
- `+232` `uint32 unknown232;`

### RoF2BazaarTraderBuyerActions L3131

Enum · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3131-L3146)

Referenced by: [OP_BazaarSearch](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce#op_bazaarsearch), [OP_Trader](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce#op_trader), [OP_TraderShop](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce#op_tradershop)

- `Zero = 0`
- `BeginTraderMode = 1`
- `EndTraderMode = 2`
- `PriceUpdate = 3`
- `EndTransaction = 4`
- `BazaarSearch = 7`
- `WelcomeMessage = 9`
- `BuyTraderItem = 10`
- `ListTraderItems = 11`
- `BazaarInspect = 18`
- `ClickTrader = 28`
- `ItemMove = 19`
- `ReconcileItems = 20`
- `FirstOpenSearch = 26`

### RoF2BuyerActions L3148

Enum · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3148-L3165)

Referenced by: [OP_Barter](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce#op_barter), [OP_BuyerItems](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce#op_buyeritems)

- `BuyerSearchResults = 0x00`
- `BuyerBuyLine = 0x06`
- `BuyerModifyBuyLine = 0x07`
- `BuyerRemoveItem = 0x08`
- `BuyerSellItem = 0x09`
- `BuyerBuyItem = 0x0a`
- `BuyerInspectBegin = 0x0b`
- `BuyerInspectEnd = 0x0c`
- `BuyerAppearance = 0x0d`
- `BuyerSendBuyLine = 0x0e`
- `BuyerItemInspect = 0x0f`
- `BuyerBrowsingBuyLine = 0x10`
- `BarterWelcomeMessage = 0x11`
- `BuyerWelcomeMessage = 0x13`
- `BuyerGreeting = 0x14`
- `BuyerInventoryFull = 0x16`

### RoF2SlotStruct L4747

Struct · Source-defined layout · 5 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4747-L4752)

- `+0` `uint8 Bank;`
- `+1` `uint16 MainSlot;`
- `+3` `uint16 SubSlot;`

### Save_Struct L4557

Struct · Source-defined layout · 484 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4557-L4562)

Referenced by: [OP_Save](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General-Later#op_save)

- `+0` `uint8 unknown00[192];`
- `+192` `uint8 unknown0192[176];`
- `+368` `uint8 unknown0368[116];`

### SayLinkBodyFrame_Struct L5467

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L5467-L5482)

- `char ActionID[1];`
- `char ItemID[5];`
- `char Augment1[5];`
- `char Augment2[5];`
- `char Augment3[5];`
- `char Augment4[5];`
- `char Augment5[5];`
- `char Augment6[5];`
- `char IsEvolving[1];`
- `char EvolveGroup[4];`
- `char EvolveLevel[2];`
- `char OrnamentIcon[5];`
- `char Hash[8];`
