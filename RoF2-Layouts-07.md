[Protocol home](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Protocol) · [Opcode index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcode-Index) · [Layout index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layout-Index) · [Serialized formats](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Wire-Formats)

## RoF2 patch layouts · GMTrainEnd_Struct to GuildMakeLeader

Fields are shown in declaration order. Unknown fields retain their source names.

### GMTrainEnd_Struct L820

Struct · Source-defined layout · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L820-L825)

- `+0` `uint32 npcid;`
- `+4` `uint32 playerid;`

### GMTrainSkillConfirm_Struct L837

Struct · Source-defined layout · 76 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L837-L844)

Referenced by: [OP_GMTrainSkillConfirm](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General#op_gmtrainskillconfirm)

- `+0` `uint32 SkillID;`
- `+4` `uint32 Cost;`
- `+8` `uint8 NewSkill;` — Set to 1 for 'You have learned the basics' message.
- `+9` `char TrainerName[64];`
- `+73` `uint8 Unknown073[3];`

### GMZoneRequest_Struct L2108

Struct · Source-defined layout · 88 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2108-L2119)

- `+0` `char charname[64];`
- `+64` `uint32 zone_id;`
- `+68` `float x;`
- `+72` `float y;`
- `+76` `float z;`
- `+80` `float heading;`
- `+84` `uint32 success;` — 0 if command failed, 1 if succeeded?

### GroundSpawn L3822

Struct · Source-defined layout · 52 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3822-L3833)

- `+0` `float max_x;`
- `+4` `float max_y;`
- `+8` `float min_x;`
- `+12` `float min_y;`
- `+16` `float max_z;`
- `+20` `float heading;`
- `+24` `char name[16];`
- `+40` `uint32 item;`
- `+44` `uint32 max_allowed;`
- `+48` `uint32 respawntimer;`

### GroundSpawns L3834

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3834-L3836)

- `struct GroundSpawn spawn[50];` — Assigned max number to allow

### GroupCancel_Struct L2587

Struct · Source-defined layout · 152 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2587-L2593)

Referenced by: [OP_GroupCancelInvite](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Groups-Adventures#op_groupcancelinvite)

- `+0` `char name1[64];`
- `+64` `char name2[64];`
- `+128` `uint8 unknown128[20];`
- `+148` `uint32 toggle;`

### GroupFollow_Struct L2648

Struct · Source-defined layout · 152 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2648-L2658)

Referenced by: [OP_GroupFollow](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Groups-Adventures#op_groupfollow), [OP_GroupFollow2](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Groups-Adventures#op_groupfollow2)

- `+0` `char name1[64];` — inviter
- `+64` `char name2[64];` — invitee
- `+128` `uint32 unknown0128;` — Seen 0
- `+132` `uint32 unknown0132;` — Group ID or member level?
- `+136` `uint32 unknown0136;` — Maybe Voice Chat Channel or Group ID?
- `+140` `uint32 unknown0140;` — Seen 0
- `+144` `uint32 unknown0144;` — Seen 0
- `+148` `uint32 unknown0148;`

### GroupGeneric_Struct L2576

Struct · Source-defined layout · 148 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2576-L2585)

Referenced by: [OP_GroupDisband](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Groups-Adventures#op_groupdisband), [OP_GroupUpdate](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Groups-Adventures#op_groupupdate)

- `+0` `char name1[64];`
- `+64` `char name2[64];`
- `+128` `uint32 unknown0128;`
- `+132` `uint32 unknown0132;`
- `+136` `uint32 unknown0136;`
- `+140` `uint32 unknown0140;`
- `+144` `uint32 unknown0144;`

### GroupInvite_Struct L2565

Struct · Source-defined layout · 148 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2565-L2574)

Referenced by: [OP_GroupInvite](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Groups-Adventures#op_groupinvite)

- `+0` `char invitee_name[64];`
- `+64` `char inviter_name[64];`
- `+128` `uint32 unknown0128;`
- `+132` `uint32 unknown0132;`
- `+136` `uint32 unknown0136;`
- `+140` `uint32 unknown0140;`
- `+144` `uint32 unknown0144;`

### GroupJoin_Struct L2638

Struct · Source-defined layout · 148 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2638-L2646)

