[Protocol home](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Protocol) · [Opcode index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcode-Index) · [Layout index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layout-Index) · [Serialized formats](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Wire-Formats)

## Shared packet types · KickPlayers_Struct to MercenaryData_Struct

Fields are shown in declaration order. Unknown fields retain their source names.

### KickPlayers_Struct L5843

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 72 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5843-L5850)

- `+0` `char char_name[64];`
- `+64` `uint32 unknown064;` — always 0
- `+68` `uint8 kick_expedition;` — true if /kickplayers exp
- `+69` `uint8 kick_task;` — true if /kickplayers task
- `+70` `uint8 padding[2];`

### LDoNChestTypes L120

Enum · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L120-L125)

- `LDoNTypeMechanical = 1`
- `LDoNTypeMagical = 2`
- `LDoNTypeCursed = 3`

### LDONItemViewRequest_Struct L3565

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 72 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3565-L3569)

- `+0` `uint32 item_id;`
- `+4` `uint8 unknown004[4];`
- `+8` `char item_name[64];`

### LDoNTrapTemplate L127

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L127-L134)

- `uint32 id;`
- `LDoNChestTypes type;`
- `int32 spell_id;`
- `uint16 skill;`
- `uint8 locked;`

### LeadershipAA_Struct L857

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L857-L865)

- [LeadershipAA_Struct anonymous union at L858](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-10#leadershipaa_struct-anonymous-union-at-l858-l858)

### LeadershipAA_Struct anonymous union at L858 L858

Union · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L858-L864)

- [Anonymous struct at L859](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-02#anonymous-struct-at-l859-l859)
- `uint32 ranks[MAX_LEADERSHIP_AA_ARRAY];`

### LeadershipExpUpdate_Struct L4837

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 32 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4837-L4846)

Referenced by: [OP_LeadershipExpUpdate](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General-Later#op_leadershipexpupdate)

- `+0` `uint32 unknown0000;` — All zeroes?
- `+4` `uint32 group_leadership_exp;` — Group leadership exp value
- `+8` `uint32 group_leadership_points;` — Unspent group points
- `+12` `uint32 unknown0012;` — Type?
- `+16` `uint32 unknown0016;` — All zeroes?
- `+20` `uint32 raid_leadership_exp;` — Raid leadership exp value
- `+24` `uint32 raid_leadership_points;` — Unspent raid points
- `+28` `uint32 unknown0028;`

### LevelAppearance_Struct L4371

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 64 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4371-L4389)

- `+0` `uint32 spawn_id;`
- `+4` `uint32 parm1;`
- `+8` `uint32 value1a;`
- `+12` `uint32 value1b;`
- `+16` `uint32 parm2;`
- `+20` `uint32 value2a;`
- `+24` `uint32 value2b;`
- `+28` `uint32 parm3;`
- `+32` `uint32 value3a;`
- `+36` `uint32 value3b;`
- `+40` `uint32 parm4;`
- `+44` `uint32 value4a;`
- `+48` `uint32 value4b;`
- `+52` `uint32 parm5;`
- `+56` `uint32 value5a;`
- `+60` `uint32 value5b;`

### LevelUpdate_Struct L1537

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L1537-L1542)

- `+0` `uint32 level;` — New level
- `+4` `uint32 level_old;` — Old level
- `+8` `uint32 exp;` — Current Experience

### LFG_Appearance_Struct L2131

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2131-L2137)

Referenced by: [OP_LFGAppearance](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Groups-Adventures#op_lfgappearance)

- `+0` `uint32 spawn_id;` — ID of the client
- `+4` `uint8 lfg;` — 1=LFG, 0=Not LFG
- `+5` `char unknown0005[3];`

### LFG_Struct L2065

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 80 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2065-L2093)

- `+0` `uint32 unknown000;`
- `+4` `uint8 value;` — 0x00 = off 0x01 = on
- `+5` `uint8 MatchFilter;`
- `+6` `uint16 Unknown006;`
- `+8` `uint32 FromLevel;`
- `+12` `uint32 ToLevel;`
- `+16` `char Comments[64];`

### LFGGetMatchesRequest_Struct L2095

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 16 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2095-L2100)

- `+0` `uint32 Unknown000;`
- `+4` `uint32 FromLevel;`
- `+8` `uint32 ToLevel;`
- `+12` `uint32 Classes;`

### LFGuild_GuildToggle_Struct L6051

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 616 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L6051-L6067)

