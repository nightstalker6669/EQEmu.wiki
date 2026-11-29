[Protocol home](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Protocol) · [Opcode index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcode-Index) · [Layout index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layout-Index) · [Serialized formats](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Wire-Formats)

## Shared packet types · GuildTributeSelectReply_Struct to ItemViewRequest_Struct

Fields are shown in declaration order. Unknown fields retain their source names.

### GuildTributeSelectReply_Struct L4142

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 13 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4142-L4147)

- `+0` `uint32 tribute_id;`
- `+4` `uint32 tier;`
- `+8` `uint32 tribute_id2;`
- `+12` `char description;`

### GuildTributeSelectReq_Struct L4135

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 16 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4135-L4140)

- `+0` `uint32 tribute_id;`
- `+4` `uint32 tier;`
- `+8` `uint32 tribute_id2;`
- `+12` `uint32 unknown12;` — seen A7 01 00 00

### GuildTributeSendActive_Struct L4197

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 40 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4197-L4207)

- `+0` `uint32 not_used;`
- `+4` `uint32 guild_favor;`
- `+8` `uint32 tribute_timer;`
- `+12` `uint32 tribute_enabled;`
- `+16` `char unknown16[8];`
- `+24` `uint32 tribute_id_1;`
- `+28` `uint32 tribute_id_2;`
- `+32` `uint32 tribute_id_1_tier;`
- `+36` `uint32 tribute_id_2_tier;`

### GuildTributeToggleReq_Struct L4209

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4209-L4213)

- `+0` `uint32 command;`
- `+4` `uint32 unknown4;`
- `+8` `uint32 unknown8;`

### GuildUpdate_PublicNote L3910

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 388 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3910-L3915)

- `+0` `uint32 unknown0;`
- `+4` `char name[64];`
- `+68` `char target[64];`
- `+132` `char note[256];`

### GuildUpdate_Struct L1775

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 68 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L1775-L1778)

- `+0` `uint32 guildID;`
- `+4` `GuildsListEntry_Struct entry;`

### GuildUpdatePermissionsStruct L3921

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3921-L3926)

- `+0` `uint32 rank;` — the rank that is being changed
- `+4` `uint32 function_id;` — the id of the guild function
- `+8` `uint32 value;` — 1 is on, 0 is off

### GuildUpdateRankNamesStruct L3928

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 80 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3928-L3931)

- `+0` `uint32 rank;` — the rank that is being updated
- `+4` `char rank_name[76];` — the rank name

### GuildUpdateRanks_Struct L3966

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 92 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3966-L3978)

- `+0` `uint32 Action;` — 0 = Update URL, 1 = Update Channel, 4 = Ranks 5 = Permissions
- `+4` `uint32 Unknown0004;` — Seen 00 00 00 00
- `+8` `uint32 Unknown0008;` — Seen 96 29 00 00
- `+12` `char Unknown0012[64];` — Seen "CharacterName"
- `+76` `uint32 GuildID;` — Guild ID of "CharacterName"
- `+80` `uint32 RankID;`
- `+84` `uint32 PermissionID;`
- `+88` `char PermissionVal;`
- `+89` `char Unknown0089[3];` — Seen 2c 01 00 ?

### GuildUpdateUCPStruct L3933

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3933-L3941)

- `uint32 action;` — 0 and 1 use url and channel payload. 5 uses permissions payload
- `char unknown[76];`
- [GuildUpdateUCPStruct anonymous union at L3936](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-09#guildupdateucpstruct-anonymous-union-at-l3936-l3936) as `payload`

### GuildUpdateUCPStruct anonymous union at L3936 L3936

Union · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 512 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3936-L3940)

- `GuildUpdateURLAndChannelStruct url_channel;`
- `GuildUpdatePermissionsStruct permissions;`
- `GuildUpdateRankNamesStruct rank_name;`

### GuildUpdateURLAndChannel_Struct L3952

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 4176 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3952-L3959)

- `+0` `uint32 Action;` — 0 = Update URL, 1 = Update Channel
- `+4` `char Unknown0004[76];`
- `+80` `char Text[512];` — URL can be up to 512, SoD client caps the Channel at 128;
- `+592` `char Unknown0592[3584];`

### GuildUpdateURLAndChannelStruct L3917

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 512 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3917-L3919)

- `+0` `char text[512];`

### HideCorpse_Struct L5662

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5662-L5667)

- `+0` `uint32 Action;`
- `+4` `uint32 Unknown04;`

### Illusion_Struct L2393

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2393-L2420)