Referenced by: [OP_GroupUpdate](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Groups-Adventures#op_groupupdate)

- `+0` `char owner_name[64];`
- `+64` `char membername[64];`
- `+128` `uint8 merc;`
- `+129` `uint8 padding129[3];`
- `+132` `uint32 level;`
- `+136` `uint8 unknown136[12];` — group ID most likely in here judging from like captures (unused by client)

### GroupJoin_Struct_Live L2628

Struct · Source-defined layout · 31 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2628-L2636)

- `+0` `uint32 unknown0000;` — Matches unknown0136 from GroupFollow_Struct
- `+4` `uint32 action;`
- `+8` `uint8 unknown0008[5];` — Seen 0
- `+13` `uint8 unknown0013[3];` — Seen 0
- `+16` `uint32 unknown0016;` — Matches unknown0132 from GroupFollow_Struct
- `+20` `uint8 unknown0020[11];` — Seen 0

### GroupLeadershipAA_Struct L997

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L997-L1019)

- [GroupLeadershipAA_Struct anonymous union at L998](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-07#groupleadershipaa_struct-anonymous-union-at-l998-l998)

### GroupLeadershipAA_Struct anonymous union at L998 L998

Union · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L998-L1018)

- [Anonymous struct at L999](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-02#anonymous-struct-at-l999-l999)
- `uint32 ranks[MAX_GROUP_LEADERSHIP_AA_ARRAY];`

### GroupMembers_Struct L2620

Struct · Source-defined layout · 22 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2620-L2626)

- `+0` `uint32 membernumber;` — Guess - number of member in the group (0 to 5?)
- `+4` `uint8 unknown001[3];` — Seen 0
- `+7` `uint32 memberlevel;` — Guess
- `+11` `uint8 unknown002[11];` — Seen 0

### GroupUpdate2_Struct L2603

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2603-L2611)

- `uint32 action;`
- `char yourname[64];`
- `char membername[5][64];`
- `char leadersname[64];`
- `GroupLeadershipAA_Struct leader_aas;`
- `uint8 unknown[252];` — Titanium uses [188] here

### GroupUpdate_Struct L2595

Struct · Source-defined layout · 452 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2595-L2601)

- `+0` `uint32 action;`
- `+4` `char yourname[64];`
- `+68` `char membername[5][64];`
- `+388` `char leadersname[64];`

### GroupUpdate_Struct_Live L2613

Struct · Source-defined layout · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2613-L2618)

- `+0` `uint32 groupid;` — Guess - Matches unknown0136 from GroupFollow_Struct
- `+4` `uint32 totalmembers;` — Guess

### GuildBankAck_Struct L1910

Struct · Source-defined layout · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L1910-L1915)

- `+0` `uint32 Action;`
- `+4` `uint32 Unknown04;`
- `+8` `uint32 Unknown08;`

### GuildBankClear_Struct L2007

Struct · Source-defined layout · 20 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2007-L2014)

- `+0` `uint32 Action;`
- `+4` `uint32 Unknown04;`
- `+8` `uint32 Unknown08;`
- `+12` `uint32 DepositAreaCount;`
- `+16` `uint32 MainAreaCount;`

### GuildBankDepositAck_Struct L1917

Struct · Source-defined layout · 16 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L1917-L1923)

- `+0` `uint32 Action;`
- `+4` `uint32 Unknown04;`
- `+8` `uint32 Unknown08;`
- `+12` `uint32 Fail;` — 1 = Fail, 0 = Success

### GuildBankItemUpdate_Struct L1970

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L1970-L2005)

Referenced by: [OP_GuildBank](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Achievements-Guild-GM#op_guildbank)

- `uint32 action;`
- `uint32 not_used004;` — disassemble of client did not use this
- `uint32 not_used008;` — disassemble of client did not use this
- `uint16 slot_id;`
- `uint16 area;`
- `uint32 display;`
- `uint32 item_id;`
- `uint32 icon_id;`
- `uint32 quantity;`
- `uint32 permissions;`
- `uint8 allow_merge;`
- `uint8 is_useable;` — Used in conjunction with the Public-if-useable permission.
- `char item_name[64];`
- `char donator[64];`
- `char who_for[64];`

### GuildBankPermissions_Struct L1935

Struct · Source-defined layout · 88 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L1935-L1945)