- `+0` `uint32 Command;`
- `+4` `uint8 Unknown004[8];`
- `+12` `char Comment[256];`
- `+268` `uint8 Unknown268[256];`
- `+524` `uint32 FromLevel;`
- `+528` `uint32 ToLevel;`
- `+532` `uint32 Classes;`
- `+536` `uint32 AACount;`
- `+540` `uint32 TimeZone;`
- `+544` `uint8 Toggle;`
- `+545` `uint8 Unknown545[3];`
- `+548` `uint32 TimePosted;`
- `+552` `char Name[64];`

### LFGuild_PlayerToggle_Struct L6037

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 624 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L6037-L6049)

- `+0` `uint32 Command;`
- `+4` `uint8 Unknown004[68];`
- `+72` `char Comment[256];`
- `+328` `uint8 Unknown328[268];`
- `+596` `uint32 TimeZone;`
- `+600` `uint8 Toggle;`
- `+601` `uint8 Unknown601[7];`
- `+608` `uint32 TimePosted;`
- `+612` `uint8 Unknown612[12];`

### LFGuild_SearchGuild_Struct L6026

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 24 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L6026-L6035)

- `+0` `uint32 Command;`
- `+4` `uint32 Unknown04;`
- `+8` `uint32 Level;`
- `+12` `uint32 AAPoints;`
- `+16` `uint32 TimeZone;`
- `+20` `uint32 Class;`

### LFGuild_SearchPlayer_Struct L6015

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 28 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L6015-L6024)

- `+0` `uint32 Command;`
- `+4` `uint32 Unknown04;`
- `+8` `uint32 FromLevel;`
- `+12` `uint32 ToLevel;`
- `+16` `uint32 MinAA;`
- `+20` `uint32 TimeZone;`
- `+24` `uint32 Classes;`

### LFP_Struct L2107

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 84 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2107-L2116)

- `+0` `uint32 Unknown000;`
- `+4` `uint8 Action;`
- `+5` `uint8 MatchFilter;`
- `+6` `uint16 Unknown006;`
- `+8` `uint32 FromLevel;`
- `+12` `uint32 ToLevel;`
- `+16` `uint32 Classes;`
- `+20` `char Comments[64];`

### LFPGetMatchesRequest_Struct L2118

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2118-L2122)

- `+0` `uint32 Unknown000;`
- `+4` `uint32 FromLevel;`
- `+8` `uint32 ToLevel;`

### LinkedSpellReuseTimer_Struct L441

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L441-L445)

- `+0` `uint32 timer_id;` — Timer ID of the spell
- `+4` `uint32 end_time;` — timestamp of when it will be ready
- `+8` `uint32 start_time;` — timestamp of when it started

### LoadSpellSet_Struct L5242

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5242-L5245)

Referenced by: [OP_LoadSpellSet](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General-Later#op_loadspellset)

- `uint32 spell[EQ::spells::SPELL_GEM_COUNT];` — 0xFFFFFFFF if no action, slot number if to unmem starting at 0
- `uint32 unknown;` — there seems to be an extra field in this packet...

### LoginInfo L57

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 464 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L57-L63)

- `+0` `char login_info[64];`
- `+64` `uint8 unknown064[124];`
- `+188` `uint8 zoning;` — 01 if zoning, 00 if not
- `+189` `uint8 unknown189[275];`

### LogServer_Struct L3608

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 264 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3608-L3634)

Referenced by: [OP_LogServer](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-World#op_logserver)

- `+0` `uint32 unknown000;`
- `+4` `uint8 enable_pvp;`
- `+5` `uint8 unknown005;`
- `+6` `uint8 unknown006;`
- `+7` `uint8 unknown007;`
- `+8` `uint8 enable_FV;`
- `+9` `uint8 unknown009;`
- `+10` `uint8 unknown010;`
- `+11` `uint8 unknown011;`
- `+12` `uint32 unknown012;` — htonl(1) on live
- `+16` `uint32 unknown016;` — htonl(1) on live
- `+20` `uint8 unknown020[12];`
- `+32` `char worldshortname[32];`
- `+64` `uint8 unknown064[32];`
- `+96` `char unknown096[16];` — 'pacman' on live
- `+112` `char unknown112[16];` — '64.37,148,36' on live
- `+128` `uint8 unknown128[48];`
- `+176` `uint32 unknown176;` — htonl(0x00002695)
- `+180` `char unknown180[80];` — 'eqdataexceptions@mail.station.sony.com' on live
- `+260` `uint8 enable_petition_wnd;`
- `+261` `uint8 enablevoicemacros;`
- `+262` `uint8 enablemail;`
- `+263` `uint8 disable_tutorial_go_home;` — This appears valid on Ti and RoF..other clients need verification

### LootingItem_Struct L1863

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 16 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L1863-L1869)

