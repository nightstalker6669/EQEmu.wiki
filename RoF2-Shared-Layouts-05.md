[Protocol home](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Protocol) · [Opcode index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcode-Index) · [Layout index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layout-Index) · [Serialized formats](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Wire-Formats)

## Shared packet types · CloseContainer_Struct to Emote_Struct

Fields are shown in declaration order. Unknown fields retain their source names.

### CloseContainer_Struct L2904

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 60 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2904-L2909)

- `+0` `uint32 player_id;` — Entity Id of player who clicked object
- `+4` `uint32 drop_id;` — Zone-specified unique object identifier
- `+8` `uint32 open;` — 1=opening, 0=closing
- `+12` `uint32 unknown12[12];`

### ColoredText_Struct L5080

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5080-L5083)

- `uint32 color;`
- `char msg[1];`

### CombatAbility_Struct L2012

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2012-L2016)

- `+0` `uint32 m_target;` — the ID of the target mob
- `+4` `uint32 m_atk;`
- `+8` `uint32 m_skill;`

### CombatDamage_Struct L1352

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 27 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L1352-L1363)

Referenced by: [OP_Damage](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General#op_damage)

- `+0` `uint16 target;`
- `+2` `uint16 source;`
- `+4` `uint8 type;` — slashing, etc. 231 (0xE7) for spells, skill
- `+5` `int16 spellid;`
- `+7` `uint32 damage;`
- `+11` `float force;`
- `+15` `float hit_heading;` — see above notes in Action_Struct
- `+19` `float hit_pitch;`
- `+23` `uint32 special;` — 2 = Rampage, 1 = Wild Rampage

### Consent_Struct L5054

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5054-L5056)

- `char name[1];` — always at least a null

### ConsentResponse_Struct L652

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 161 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L652-L657)

- `+0` `char grantname[64];`
- `+64` `char ownername[64];`
- `+128` `uint8 permission;`
- `+129` `char zonename[32];`

### Consider_Struct L1368

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 28 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L1368-L1377)

Referenced by: [OP_Consider](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General#op_consider)

- `+0` `uint32 playerid;` — PlayerID
- `+4` `uint32 targetid;` — TargetID
- `+8` `uint32 faction;` — Faction
- `+12` `uint32 level;` — Level
- `+16` `int32 cur_hp;` — Current Hitpoints
- `+20` `int32 max_hp;` — Maximum Hitpoints
- `+24` `uint8 pvpcon;` — Pvp con flag 0/1
- `+25` `uint8 unknown3[3];`

### Consume_Struct L1620

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 16 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L1620-L1627)

Referenced by: [OP_Consume](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General#op_consume)

- `+0` `uint32 slot;`
- `+4` `uint32 auto_consumed;` — 0xffffffff when auto eating e7030000 when right click
- `+8` `uint8 c_unknown1[4];`
- `+12` `uint8 type;` — 0x01=Food 0x02=Water
- `+13` `uint8 unknown13[3];`

### ControlBoat_Struct L5358

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5358-L5362)

- `uint32 boatId;` — entitylist id of the boat
- `bool TakeControl;` — 01 if taking control, 00 if releasing it
- `char unknown[3];` — no idea what these last three bytes represent

### CorpseDrag_Struct L5852

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 152 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5852-L5858)

- `+0` `char CorpseName[64];`
- `+64` `char DraggerName[64];`
- `+128` `uint8 Unknown128[24];`

### CrystalCountUpdate_Struct L5486

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 16 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5486-L5492)

Referenced by: [OP_CrystalCountUpdate](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General-Later#op_crystalcountupdate)

- `+0` `uint32 CurrentRadiantCrystals;`
- `+4` `uint32 CurrentEbonCrystals;`
- `+8` `uint32 CareerRadiantCrystals;`
- `+12` `uint32 CareerEbonCrystals;`

### CrystalReclaim_Struct L6010

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L6010-L6013)

- `+0` `uint32 type;`
- `+4` `uint32 amount;`

### CrystalReclaimTypes L136

Enum · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L136-L140)

- `Ebon = 5`
- `Radiant = 4`

