[Protocol home](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Protocol) · [Opcode index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcode-Index) · [Layout index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layout-Index) · [Serialized formats](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Wire-Formats)

## Shared packet types · GuildInformationActions to GuildTributeSaveActive_Struct

Fields are shown in declaration order. Unknown fields retain their source names.

### GuildInformationActions L1925

Enum · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L1925-L1932)

- `GuildUpdateURL = 0`
- `GuildUpdateChannel = 1`
- `GuildUpdateAchievement = 3`
- `GuildUpdateRanks = 4`
- `GuildUpdatePermissions = 5`

### GuildInviteAccept_Struct L1889

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 136 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L1889-L1894)

- `+0` `char inviter[64];`
- `+64` `char new_member[64];`
- `+128` `uint32 response;`
- `+132` `uint32 guild_id;`

### GuildJoin_Struct L1878

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 92 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L1878-L1888)

- `+0` `uint32 guild_id;`
- `+4` `uint32 unknown04;`
- `+8` `uint32 level;`
- `+12` `uint32 class_;`
- `+16` `uint32 rank;` — 0 member, 1 officer, 2 leader
- `+20` `uint32 zoneid;`
- `+24` `uint32 unknown24;`
- `+28` `char name[64];`

### GuildMakeLeader_Struct L4000

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 128 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4000-L4003)

- `+0` `char requestor[64];`
- `+64` `char new_leader[64];`

### GuildManageBanker_Struct L1934

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 136 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L1934-L1939)

- `+0` `uint32 unknown0;`
- `+4` `char myname[64];`
- `+68` `char member[64];`
- `+132` `uint32 enabled;`

### GuildManageRemove_Struct L1895

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 68 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L1895-L1898)

- `+0` `uint32 guildeqid;`
- `+4` `char member[64];`

### GuildManageStatus_Struct L1871

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 76 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L1871-L1876)

- `+0` `uint32 guild_id;`
- `+4` `uint32 oldrank;`
- `+8` `uint32 newrank;`
- `+12` `char name[64];`

### GuildMemberAdd_Struct L1780

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 104 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L1780-L1792)

- `+0` `uint32 guild_id;`
- `+4` `uint32 unknown04;`
- `+8` `uint32 unknown08;`
- `+12` `uint32 unknown12;`
- `+16` `uint32 level;`
- `+20` `uint32 class_;`
- `+24` `uint32 rank_;`
- `+28` `uint32 guild_show;`
- `+32` `uint32 zone_id;`
- `+36` `uint32 last_on;`
- `+40` `char player_name[64];`

### GuildMemberDelete_Struct L1837

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 68 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L1837-L1840)

- `+0` `uint32 guild_id;`
- `+4` `char player_name[64];`

### GuildMemberDetails_Struct L1829

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 80 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L1829-L1835)

- `+0` `uint32 guild_id;`
- `+4` `char player_name[64];`
- `+68` `uint32 zone_id;`
- `+72` `uint32 last_on;`
- `+76` `uint32 offline_mode;` — 1 Offline

### GuildMemberLevel_Struct L1794

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 72 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L1794-L1798)

- `+0` `uint32 guild_id;`
- `+4` `char player_name[64];`
- `+68` `uint32 level;`

### GuildMemberLevelUpdate_Struct L3866

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 72 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3866-L3870)

- `+0` `uint32 guild_id;`
- `+4` `char member_name[64];`
- `+68` `uint32 level;` — not sure

### GuildMemberPublicNote_Struct L1808

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 324 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L1808-L1812)

- `+0` `uint32 guild_id;`
- `+4` `char player_name[64];`
- `+68` `char public_note[256];` — RoF2 256

### GuildMemberRank_Struct L1800

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 80 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L1800-L1806)

- `+0` `uint32 guild_id;`
- `+4` `uint32 rank_;`
- `+8` `char player_name[64];`
- `+72` `uint32 alt_banker;` — Banker/Alt bit 00 - none 10 - Alt 11 - Alt and Banker 01 - Banker. Banker not functional for RoF2+
- `+76` `uint32 offline;`

