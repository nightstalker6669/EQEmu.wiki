[Protocol home](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Protocol) · [Opcode index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcode-Index) · [Layout index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layout-Index) · [Serialized formats](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Wire-Formats)

## Shared packet types · GMSearchCorpse_Struct to GuildDemoteStruct

Fields are shown in declaration order. Unknown fields retain their source names.

### GMSearchCorpse_Struct L5479

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 132 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5479-L5484)

- `+0` `char Unknown000[64];`
- `+64` `char Name[64];`
- `+128` `uint32 Unknown128;`

### GMSkillChange_Struct L635

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L635-L642)

- `+0` `uint16 npcid;`
- `+2` `uint8 unknown1[2];` — something like PC_ID, but not really. stays the same thru the session though
- `+4` `uint16 skillbank;` — 0 if normal skills, 1 if languages
- `+6` `uint8 unknown2[2];`
- `+8` `uint16 skill_id;`
- `+10` `uint8 unknown3[2];`

### GMSummon_Struct L1968

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 152 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L1968-L1977)

- `+0` `char charname[64];`
- `+64` `char gmname[64];`
- `+128` `uint32 success;`
- `+132` `uint32 zoneID;`
- `+136` `float y;`
- `+140` `float x;`
- `+144` `float z;`
- `+148` `uint32 unknown2;` — E0 E0 56 00

### GMToggle_Struct L5069

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 68 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5069-L5072)

- `+0` `uint8 unknown0[64];`
- `+64` `uint32 toggle;`

### GMTrainee_Struct L619

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L619-L626)

- `uint32 npcid;`
- `uint32 playerid;`
- `uint32 skills[PACKET_SKILL_ARRAY_SIZE];`
- `uint8 unknown408[40];`

### GMTrainEnd_Struct L628

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L628-L633)

- `+0` `uint32 npcid;`
- `+4` `uint32 playerid;`

### GMTrainSkillConfirm_Struct L644

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 73 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L644-L650)

Referenced by: [OP_GMTrainSkillConfirm](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General#op_gmtrainskillconfirm)

- `+0` `uint32 SkillID;`
- `+4` `uint32 Cost;`
- `+8` `uint8 NewSkill;` — Set to 1 for 'You have learned the basics' message.
- `+9` `char TrainerName[64];`

### GMZoneRequest_Struct L1955

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 88 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L1955-L1966)

Referenced by: [OP_GMZoneRequest](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Achievements-Guild-GM#op_gmzonerequest)

- `+0` `char charname[64];`
- `+64` `uint32 zone_id;`
- `+68` `float x;`
- `+72` `float y;`
- `+76` `float z;`
- `+80` `float heading;`
- `+84` `uint32 success;` — 0 if command failed, 1 if succeeded?

### GroundSpawn L4043

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4043-L4056)

- `uint32 database_id = 0;` — Server-side content row.
- `float max_x = 0.0f;`
- `float max_y = 0.0f;`
- `float min_x = 0.0f;`
- `float min_y = 0.0f;`
- `float max_z = 0.0f;`
- `float heading = 0.0f;`
- `std::string name = std::string();`
- `uint32 item_id = 0;`
- `uint32 max_allowed = 1;`
- `uint32 respawn_timer = 1;`
- `bool fix_z = true;`

### GroundSpawns L4058

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4058-L4061)

- `static constexpr uint32 kMaxSpawns = 64;`
- `struct GroundSpawn spawn[kMaxSpawns];`

### GroupCancel_Struct L2509

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 129 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2509-L2513)

Referenced by: [OP_GroupCancelInvite](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Groups-Adventures#op_groupcancelinvite)

- `+0` `char name1[64];`
- `+64` `char name2[64];`
- `+128` `uint8 toggle;`

### GroupFollow_Struct L2555

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 132 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2555-L2560)

- `+0` `char name1[64];` — inviter
- `+64` `char name2[64];` — invitee
- `+128` `uint32 unknown0128;`

### GroupGeneric_Struct L2504

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 128 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2504-L2507)

