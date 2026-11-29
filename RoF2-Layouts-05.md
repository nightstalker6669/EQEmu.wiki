[Protocol home](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Protocol) · [Opcode index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcode-Index) · [Layout index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layout-Index) · [Serialized formats](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Wire-Formats)

## RoF2 patch layouts · ConsentResponse_Struct to EvolveItemToggle_Struct

Fields are shown in declaration order. Unknown fields retain their source names.

### ConsentResponse_Struct L846

Struct · Source-defined layout · 193 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L846-L851)

- `+0` `char grantname[64];`
- `+64` `char ownername[64];`
- `+128` `uint8 permission;`
- `+129` `char zonename[64];`

### Consider_Struct L1531

Struct · Source-defined layout · 20 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L1531-L1539)

Referenced by: [OP_Consider](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General#op_consider)

- `+0` `uint32 playerid;` — PlayerID
- `+4` `uint32 targetid;` — TargetID
- `+8` `uint32 faction;` — Faction
- `+12` `uint32 level;` — Level
- `+16` `uint8 pvpcon;` — Pvp con flag 0/1
- `+17` `uint8 unknown017[3];`

### Consume_Struct L1780

Struct · Source-defined layout · 24 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L1780-L1787)

Referenced by: [OP_Consume](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General#op_consume)

- `+0` `InventorySlot_Struct inventory_slot;`
- `+12` `uint32 auto_consumed;` — 0xffffffff when auto eating e7030000 when right click
- `+16` `uint32 type;` — 0x01=Food 0x02=Water
- `+20` `uint32 c_unknown1;` — Seen 2

### CrystalCountUpdate_Struct L5459

Struct · Source-defined layout · 16 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L5459-L5465)

Referenced by: [OP_CrystalCountUpdate](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General-Later#op_crystalcountupdate)

- `+0` `uint32 CurrentRadiantCrystals;`
- `+4` `uint32 CareerRadiantCrystals;`
- `+8` `uint32 CurrentEbonCrystals;`
- `+12` `uint32 CareerEbonCrystals;`

### Death_Struct L1546

Struct · Source-defined layout · 32 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L1546-L1556)

- `+0` `uint32 spawn_id;`
- `+4` `uint32 killer_id;`
- `+8` `uint32 corpseid;` — was corpseid
- `+12` `uint32 attack_skill;` — was type
- `+16` `int32 spell_id;`
- `+20` `uint32 bindzoneid;` — bindzoneid?
- `+24` `uint32 damage;`
- `+28` `uint32 unknown028;`

### DeleteItem_Struct L1814

Struct · Source-defined layout · 28 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L1814-L1820)

Referenced by: [OP_DeleteItem](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General#op_deleteitem)

- `+0` `InventorySlot_Struct from_slot;`
- `+12` `InventorySlot_Struct to_slot;`
- `+24` `uint32 number_in_stack;`

### DeleteSpawn_Struct L1340

Struct · Source-defined layout · 5 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L1340-L1345)

Referenced by: [OP_DeleteSpawn](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General#op_deletespawn)

- `+0` `uint32 spawn_id;` — Spawn ID to delete
- `+4` `uint8 unknown04;` — Seen 1

### DeleteSpell_Struct L695

Struct · Source-defined layout · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L695-L702)

- `+0` `int16 spell_slot;`
- `+2` `uint8 unknowndss002[2];`
- `+4` `uint8 success;`
- `+5` `uint8 unknowndss006[3];`

### Disciplines_Struct L918

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L918-L920)

Referenced by: [OP_DisciplineUpdate](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General-Later#op_disciplineupdate)

- `uint32 values[MAX_PP_DISCIPLINES];`

### DisciplineTimer_Struct L923

Struct · Source-defined layout · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L923-L928)

- `+0` `uint32 TimerID;`
- `+4` `uint32 Duration;`
- `+8` `uint32 Unknown08;`

### Door_Struct L3019

Struct · Source-defined layout · 100 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3019-L3047)