Referenced by: [OP_Illusion](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General#op_illusion)

- `uint32 spawnid;`
- `char charname[64];`
- `uint16 race;`
- `char unknown006[2];`
- `uint8 gender;`
- `uint8 texture;`
- `uint8 unknown008;`
- `uint8 unknown009;`
- `uint8 helmtexture;`
- `uint8 unknown010;`
- `uint8 unknown011;`
- `uint8 unknown012;`
- `uint32 face;`
- `uint8 hairstyle;`
- `uint8 haircolor;`
- `uint8 beard;`
- `uint8 beardcolor;`
- `float size;`
- `uint32 drakkin_heritage;`
- `uint32 drakkin_tattoo;`
- `uint32 drakkin_details;`
- `EQ::TintProfile armor_tint;`
- `uint8 eyecolor1;` — Field Not Identified in any Illusion Struct
- `uint8 eyecolor2;` — Field Not Identified in any Illusion Struct
- `uint8 unknown138[114];`

### Illusion_Struct_Old L2422

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 168 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2422-L2434)

- `+0` `uint32 spawnid;`
- `+4` `char charname[64];`
- `+68` `uint16 race;`
- `+70` `char unknown006[2];`
- `+72` `uint8 gender;`
- `+73` `uint8 texture;`
- `+74` `uint8 helmtexture;`
- `+75` `uint8 unknown011;`
- `+76` `uint32 face;`
- `+80` `char unknown020[88];`

### IncreaseStat_Struct L2741

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 141 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2741-L2768)

- `+0` `uint8 unknown0;`
- `+1` `uint8 str;`
- `+2` `uint8 sta;`
- `+3` `uint8 agi;`
- `+4` `uint8 dex;`
- `+5` `uint8 int_;`
- `+6` `uint8 wis;`
- `+7` `uint8 cha;`
- `+8` `uint8 fire;`
- `+9` `uint8 cold;`
- `+10` `uint8 magic;`
- `+11` `uint8 poison;`
- `+12` `uint8 disease;`
- `+13` `char unknown13[116];`
- `+129` `uint8 str2;`
- `+130` `uint8 sta2;`
- `+131` `uint8 agi2;`
- `+132` `uint8 dex2;`
- `+133` `uint8 int_2;`
- `+134` `uint8 wis2;`
- `+135` `uint8 cha2;`
- `+136` `uint8 fire2;`
- `+137` `uint8 cold2;`
- `+138` `uint8 magic2;`
- `+139` `uint8 poison2;`
- `+140` `uint8 disease2;`

### Inspect_Struct L2706

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 4 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2706-L2709)

Referenced by: [OP_InspectRequest](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General#op_inspectrequest)

- `+0` `uint16 TargetID;`
- `+2` `uint16 PlayerID;`

### InspectBuffs_Struct L4895

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4895-L4898)

Referenced by: [OP_InspectBuffs](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Groups-Adventures#op_inspectbuffs)

- `int32 spell_id[BUFF_COUNT];`
- `int32 tics_remaining[BUFF_COUNT];`

### InspectMessage_Struct L2722

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 256 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2722-L2725)

- `+0` `char text[256];`

### InspectResponse_Struct L2712

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 1860 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2712-L2719)

- `+0` `uint32 TargetID;`
- `+4` `uint32 playerid;`
- `+8` `char itemnames[23][64];`
- `+1480` `uint32 itemicons[23];`
- `+1572` `char text[288];` — Max number of chars in Inspect Window appears to be 254 // Msg struct property is 256 (254 + '\0' is my guess)

### Instill_Doubt_Struct L2028

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2028-L2042)

- `+0` `uint8 i_id;`
- `+1` `uint8 ia_unknown;`
- `+2` `uint8 ib_unknown;`
- `+3` `uint8 ic_unknown;`
- `+4` `uint8 i_atk;`
- `+5` `uint8 id_unknown;`
- `+6` `uint8 ie_unknown;`
- `+7` `uint8 if_unknown;`
- `+8` `uint8 i_type;`
- `+9` `uint8 ig_unknown;`
- `+10` `uint8 ih_unknown;`
- `+11` `uint8 ii_unknown;`

### Internal_GuildMemberEntry_Struct L3872

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 44 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3872-L3887)

Referenced by: [OP_GuildMemberList](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Zone-Entry#op_guildmemberlist)

- `+0` `uint32 level;` — network byte order
- `+4` `uint32 banker;` — 1=yes, 0=no, network byte order
- `+8` `uint32 class_;` — network byte order
- `+12` `uint32 rank;` — network byte order
- `+16` `uint32 time_last_on;` — network byte order
- `+20` `uint32 tribute_enable;` — network byte order
- `+24` `uint32 trophy_enable;` — Internal persisted housing trophy opt-in.
- `+28` `uint32 total_tribute;` — total guild tribute donated, network byte order
- `+32` `uint32 last_tribute;` — unix timestamp
- `+36` `uint16 zoneinstance;` — network byte order
- `+38` `uint16 zone_id;` — network byte order
- `+40` `uint32 online;`

### Internal_GuildMembers_Struct L3889

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3889-L3900)