Referenced by: [OP_LootItem](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce#op_lootitem)

- `+0` `uint32 lootee;`
- `+4` `uint32 looter;`
- `+8` `uint16 slot_id;`
- `+10` `uint8 unknown3[2];`
- `+12` `int32 auto_loot;`

### Make_Pet_Struct L4031

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 19 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4031-L4041)

- `+0` `uint8 level;`
- `+1` `uint8 class_;`
- `+2` `uint16 race;`
- `+4` `uint8 texture;`
- `+5` `uint8 pettype;`
- `+6` `float size;`
- `+10` `uint8 type;`
- `+11` `uint32 min_dmg;`
- `+15` `uint32 max_dmg;`

### ManaChange_Struct L475

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 20 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L475-L483)

- `+0` `uint32 new_mana;` — New Mana AMount
- `+4` `uint32 stamina;`
- `+8` `int32 spell_id;`
- `+12` `uint8 keepcasting;` — won't stop the cast. Change mana while casting?
- `+13` `uint8 padding[3];` — client doesn't read it, garbage data seems like
- `+16` `int32 slot;` — -1 normal, otherwise clear ETA and GCD

### ManaUpdate_Struct L1479

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 10 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L1479-L1485)

Referenced by: [OP_ManaUpdate](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Expeditions-Mercenaries#op_manaupdate)

- `+0` `uint32 cur_mana;`
- `+4` `uint32 max_mana;`
- `+8` `uint16 spawn_id;`

### MarkNPC_Struct L4887

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 72 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4887-L4893)

- `+0` `uint32 TargetID;` — Target EntityID
- `+4` `uint32 Number;` — Number to mark them with (1, 2 or 3)
- `+8` `char Name[64];`

### MaxCharacters_Struct L6069

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L6069-L6074)

Referenced by: [OP_SendMaxCharacters](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-World#op_sendmaxcharacters)

- `+0` `uint32 max_chars;` — Seen 4 on Silver Account (4 characters max)
- `+4` `uint32 unknown004;` — Seen 0
- `+8` `uint32 unknown008;` — Seen 0

### Membership_Details_Struct L6107

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 1052 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L6107-L6119)

Referenced by: [OP_SendMembershipDetails](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-World#op_sendmembershipdetails)

- `+0` `uint32 membership_setting_count;` — Seen 66
- `+4` `Membership_Setting_Struct settings[66];`
- `+796` `uint32 race_entry_count;` — Seen 15
- `+800` `Membership_Entry_Struct membership_races[15];`
- `+920` `uint32 class_entry_count;` — Seen 15
- `+924` `Membership_Entry_Struct membership_classes[15];`
- `+1044` `uint32 exit_url_length;` — Length of the exit_url string (0 for none)
- `+1048` `uint32 exit_url_length2;` — Length of the exit_url2 string (0 for none)

### Membership_Entry_Struct L6092

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L6092-L6097)

- `+0` `uint32 purchase_id;` — Seen 1, then increments 90287 to 90300
- `+4` `uint32 bitwise_entry;` — Seen 16 to 65536 - Skips 4096

### Membership_Setting_Struct L6099

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L6099-L6105)

- `+0` `uint32 setting_index;` — 0, 1, or 2
- `+4` `uint32 setting_id;` — 0 to 21
- `+8` `int32 setting_value;` — All can be 0, 1, or -1

### Membership_Struct L6076

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 104 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L6076-L6085)

Referenced by: [OP_SendMembership](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-World#op_sendmembership)

- `+0` `uint32 membership;` — Seen 2 on Gold Account
- `+4` `uint32 races;` — Seen ff ff 01 00
- `+8` `uint32 classes;` — Seen ff ff 01 01
- `+12` `uint32 entrysize;` — Seen 15 00 00 00
- `+16` `int32 entries[21];` — Varies. Seen ff ff ff ff, and 01 00 00 00
- `+100` `uint32 exit_url_length;` — Length of the exit_url string (0 for none)

### MemorizeSpell_Struct L428

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 16 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L428-L433)