### Death_Struct L1384

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 32 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L1384-L1394)

- `+0` `uint32 spawn_id;`
- `+4` `uint32 killer_id;`
- `+8` `uint32 corpseid;` — was corpseid
- `+12` `uint32 bindzoneid;`
- `+16` `int32 spell_id;`
- `+20` `uint32 attack_skill;`
- `+24` `uint32 damage;`
- `+28` `uint32 unknown028;`

### DelegateAbility_Struct L4868

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 92 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4868-L4878)

- `+0` `uint32 DelegateAbility;`
- `+4` `uint32 MemberNumber;`
- `+8` `uint32 Action;`
- `+12` `uint32 Unknown012;`
- `+16` `uint32 Unknown016;`
- `+20` `uint32 EntityID;`
- `+24` `uint32 Unknown024;`
- `+28` `char Name[64];`

### DeleteItem_Struct L1629

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L1629-L1634)

Referenced by: [OP_DeleteItem](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General#op_deleteitem)

- `+0` `uint32 from_slot;`
- `+4` `uint32 to_slot;`
- `+8` `uint32 number_in_stack;`

### DeleteSpawn_Struct L1194

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 5 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L1194-L1198)

Referenced by: [OP_DeleteSpawn](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General#op_deletespawn)

- `+0` `uint32 spawn_id;` — Spawn ID to delete
- `+4` `uint8 Decay;` — 0 = vanish immediately, 1 = 'Decay' sparklies for corpses.

### DeleteSpell_Struct L466

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L466-L473)

- `+0` `int16 spell_slot;`
- `+2` `uint8 unknowndss002[2];`
- `+4` `uint8 success;`
- `+5` `uint8 unknowndss006[3];`

### Disarm_Struct L2019

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 16 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2019-L2025)

- `+0` `uint32 source;`
- `+4` `uint32 target;`
- `+8` `uint32 skill;`
- `+12` `uint32 unknown;`

### Disciplines_Struct L750

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L750-L752)

Referenced by: [OP_DisciplineUpdate](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General-Later#op_disciplineupdate)

- `uint32 values[MAX_PP_DISCIPLINES];`

### DisciplineTimer_Struct L5449

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5449-L5454)

- `+0` `uint32 TimerID;`
- `+4` `uint32 Duration;`
- `+8` `uint32 Unknown08;`

### DoGroupLeadershipAbility_Struct L4862

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4862-L4866)

- `+0` `uint32 Ability;`
- `+4` `uint32 Parameter;`

### Door_Struct L2918

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 80 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2918-L2943)

Referenced by: [OP_SpawnDoor](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Zone-Entry#op_spawndoor)

- `+0` `char name[32];` — Filename of Door // Was 10char long before... added the 6 in the next unknown to it //changed both to 32
- `+32` `float yPos;` — y loc
- `+36` `float xPos;` — x loc
- `+40` `float zPos;` — z loc
- `+44` `float heading;`
- `+48` `uint32 incline;` — rotates the whole door
- `+52` `uint16 size;` — 100 is normal, smaller number = smaller model
- `+54` `uint8 unknown0038[6];`
- `+60` `uint8 doorId;` — door's id #
- `+61` `uint8 opentype;`
- `+62` `uint8 state_at_spawn;`
- `+63` `uint8 invert_state;` — if this is 1, the door is normally open
- `+64` `uint32 door_param;`
- `+68` `uint8 unknown0052[12];` — mostly 0s, the last 3 bytes are something tho

### DoorSpawns_Struct L2947

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2947-L2949)

- `struct Door_Struct doors[0];`

### Duel_Struct L97

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L97-L101)

Referenced by: [OP_RequestDuel](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General-Later#op_requestduel)

- `+0` `uint32 duel_initiator;`
- `+4` `uint32 duel_target;`

### DuelResponse_Struct L103

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L103-L108)

- `+0` `uint32 target_id;`
- `+4` `uint32 entity_id;`
- `+8` `uint32 unknown;`

### DynamicWall_Struct L4979

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 80 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4979-L4994)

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