Referenced by: [OP_GuildMemberList](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Zone-Entry#op_guildmemberlist)

- `char player_name[64];` — variable length.
- `uint32 guild_id;` — Internal authoritative roster identity; not a wire layout.
- `uint32 count;` — network byte order
- `uint32 name_length;` — total length of all of the char names, excluding terminators
- `uint32 note_length;` — total length of all the public notes, excluding terminators
- `Internal_GuildMemberEntry_Struct member[0];`

### InternalVeteranReward L5463

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 588 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5463-L5469)

Referenced by: [OP_VetRewardsAvaliable](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General-Later#op_vetrewardsavaliable)

- `+0` `uint32 claim_id;`
- `+4` `uint32 number_available;`
- `+8` `uint32 claim_count;`
- `+12` `InternalVeteranRewardItem items[8];`

### InternalVeteranRewardItem L5456

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 72 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5456-L5461)

- `+0` `uint32 item_id;`
- `+4` `uint32 charges;`
- `+8` `char item_name[64];`

### InterruptCast_Struct L459

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L459-L464)

- `uint32 spawnid;`
- `uint32 messageid;`
- `char message[0];`

### InventorySlot_Struct L1645

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L1645-L1654)

- `+0` `int16 Type;` — Worn and Normal inventory = 0, Bank = 1, Shared Bank = 2, Delete Item = -1
- `+2` `int16 Unknown02;`
- `+4` `int16 Slot;`
- `+6` `int16 SubIndex;`
- `+8` `int16 AugIndex;` — Guessing - Seen 0xffff
- `+10` `int16 Unknown01;` — Normally 0 - Seen 13262 when deleting an item, but didn't match item ID

### ItemAdvancedLoreText_Struct L3559

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3559-L3563)

- `int32 item_id;`
- `char item_name[64];`
- `char advanced_lore[ADVANCED_LORE_LENGTH];`

### ItemNamePacket_Struct L604

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 72 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L604-L609)

Referenced by: [OP_ItemName](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Legacy-Login#op_itemname)

- `+0` `uint32 item_id;`
- `+4` `uint32 unkown004;`
- `+8` `char name[64];`

### ItemPacket_Struct L1607

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L1607-L1612)

Referenced by: [OP_ItemPacket](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General#op_itempacket)

- `ItemPacketType PacketType;`
- `char SerializedItem[1];`

### ItemPacketType L1560

Enum · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L1560-L1575)

- `ItemPacketViewLink = 0x00`
- `ItemPacketMerchant = 0x64`
- `ItemPacketTradeView = 0x65`
- `ItemPacketLoot = 0x66`
- `ItemPacketTrade = 0x67`
- `ItemPacketCharInventory = 0x69`
- `ItemPacketLimbo = 0x6A`
- `ItemPacketWorldContainer = 0x6B`
- `ItemPacketTributeItem = 0x6C`
- `ItemPacketGuildTribute = 0x6D`
- `ItemPacketCharmUpdate = 0x6E`
- `ItemPacketRecovery = 0x71`
- `ItemPacketParcel = 0x73`
- `ItemPacketInvalid = 0xFF`

### ItemPreview_Struct L6121

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 80 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L6121-L6129)

- `+0` `uint32 itemid;`
- `+4` `uint32 unknown004[3];`
- `+16` `uint32 slot;`
- `+20` `uint32 unknown020;`
- `+24` `uint16 slot2;`
- `+26` `uint8 unknown026[54];`

### ItemProperties_Struct L612

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 16 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L612-L617)

- `+0` `uint8 unknown01[2];`
- `+2` `uint8 charges;`
- `+3` `uint8 unknown02[13];`

### ItemRecastDelay_Struct L5321

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5321-L5326)

- `uint32 recast_delay;` — in seconds
- `uint32 recast_type;`
- `bool ignore_casting_requirement;` — Ignores recast times allows items to be reset?

### ItemVerifyReply_Struct L5314

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5314-L5319)

Referenced by: [OP_ItemVerifyReply](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce#op_itemverifyreply)

- `+0` `int32 slot;` — Slot being Right Clicked
- `+4` `uint32 spell;` — Spell ID to cast if different than item effect
- `+8` `uint32 target;` — Target Entity ID

### ItemVerifyRequest_Struct L5308

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5308-L5312)

Referenced by: [OP_ItemVerifyRequest](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce#op_itemverifyrequest)

- `+0` `int32 slot;` — Slot being Right Clicked
- `+4` `uint32 target;` — Target Entity ID

### ItemViewRequest_Struct L3549

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 52 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3549-L3557)

Referenced by: [OP_ItemLinkClick](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General#op_itemlinkclick)

- `+0` `uint32 item_id;`
- `+4` `uint32 augments[6];`
- `+28` `uint32 link_hash;`
- `+32` `uint32 unknown028;`
- `+36` `char unknown032[12];` — probably includes loregroup &amp; evolving info. see Client::MakeItemLink() in zone/inventory.cpp:469
- `+48` `uint16 icon;`
- `+50` `char unknown046[2];`