- `+0` `uint32 slot;` — Spot in the spell book/memorized slot
- `+4` `int32 spell_id;` — Spell id (200 or c8 is minor healing, etc)
- `+8` `uint32 scribing;` — 1 if memorizing a spell, set to 0 if scribing to book, 2 if un-memming
- `+12` `uint32 reduction;` — lower reuse

### MercenaryAssign_Struct L6238

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L6238-L6243)

- `+0` `uint32 MercEntityID;` — Seen 0 (no merc spawned) or 615843841 and 22779137
- `+4` `uint32 MercUnk01;`
- `+8` `uint32 MercUnk02;`

### MercenaryCommand_Struct L6258

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L6258-L6262)

- `+0` `uint32 MercCommand;` — Seen 0 (zone in with no merc or suspended), 1 (dismiss merc), 5 (normal state), 36 (zone in with merc)
- `+4` `int32 Option;` — Seen -1 (zone in with no merc), 0 (setting to passive stance), 1 (normal or setting to balanced stance)

### MercenaryCostUpdate_Struct L6328

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 16 B ([asserted sizeof](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L6345)) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L6328-L6333)

- `+0` `uint32 PurchaseGold;`
- `+4` `uint32 PurchaseAlternate;`
- `+8` `uint32 UpkeepGold;`
- `+12` `uint32 UpkeepAlternate;`

### MercenaryCurrencyMessage_Struct L6334

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 9 B ([asserted sizeof](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L6346)) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L6334-L6339)

- `uint8 Plural;`
- `uint8 Unknown001[3];` — Not consumed by the matching handler; emit zero.
- `uint32 CurrencyID;` — 0 falls back to the current mercenary currency ID.
- `char Prefix[1];` — Variable NUL-terminated prefix; client appends currency name.

### MercenaryData_Struct L6194

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L6194-L6215)

Referenced by: [OP_MercenaryDataUpdate](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Expeditions-Mercenaries#op_mercenarydataupdate)

- `uint32 MercID;` — ID unique to each type of mercenary (probably a DB id) - (if 1, do not send MercenaryData_Struct - No merc hired)
- `uint32 MercType;` — From dbstr_us.txt - Apprentice (330000100), Journeyman (330000200), Master (330000300)
- `uint32 MercSubType;` — From dbstr_us.txt - 330020105^23^Race: Guktan&lt;br&gt;Type: Healer&lt;br&gt;Confidence: High&lt;br&gt;Proficiency: Apprentice, Tier V...
- `uint32 PurchaseCost;` — Purchase Cost (in gold)
- `uint32 UpkeepCost;` — Upkeep Cost (in gold)
- `uint32 Status;` — Required Account Status (Free = 0, Silver = 1, Gold = 2) at merchants - Seen 0 (suspended) or 1 (unsuspended) on hired mercs ?
- `uint32 AltCurrencyCost;` — Alternate Currency Purchase Cost? (all seen costs show N/A Bayle Mark) - Seen 0
- `uint32 AltCurrencyUpkeep;` — Alternate Currency Upkeep Cost? (all seen costs show 1 Bayle Mark) - Seen 1
- `uint32 AltCurrencyType;` — Alternate Currency Type? - 19^17^Bayle Mark^0 - Seen 19
- `uint8 MercUnk01;` — Unknown (always see 0)
- `int32 TimeLeft;` — Unknown (always see -1 at merchant) - Seen 900000 (15 minutes in ms for newly hired merc)
- `uint32 MerchantSlot;` — Merchant Slot? Increments, but not always by 1 - May be for Merc Window Options (Seen 5, 36, 1 for active mercs)?
- `uint32 MercUnk02;` — Unknown (normally see 1, but sometimes 2 or 0)
- `uint32 StanceCount;` — Iterations of MercenaryStance_Struct - Normally 2 to 4 seen
- `int32 MercUnk03;` — Unknown (always 0 at merchant) - Seen on active merc: 93 a4 03 77, b8 ed 2f 26, 88 d5 8b c3, and 93 a4 ad 77
- `uint8 MercUnk04;` — Seen 1
- `char MercName[64];` — Null Terminated Mercenary Name (00 at merchants)
- `MercenaryStance_Struct Stances[MAX_MERC_STANCES];` — Count Varies, but hard set to 2 for now - From dbstr_us.txt - 1^24^Passive^0, 2^24^Balanced^0, etc (1 to 9 as of April 2012)
- `uint32 MercUnk05;` — Seen 1 - Extra Merc Data field that differs from MercenaryListEntry_Struct