### DynamicZoneChooseZone_Struct L5818

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5818-L5823)

Referenced by: [OP_DzChooseZone](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Expeditions-Mercenaries#op_dzchoosezone)

- `uint32 client_id;`
- `uint32 count;`
- `DynamicZoneChooseZoneEntry_Struct choices[0];`

### DynamicZoneChooseZoneEntry_Struct L5807

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 208 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5807-L5816)

- `+0` `uint16 dz_zone_id;` — dz_id pair
- `+2` `uint16 dz_instance_id;`
- `+4` `uint32 unknown_id1;` — seen 28 00 00 00 (40), sent back in reply
- `+8` `uint32 dz_type;` — 1: Expedition, 2: Tutorial, 3: Task, 4: Mission, 5: Quest -- sent back in reply
- `+12` `uint32 unknown_id2;` — possibly an id based on dz type, for expeditions this was same as dz_id (zone|instance) but task dz was different
- `+16` `char description[128];` — variable length, null terminated
- `+144` `char leader_name[64];` — variable length, null terminated

### DynamicZoneChooseZoneReply_Struct L5825

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 52 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5825-L5841)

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

### DynamicZoneCompass_Struct L5800

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5800-L5805)

- `uint32 client_id;`
- `uint32 count;`
- `DynamicZoneCompassEntry_Struct entries[0];`

### DynamicZoneCompassEntry_Struct L5789

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 24 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5789-L5798)

- `+0` `uint16 dz_zone_id;` — target dz id pair
- `+2` `uint16 dz_instance_id;`
- `+4` `uint32 dz_type;` — 1: Expedition, 2: Tutorial (purple), 3: Task, 4: Mission, 5: Quest (green)
- `+8` `uint32 dz_switch_id;`
- `+12` `float y;`
- `+16` `float x;`
- `+20` `float z;`

### DynamicZoneInfo_Struct L5715

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 208 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5715-L5724)

Referenced by: [OP_DzExpeditionInfo](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Expeditions-Mercenaries#op_dzexpeditioninfo)

- `+0` `uint32 client_id;`
- `+4` `uint32 unknown004;` — added after titanium
- `+8` `uint32 assigned;` — padded bool, 0: clear info, 1: fill window info
- `+12` `uint32 max_players;`
- `+16` `char dz_name[128];`
- `+144` `char leader_name[64];`

### DynamicZoneLeaderName_Struct L5762

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 72 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5762-L5767)

Referenced by: [OP_DzSetLeaderName](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Expeditions-Mercenaries#op_dzsetleadername)

- `+0` `uint32 client_id;`
- `+4` `uint32 unknown004;`
- `+8` `char leader_name[64];`

### DynamicZoneMemberEntry_Struct L5726

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 65 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5726-L5730)

- `+0` `char name[64];` — variable length, null terminated, max 0x40 (64)
- `+64` `uint8 online_status;` — 0: unknown, 1: Online, 2: Offline, 3: In Dynamic Zone, 4: Link Dead

### DynamicZoneMemberList_Struct L5732

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5732-L5737)

Referenced by: [OP_DzMemberList](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Expeditions-Mercenaries#op_dzmemberlist), [OP_DzMemberListStatus](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Expeditions-Mercenaries#op_dzmemberliststatus)

- `uint32 client_id;`
- `uint32 member_count;`
- `DynamicZoneMemberEntry_Struct members[0];` — variable length

### DynamicZoneMemberListName_Struct L5739

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 76 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5739-L5745)

Referenced by: [OP_DzMemberListName](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Expeditions-Mercenaries#op_dzmemberlistname)

- `+0` `uint32 client_id;`
- `+4` `uint32 unknown004;`
- `+8` `uint32 add_name;` — padded bool, 0: remove name, 1: add name with unknown status
- `+12` `char name[64];`

### Emote_Struct L2699

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 1028 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2699-L2703)

Referenced by: [OP_Emote](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General#op_emote)

- `+0` `uint32 type;` — 0 - custom, 0xffffffff - command (/dance, /flip, etc...)
- `+4` `char message[1024];`