Referenced by: [OP_GroupDisband](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Groups-Adventures#op_groupdisband), [OP_GroupFollow](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Groups-Adventures#op_groupfollow), [OP_GroupFollow2](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Groups-Adventures#op_groupfollow2), [OP_GroupInvite](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Groups-Adventures#op_groupinvite)

- `+0` `char name1[64];`
- `+64` `char name2[64];`

### GroupInvite_Struct L5074

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 128 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5074-L5078)

Referenced by: [OP_GroupInvite](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Groups-Adventures#op_groupinvite)

- `+0` `char invitee_name[64];`
- `+64` `char inviter_name[64];`

### GroupJoin_Struct L2533

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2533-L2542)

Referenced by: [OP_GroupUpdate](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Groups-Adventures#op_groupupdate)

- `uint32 action;`
- `char yourname[64];`
- `char membername[64];`
- `GroupLeadershipAA_Struct leader_aas;`
- `uint8 unknown196[196];`
- `uint32 NPCMarkerID;` — EntityID of player delegated MarkNPC ability
- `uint8 unknown396[56];`

### GroupLeaderChange_Struct L2563

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 148 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2563-L2568)

- `+0` `char Unknown000[64];`
- `+64` `char LeaderName[64];`
- `+128` `char Unknown128[20];`

### GroupLeadershipAA_Struct L809

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L809-L831)

- [GroupLeadershipAA_Struct anonymous union at L810](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-07#groupleadershipaa_struct-anonymous-union-at-l810-l810)

### GroupLeadershipAA_Struct anonymous union at L810 L810

Union · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L810-L830)

- [Anonymous struct at L811](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-02#anonymous-struct-at-l811-l811)
- `uint32 ranks[MAX_GROUP_LEADERSHIP_AA_ARRAY];`

### GroupLeadershipAAUpdate_Struct L2545

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2545-L2553)

Referenced by: [OP_GroupUpdate](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Groups-Adventures#op_groupupdate)

- `uint32 Unknown000;` — GroupID or Leader EntityID ?
- `GroupLeadershipAA_Struct LeaderAAs;`
- `uint32 Unknown068[49];` — Was 63
- `uint32 NPCMarkerID;`
- `uint32 Unknown268[13];`

### GroupLFPMemberEntry L5350

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 72 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5350-L5356)

- `+0` `char Name[64];`
- `+64` `uint16 Class;`
- `+66` `uint16 Level;`
- `+68` `uint16 Zone;`
- `+70` `uint16 GuildID;`

### GroupMakeLeader_Struct L5892

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 456 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5892-L5899)

- `+0` `uint32 Unknown000;`
- `+4` `char CurrentLeader[64];`
- `+68` `char NewLeader[64];`
- `+132` `char Unknown072[324];`

### GroupMentor_Struct L2570

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2570-L2574)

- `int percent;`
- `char name[64];`

### GroupRole_Struct L5649

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 148 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5649-L5660)

- `+0` `char Name1[64];`
- `+64` `char Name2[64];`
- `+128` `uint32 Unknown128;`
- `+132` `uint32 Unknown132;`
- `+136` `uint32 Unknown136;`
- `+140` `uint32 RoleNumber;`
- `+144` `uint8 Toggle;`
- `+145` `uint8 Unknown145[3];`

### GroupUpdate2_Struct L2522

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2522-L2532)

Referenced by: [OP_GroupUpdate](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Groups-Adventures#op_groupupdate)

- `uint32 action;`
- `char yourname[64];`
- `char membername[5][64];`
- `char leadersname[64];`
- `GroupLeadershipAA_Struct leader_aas;`
- `uint8 unknown580[196];`
- `uint32 NPCMarkerID;` — EntityID of player delegated MarkNPC ability
- `uint8 unknown780[56];`

### GroupUpdate_Struct L2515

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 452 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2515-L2520)

- `+0` `uint32 action;`
- `+4` `char yourname[64];`
- `+68` `char membername[5][64];`
- `+388` `char leadersname[64];`

### GroupUpdateLeaderAA_Struct L4880

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4880-L4885)

- `char Unknown000[64];`
- `GroupLeadershipAA_Struct LeaderAAs;`
- `char unknown128[128];`