### GuildMemberUpdate_Struct L3857

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 76 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3857-L3864)

Referenced by: [OP_GuildMemberUpdate](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Achievements-Guild-GM#op_guildmemberupdate)

- `+0` `uint32 GuildID;`
- `+4` `char MemberName[64];`
- `+68` `uint16 ZoneID;`
- `+70` `uint16 InstanceID;` — speculated
- `+72` `uint32 LastSeen;` — unix timestamp

### GuildMOTD_Struct L3902

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 648 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3902-L3908)

- `+0` `uint32 unknown0;`
- `+4` `char name[64];`
- `+68` `char setby_name[64];`
- `+132` `uint32 unknown132;`
- `+136` `char motd[512];`

### GuildPermission_Struct L3943

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 92 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3943-L3950)

- `+0` `uint32 Action;` — 5 = Update function permission
- `+4` `char Unknown0004[76];` — not used
- `+80` `uint32 rank;` — the rank that is being changed
- `+84` `uint32 function_id;` — the id of the guild function
- `+88` `uint32 value;` — 1 is on, 0 is off

### GuildPromoteStruct L5524

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 136 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5524-L5530)

- `+0` `char target[64];`
- `+64` `char name[64];`
- `+128` `uint32 rank;`
- `+132` `uint32 myrank;`

### GuildRemoveStruct L3993

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 136 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3993-L3998)

- `+0` `char target[64];`
- `+64` `char name[64];`
- `+128` `uint32 unknown128;`
- `+132` `uint32 leaderstatus;`

### GuildRenameGuild_Struct L1818

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 68 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L1818-L1821)

- `+0` `uint32 guild_id;`
- `+4` `char new_guild_name[64];`

### GuildRenameMember_Struct L1823

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 132 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L1823-L1827)

- `+0` `uint32 guild_id;`
- `+4` `char player_name[64];`
- `+68` `char new_player_name[64];`

### GuildSetRank_Struct L1943

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 80 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L1943-L1951)

Referenced by: [OP_SetGuildRank](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Achievements-Guild-GM#op_setguildrank)

- `+0` `uint32 Unknown00;`
- `+4` `uint32 Unknown04;`
- `+8` `uint32 rank;`
- `+12` `char member_name[64];`
- `+76` `uint32 banker;`

### GuildsList_Struct L1738

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L1738-L1741)

- `uint8 head[64];` — First on guild list seems to be empty...
- `GuildsListEntry_Struct Guilds[MAX_NUMBER_GUILDS];`

### GuildsListEntry_Struct L1733

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 64 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L1733-L1735)

- `+0` `char name[64];`

### GuildsListMessaging_Struct L1757

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L1757-L1773)

Referenced by: [OP_GuildsList](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-World#op_guildslist)

- `char header[64];`
- `uint32 no_of_guilds;`
- `uint32 string_length;`
- `std::vector<GuildsListMessagingEntry_Struct> guild_detail;`

### GuildsListMessagingEntry_Struct L1743

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L1743-L1755)

- `uint32 guild_id;`
- `std::string guild_name;`

### GuildStatus_Struct L3981

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 136 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3981-L3985)

Referenced by: [OP_GuildStatus](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Achievements-Guild-GM#op_guildstatus)

- `+0` `char Name[64];`
- `+64` `uint8 Unknown064[72];`

### GuildTributeAbility_Struct L4130

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4130-L4133)

- `uint32 guild_id;`
- `GuildTributeAbilityDetail_Struct ability;`

### GuildTributeAbilityDetail_Struct L4122

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4122-L4128)

- `uint32 tribute_id;` — backwards byte order!
- `uint32 tier_count;` — backwards byte order!
- `TributeLevel_Struct tiers[MAX_TRIBUTE_TIERS];`
- `uint32 unknown132;`
- `char name[0];`