Referenced by: [OP_GuildBank](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Achievements-Guild-GM#op_guildbank)

- `+0` `uint32 Action;`
- `+4` `uint32 Unknown04;`
- `+8` `uint32 Unknown08;`
- `+12` `uint16 SlotID;`
- `+14` `uint16 Unknown10;` — Saw 1, probably indicating it is the main area rather than deposits
- `+16` `uint32 ItemID;`
- `+20` `uint32 Permissions;`
- `+24` `char MemberName[64];`

### GuildBankPromote_Struct L1925

Struct · Source-defined layout · 24 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L1925-L1933)

Referenced by: [OP_GuildBank](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Achievements-Guild-GM#op_guildbank)

- `+0` `uint32 Action;`
- `+4` `uint32 Unknown04;`
- `+8` `uint32 Unknown08;`
- `+12` `uint32 Slot;`
- `+16` `uint32 Slot2;` — Always appears to be the same as Slot for Action code 3
- `+20` `uint32 unknown20;`

### GuildBankViewItem_Struct L1947

Struct · Source-defined layout · 24 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L1947-L1956)

Referenced by: [OP_GuildBank](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Achievements-Guild-GM#op_guildbank)

- `+0` `uint32 Action;`
- `+4` `uint32 Unknown04;`
- `+8` `uint32 Unknown08;`
- `+12` `uint16 SlotID;` — 0 = Deposit area, 1 = Main area
- `+14` `uint16 Area;`
- `+16` `uint32 Unknown12;`
- `+20` `uint32 Unknown16;`

### GuildBankWithdrawItem_Struct L1958

Struct · Source-defined layout · 24 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L1958-L1968)

Referenced by: [OP_GuildBank](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Achievements-Guild-GM#op_guildbank)

- `+0` `uint32 Action;`
- `+4` `uint32 Unknown04;`
- `+8` `uint32 Unknown08;`
- `+12` `uint16 SlotID;`
- `+14` `uint16 Area;`
- `+16` `uint32 Unknown12;`
- `+20` `uint32 Quantity;`

### GuildCommand_Struct L2096

Struct · Source-defined layout · 140 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2096-L2104)

Referenced by: [OP_GuildRemove](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Achievements-Guild-GM#op_guildremove)

- `+0` `char othername[64];`
- `+64` `char myname[64];`
- `+128` `uint16 guildeqid;`
- `+130` `uint8 unknown[2];` — for guildinvite all 0's, for remove 0=0x56, 2=0x02
- `+132` `uint32 officer;`
- `+136` `uint32 unknown136;` — New in RoF2

### GuildDemoteStruct L3778

Struct · Source-defined layout · 132 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3778-L3783)

Referenced by: [OP_GuildDemote](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Achievements-Guild-GM#op_guilddemote)

- `+0` `char name[64];`
- `+64` `char target[64];`
- `+128` `uint32 rank;` — New in RoF2

### GuildInviteAccept_Struct L2086

Struct · Source-defined layout · 136 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2086-L2091)

- `+0` `char inviter[64];`
- `+64` `char newmember[64];`
- `+128` `uint32 response;`
- `+132` `uint32 guildeqid;`

### GuildJoin_Struct L2075

Struct · Source-defined layout · 92 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2075-L2085)

- `+0` `uint32 guild_id;`
- `+4` `uint32 unknown04;`
- `+8` `uint32 level;`
- `+12` `uint32 class_;`
- `+16` `uint32 rank;` — 0 member, 1 officer, 2 leader
- `+20` `uint32 zoneid;`
- `+24` `uint32 unknown24;`
- `+28` `char name[64];`

### GuildMakeLeader L3794

Struct · Source-defined layout · 128 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3794-L3797)

- `+0` `char name[64];`
- `+64` `char target[64];`