Referenced by: [OP_SpawnDoor](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Zone-Entry#op_spawndoor)

- `+0` `char name[32];` — Filename of Door // Was 10char long before... added the 6 in the next unknown to it: Daeken M. BlackBlade
- `+32` `float yPos;` — y loc
- `+36` `float xPos;` — x loc
- `+40` `float zPos;` — z loc
- `+44` `float heading;`
- `+48` `uint32 incline;` — rotates the whole door
- `+52` `uint32 size;` — 100 is normal, smaller number = smaller model
- `+56` `uint8 unknown0054[4];` — 00 00 00 00
- `+60` `uint8 doorId;` — door's id #
- `+61` `uint8 opentype;`
- `+62` `uint8 state_at_spawn;`
- `+63` `uint8 invert_state;` — if this is 1, the door is normally open
- `+64` `uint32 door_param;` — normally ff ff ff ff (-1)
- `+68` `uint32 unknown0068;` — 00 00 00 00
- `+72` `uint32 unknown0072;` — 00 00 00 00
- `+76` `uint8 unknown0076[4];` — New for RoF2
- `+80` `uint8 unknown0080;` — seen 1 or 0
- `+81` `uint8 unknown0081;` — seen 1 (always?)
- `+82` `uint8 unknown0082;` — seen 0 (always?)
- `+83` `uint8 unknown0083;` — seen 1 (always?)
- `+84` `uint8 unknown0084;` — seen 0 (always?)
- `+85` `uint8 unknown0085;` — seen 1 or 0 or rarely 2C or 90 or ED or 2D or A1
- `+86` `uint8 unknown0086;` — seen 0 or rarely FF or FE or 10 or 5A or 82
- `+87` `uint8 unknown0087;` — seen 0 or rarely 02 or 7C
- `+88` `uint8 unknown0088[12];` — mostly 0s, the last 3 bytes are something tho

### DoorSpawns_Struct L3049

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3049-L3051)

- `struct Door_Struct doors[0];`

### Duel_Struct L101

Struct · Source-defined layout · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L101-L105)

- `+0` `uint32 duel_initiator;`
- `+4` `uint32 duel_target;`

### DuelResponse_Struct L107

Struct · Source-defined layout · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L107-L112)

- `+0` `uint32 target_id;`
- `+4` `uint32 entity_id;`
- `+8` `uint32 unknown;`

### DynamicWall_Struct L4471

Struct · Source-defined layout · 80 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4471-L4486)

- `+0` `char name[32];`
- `+32` `float y;`
- `+36` `float x;`
- `+40` `float z;`
- `+44` `uint32 something;`
- `+48` `uint32 unknown48;`
- `+52` `uint32 one_hundred;`
- `+56` `uint32 unknown56;`
- `+60` `uint32 something2;`
- `+64` `int32 unknown64;`
- `+68` `uint32 unknown68;`
- `+72` `uint32 unknown72;`
- `+76` `uint32 unknown76;` — 0x100

### DynamicZoneChooseZone_Struct L5232

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L5232-L5237)

- `uint32 client_id;`
- `uint32 count;`
- `DynamicZoneChooseZoneEntry_Struct choices[0];`

### DynamicZoneChooseZoneEntry_Struct L5221

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L5221-L5230)

- `uint16 dz_zone_id;` — dz_id pair
- `uint16 dz_instance_id;`
- `uint32 unknown_id1;` — seen 28 00 00 00 (40), sent back in reply
- `uint32 dz_type;` — 1: Expedition, 2: Tutorial, 3: Task, 4: Mission, 5: Quest -- sent back in reply
- `uint32 unknown_id2;` — possibly an id based on dz type, for expeditions this was same as dz_id (zone|instance) but task dz was different
- `char description[1];` — variable length, null terminated, max 0x80 (128)
- `char leader_name[1];` — variable length, null terminated, max 0x40 (64)

### DynamicZoneChooseZoneReply_Struct L5239

Struct · Source-defined layout · 52 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L5239-L5255)

Referenced by: [OP_DzChooseZoneReply](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Expeditions-Mercenaries#op_dzchoosezonereply)

- `+0` `uint32 unknown000;` — ff ff ff ff
- `+4` `uint32 unknown004;` — seen 69 00 00 00
- `+8` `uint32 unknown008;` — ff ff ff ff
- `+12` `uint32 unknown_id1;` — from choose zone entry message
- `+16` `uint16 dz_zone_id;` — dz_id pair
- `+18` `uint16 dz_instance_id;`
- `+20` `uint32 dz_type;` — 1: Expedition, 2: Tutorial, 3: Task, 4: Mission, 5: Quest
- `+24` `uint32 unknown_id2;` — from choose zone entry message
- `+28` `uint32 unknown028;` — 00 00 00 00
- `+32` `uint32 unknown032;` — always same as unknown044
- `+36` `uint32 unknown036;`
- `+40` `uint32 unknown040;`
- `+44` `uint32 unknown044;` — always same as unknown032
- `+48` `uint32 unknown048;` — seen 01 00 00 00 and 02 00 00 00

### DynamicZoneCompass_Struct L5214

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L5214-L5219)