### GuildBankAck_Struct L5503

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5503-L5507)

- `+0` `uint32 Action;`
- `+4` `uint32 Unknown04;`

### GuildBankClear_Struct L5627

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 16 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5627-L5633)

- `+0` `uint32 Action;`
- `+4` `uint32 Unknown04;`
- `+8` `uint32 DepositAreaCount;`
- `+12` `uint32 MainAreaCount;`

### GuildBankDepositAck_Struct L5509

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5509-L5514)

- `+0` `uint32 Action;`
- `+4` `uint32 Unknown04;`
- `+8` `uint32 Fail;` — 1 = Fail, 0 = Success

### GuildBankItemListEntry_Struct L5614

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 211 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5614-L5625)

- `+0` `uint8 vaild;`
- `+1` `uint32 permissions;`
- `+5` `char whofor[64];`
- `+69` `char donator[64];`
- `+133` `uint32 item_id;`
- `+137` `uint32 item_icon;`
- `+141` `uint32 quantity;`
- `+145` `uint8 allow_merge;` — 1 here for non-full stacks
- `+146` `uint8 usable;`
- `+147` `char item_name[64];`

### GuildBankItemUpdate_Struct L5564

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5564-L5610)

Referenced by: [OP_GuildBank](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Achievements-Guild-GM#op_guildbank)

- `uint32 action;`
- `uint32 unknown004;`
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
- `uint16 unknown226;`

### GuildBankPermissions_Struct L5532

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 84 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5532-L5541)

Referenced by: [OP_GuildBank](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Achievements-Guild-GM#op_guildbank)

- `+0` `uint32 Action;`
- `+4` `uint32 Unknown04;`
- `+8` `uint16 SlotID;`
- `+10` `uint16 Unknown10;` — Saw 1, probably indicating it is the main area rather than deposits
- `+12` `uint32 ItemID;`
- `+16` `uint32 Permissions;`
- `+20` `char MemberName[64];`

### GuildBankPromote_Struct L5516

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 16 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5516-L5522)

Referenced by: [OP_GuildBank](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Achievements-Guild-GM#op_guildbank)

- `+0` `uint32 Action;`
- `+4` `uint32 Unknown04;`
- `+8` `uint32 Slot;`
- `+12` `uint32 Slot2;` — Always appears to be the same as Slot for Action code 3

### GuildBankViewItem_Struct L5543

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 20 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5543-L5551)

Referenced by: [OP_GuildBank](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Achievements-Guild-GM#op_guildbank)

- `+0` `uint32 Action;`
- `+4` `uint32 Unknown04;`
- `+8` `uint16 SlotID;` — 0 = Deposit area, 1 = Main area
- `+10` `uint16 Area;`
- `+12` `uint32 Unknown12;`
- `+16` `uint32 Unknown16;`

### GuildBankWithdrawItem_Struct L5553

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 20 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5553-L5562)

Referenced by: [OP_GuildBank](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Achievements-Guild-GM#op_guildbank)

- `+0` `uint32 Action;`
- `+4` `uint32 Unknown04;`
- `+8` `uint16 SlotID;`
- `+10` `uint16 Area;`
- `+12` `uint32 Unknown12;`
- `+16` `uint32 Quantity;`

### GuildCommand_Struct L1899

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 136 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L1899-L1905)

Referenced by: [OP_GuildRemove](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Achievements-Guild-GM#op_guildremove)

- `+0` `char othername[64];`
- `+64` `char myname[64];`
- `+128` `uint16 guildeqid;`
- `+130` `uint8 unknown[2];` — for guildinvite all 0's, for remove 0=0x56, 2=0x02
- `+132` `uint32 officer;`

### GuildDelete_Struct L1814

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 4 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L1814-L1816)

- `+0` `uint32 guild_id;`

### GuildDemoteStruct L3987

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 132 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3987-L3991)

Referenced by: [OP_GuildDemote](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Achievements-Guild-GM#op_guilddemote)

- `+0` `char name[64];`
- `+64` `char target[64];`
- `+128` `uint32 rank;`