### GuildTributeDonateItemReply_Struct L4229

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 24 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4229-L4238)

Referenced by: [OP_GuildTributeDonateItem](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Groups-Adventures#op_guildtributedonateitem)

- `+0` `uint32 type;`
- `+4` `uint16 slot;`
- `+6` `uint16 sub_index;`
- `+8` `uint16 aug_index;`
- `+10` `uint16 unknown10;`
- `+12` `uint32 quantity;`
- `+16` `uint32 unknown20;`
- `+20` `uint32 favor;`

### GuildTributeDonateItemRequest_Struct L4215

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 36 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4215-L4227)

Referenced by: [OP_GuildTributeDonateItem](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Groups-Adventures#op_guildtributedonateitem)

- `+0` `uint32 type;`
- `+4` `uint16 slot;`
- `+6` `uint16 sub_index;`
- `+8` `uint16 aug_index;`
- `+10` `uint16 unknown10;`
- `+12` `uint32 quantity;`
- `+16` `uint32 tribute_master_id;`
- `+20` `uint32 unknown20;`
- `+24` `uint32 guild_id;`
- `+28` `uint32 unknown28;`
- `+32` `uint32 unknown32;`

### GuildTributeDonatePlatReply_Struct L4248

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4248-L4252)

- `+0` `uint32 quantity;`
- `+4` `uint32 unknown4;`
- `+8` `uint32 favor;`

### GuildTributeDonatePlatRequest_Struct L4240

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 20 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4240-L4246)

- `+0` `uint32 quantity;`
- `+4` `uint32 tribute_master_id;`
- `+8` `uint32 unknown08;`
- `+12` `uint32 guild_id;`
- `+16` `uint32 unknown16;`

### GuildTributeFavorTimer_Struct L4190

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 16 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4190-L4195)

Referenced by: [OP_GuildTributeFavorAndTimer](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Groups-Adventures#op_guildtributefavorandtimer)

- `+0` `uint32 guild_id;`
- `+4` `uint32 guild_favor;`
- `+8` `uint32 tribute_timer;`
- `+12` `uint32 trophy_timer;`

### GuildTributeModifyBenefits_Struct L4149

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 80 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4149-L4159)

- `+0` `uint32 command;`
- `+4` `uint32 data;`
- `+8` `char unknown8[12];`
- `+20` `uint32 tribute_master_id;`
- `+24` `uint32 tribute_id_1;`
- `+28` `uint32 tribute_id_2;`
- `+32` `uint32 tribute_id_1_tier;`
- `+36` `uint32 tribute_id_2_tier;`
- `+40` `char unknown[40];`

### GuildTributeOptInOutReply_Struct L4169

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 88 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4169-L4177)

Referenced by: [OP_GuildOptInOut](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Groups-Adventures#op_guildoptinout)

- `+0` `uint32 guild_id;`
- `+4` `char player_name[64];`
- `+68` `uint32 tribute_toggle;` — 0 off 1 on
- `+72` `uint32 tribute_trophy_toggle;` — 0 off 1 on not yet implemented
- `+76` `uint32 no_donations;`
- `+80` `uint32 time;`
- `+84` `uint32 command;`

### GuildTributeOptInOutReq_Struct L4161

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 80 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4161-L4167)

- `+0` `uint32 guild_id;`
- `+4` `uint32 tribute_toggle;`
- `+8` `char player[64];`
- `+72` `uint32 command;`
- `+76` `uint32 tribute_master_id;`

### GuildTributeSaveActive_Struct L4179

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 48 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4179-L4188)

- `+0` `uint32 command;`
- `+4` `char unknown04[16];`
- `+20` `uint32 master_tribute_id;`
- `+24` `uint32 tribute_id_1;`
- `+28` `uint32 tribute_id_2;`
- `+32` `uint32 tribute_1_tier;`
- `+36` `uint32 tribute_2_tier;`
- `+40` `char unknown40[8];`