- `uint32 client_id;`
- `uint32 count;`
- `DynamicZoneCompassEntry_Struct entries[0];`

### DynamicZoneCompassEntry_Struct L5203

Struct · Source-defined layout · 24 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L5203-L5212)

- `+0` `uint16 dz_zone_id;` — target dz id pair
- `+2` `uint16 dz_instance_id;`
- `+4` `uint32 dz_type;` — 1: Expedition, 2: Tutorial (purple), 3: Task, 4: Mission, 5: Quest (green)
- `+8` `uint32 dz_switch_id;`
- `+12` `float y;`
- `+16` `float x;`
- `+20` `float z;`

### DynamicZoneInfo_Struct L5127

Struct · Source-defined layout · 208 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L5127-L5136)

Referenced by: [OP_DzExpeditionInfo](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Expeditions-Mercenaries#op_dzexpeditioninfo)

- `+0` `uint32 client_id;`
- `+4` `uint32 unknown004;`
- `+8` `uint32 assigned;` — padded bool, 0: clear info, 1: fill window info
- `+12` `uint32 max_players;`
- `+16` `char dz_name[128];`
- `+144` `char leader_name[64];`

### DynamicZoneLeaderName_Struct L5174

Struct · Source-defined layout · 72 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L5174-L5179)

Referenced by: [OP_DzSetLeaderName](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Expeditions-Mercenaries#op_dzsetleadername)

- `+0` `uint32 client_id;`
- `+4` `uint32 unknown004;`
- `+8` `char leader_name[64];`

### DynamicZoneMemberEntry_Struct L5138

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L5138-L5142)

- `char name[1];` — variable length, null terminated, max 0x40 (64)
- `uint8 online_status;` — 0: unknown 1: Online, 2: Offline, 3: In Dynamic Zone, 4: Link Dead

### DynamicZoneMemberList_Struct L5144

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L5144-L5149)

- `uint32 client_id;`
- `uint32 member_count;` — number of players in window
- `DynamicZoneMemberEntry_Struct members[0];` — variable length

### DynamicZoneMemberListName_Struct L5151

Struct · Source-defined layout · 76 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L5151-L5157)

Referenced by: [OP_DzMemberListName](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Expeditions-Mercenaries#op_dzmemberlistname)

- `+0` `uint32 client_id;`
- `+4` `uint32 unknown004;`
- `+8` `uint32 add_name;` — padded bool, 0: remove name, 1: add name with unknown status
- `+12` `char name[64];`

### Emote_Struct L2811

Struct · Source-defined layout · 1028 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2811-L2815)

- `+0` `uint32 unknown01;`
- `+4` `char message[1024];` — was 1024

### EnterWorld_Struct L46

Struct · Source-defined layout · 72 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L46-L50)

- `+0` `char name[64];`
- `+64` `uint32 tutorial;` — 01 on "Enter Tutorial", 00 if not
- `+68` `uint32 return_home;` — 01 on "Return Home", 00 if not

### EntityId_Struct L95

Struct · Source-defined layout · 4 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L95-L99)

- `+0` `uint32 entity_id;`

### EnvDamage2_Struct L3115

Struct · Source-defined layout · 39 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3115-L3128)

Referenced by: [OP_EnvDamage](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General#op_envdamage)

- `+0` `uint32 id;`
- `+4` `uint16 unknown4;`
- `+6` `uint32 damage;`
- `+10` `float unknown10;` — New to Underfoot - Seen 1
- `+14` `uint8 unknown14[12];`
- `+26` `uint8 dmgtype;` — FA = Lava, FB = Drowning, FC = Falling, FD = Trap
- `+27` `uint8 unknown27[4];`
- `+31` `uint16 unknown31;` — New to Underfoot - Seen 66
- `+33` `uint16 constant;` — Always FFFF
- `+35` `uint16 unknown35;`
- `+37` `uint16 unknown37;`

### EvolveItemToggle_Struct L5504

Struct · Source-defined layout · 24 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L5504-L5510)

- `+0` `uint32 action;`
- `+4` `uint32 unknown_004;`
- `+8` `uint64 unique_id;`
- `+16` `uint32 percentage;`
- `+20` `uint32 activated;`
