[Protocol home](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Protocol) · [Opcode index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcode-Index) · [Layout index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layout-Index) · [Serialized formats](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Wire-Formats)

## RoF2 patch layouts · GuildManageRemove_Struct to ItemPacketType

Fields are shown in declaration order. Unknown fields retain their source names.

### GuildManageRemove_Struct L2092

Struct · Source-defined layout · 68 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2092-L2095)

- `+0` `uint32 guildeqid;`
- `+4` `char member[64];`

### GuildManageStatus_Struct L2068

Struct · Source-defined layout · 76 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2068-L2073)

- `+0` `uint32 guildid;`
- `+4` `uint32 oldrank;`
- `+8` `uint32 newrank;`
- `+12` `char name[64];`

### GuildMemberEntry_Struct L3705

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3705-L3722)

Referenced by: [OP_GuildMemberList](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Zone-Entry#op_guildmemberlist)

- `char name[1];` — variable length
- `uint32 level;`
- `uint32 banker;` — 1=yes, 0=no
- `uint32 class_;`
- `uint32 rank;`
- `uint32 time_last_on;`
- `uint32 tribute_enable;`
- `uint32 unknown01;` — Seen 0
- `uint32 total_tribute;` — total guild tribute donated, network byte order
- `uint32 last_tribute;` — unix timestamp
- `uint32 unknown_one;` — unknown, set to 1
- `char public_note[1];` — variable length.
- `uint16 zoneinstance;` — Seen 0s or -1 in RoF2
- `uint16 zone_id;` — Seen 0s or -1 in RoF2
- `uint32 unknown_one2;` — unknown, set to 1
- `uint32 unknown04;` — Seen 0

### GuildMemberLevelUpdate_Struct L3765

Struct · Source-defined layout · 72 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3765-L3769)

- `+0` `uint32 guild_id;`
- `+4` `char member_name[64];`
- `+68` `uint32 level;` — not sure

### GuildMembers_Struct L3725

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3725-L3730)

Referenced by: [OP_GuildMemberList](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Zone-Entry#op_guildmemberlist)

- `char player_name[1];` — variable length.
- `uint32 guildid;` — Was unknown02 - network byte order
- `uint32 count;` — network byte order
- `GuildMemberEntry_Struct member[0];`

### GuildMemberUpdate_Struct L3755

Struct · Source-defined layout · 80 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3755-L3763)

Referenced by: [OP_GuildMemberUpdate](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Achievements-Guild-GM#op_guildmemberupdate)

- `+0` `uint32 GuildID;`
- `+4` `char MemberName[64];`
- `+68` `uint16 ZoneID;`
- `+70` `uint16 InstanceID;` — speculated
- `+72` `uint32 LastSeen;` — unix timestamp
- `+76` `uint32 Unknown76;`

### GuildMOTD_Struct L3732

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3732-L3738)

- `uint32 unknown0;`
- `char name[64];`
- `char setby_name[64];`
- `uint32 unknown132;`
- `char motd[0];` — was 512

### GuildRemoveStruct L3785

Struct · Source-defined layout · 140 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3785-L3792)

- `+0` `char target[64];`
- `+64` `char name[64];`
- `+128` `uint32 GuildID;` — Was unknown128
- `+132` `uint32 leaderstatus;`
- `+136` `uint32 unknown136;` — New in RoF2

### GuildSetRank_Struct L3801

Struct · Source-defined layout · 80 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3801-L3809)

Referenced by: [OP_SetGuildRank](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Achievements-Guild-GM#op_setguildrank)

- `+0` `uint32 guild_id;` — Was Unknown00
- `+4` `uint32 rank;`
- `+8` `char member_name[64];`
- `+72` `uint32 banker;`
- `+76` `uint32 unknown76;` — Seen 1 - Maybe Banker?

### GuildsList_Struct L1900

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L1900-L1903)

- `uint8 head[64];` — First on guild list seems to be empty...
- `GuildsListEntry_Struct Guilds[MAX_NUMBER_GUILDS];`

### GuildsListEntry_Struct L1896

Struct · Source-defined layout · 64 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L1896-L1898)

- `+0` `char name[64];`

### GuildStatus_Struct L3749

Struct · Source-defined layout · 140 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3749-L3753)

Referenced by: [OP_GuildStatus](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Achievements-Guild-GM#op_guildstatus)

- `+0` `char Name[64];`
- `+64` `uint8 Unknown064[76];`

### GuildTributeAbility_Struct L3890

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3890-L3893)

- `uint32 guild_id;`
- `TributeAbility_Struct ability;`

### GuildTributeDonateItemReply_Struct L2030

Struct · Source-defined layout · 24 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2030-L2039)

Referenced by: [OP_GuildTributeDonateItem](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Groups-Adventures#op_guildtributedonateitem)

- `+0` `uint32 type;`
- `+4` `uint16 slot;`
- `+6` `uint16 sub_index;`
- `+8` `uint16 aug_index;`
- `+10` `uint16 unknown10;`
- `+12` `uint32 quantity;`
- `+16` `uint32 unknown20;`
- `+20` `uint32 favor;`

### GuildTributeDonateItemRequest_Struct L2016

Struct · Source-defined layout · 36 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2016-L2028)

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

### GuildUpdate_PublicNote L3771

Struct · Source-defined layout · 232 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3771-L3776)

- `+0` `uint32 unknown0;`
- `+4` `char name[64];`
- `+68` `char target[64];`
- `+132` `char note[100];` — we are cutting this off at 100, actually around 252

### GuildUpdate_Struct L1905

Struct · Source-defined layout · 68 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L1905-L1908)

- `+0` `uint32 guildID;`
- `+4` `GuildsListEntry_Struct entry;`

### GuildURL_Struct L3740

Struct · Source-defined layout · 4120 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3740-L3747)

- `+0` `uint32 unknown0;` — index? seen server send 0 w/ the Guild URL, followed by 1 with nothing.
- `+4` `uint32 unknown4;`
- `+8` `uint32 unknown8;` — seen 7
- `+12` `char setby_name[64];`
- `+76` `uint32 unknown132;` — seen 0xc7de
- `+80` `char url[4040];`

### Illusion_Struct L2500

Struct · Source-defined layout · 336 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2500-L2528)

Referenced by: [OP_Illusion](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General#op_illusion)

- `+0` `uint32 spawnid;`
- `+4` `char charname[64];`
- `+68` `uint16 race;`
- `+70` `char unknown006[2];` — Weird green name
- `+72` `uint8 gender;`
- `+73` `uint8 texture;`
- `+74` `uint8 unknown074;`
- `+75` `uint8 unknown075;`
- `+76` `uint8 helmtexture;`
- `+77` `uint8 unknown077;`
- `+78` `uint8 unknown078;`
- `+79` `uint8 unknown079;`
- `+80` `uint32 face;`
- `+84` `uint8 hairstyle;` — Some Races don't change Hair Style Properly in SoF
- `+85` `uint8 haircolor;`
- `+86` `uint8 beard;`
- `+87` `uint8 beardcolor;`
- `+88` `float size;`
- `+92` `uint8 unknown092[148];`
- `+240` `uint32 unknown240;` — Removes armor?
- `+244` `uint32 drakkin_heritage;`
- `+248` `uint32 drakkin_tattoo;`
- `+252` `uint32 drakkin_details;`
- `+256` `uint8 unknown256[60];` — This and below are new to RoF2
- `+316` `int32 unknown316;` — Seen -1
- `+320` `uint8 unknown320[16];`

### IncreaseStat_Struct L2847

Struct · Source-defined layout · 141 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2847-L2874)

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

### Inspect_Struct L2818

Struct · Source-defined layout · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2818-L2821)

Referenced by: [OP_InspectRequest](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General#op_inspectrequest)

- `+0` `uint32 TargetID;`
- `+4` `uint32 PlayerID;`

### InspectBuffs_Struct L2660

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2660-L2663)

Referenced by: [OP_InspectBuffs](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Groups-Adventures#op_inspectbuffs)

- `int32 spell_id[BUFF_COUNT];`
- `int32 tics_remaining[BUFF_COUNT];`

### InspectResponse_Struct L2824

Struct · Source-defined layout · 1860 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2824-L2831)

- `+0` `uint32 TargetID;`
- `+4` `uint32 playerid;`
- `+8` `char itemnames[23][64];`
- `+1480` `uint32 itemicons[23];`
- `+1572` `char text[288];` — Max number of chars in Inspect Window appears to be 254

### Instill_Doubt_Struct L2182

Struct · Source-defined layout · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2182-L2196)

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

### InterruptCast_Struct L688

Struct · Source-defined layout · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L688-L693)

- `+0` `uint32 spawnid;`
- `+4` `uint32 messageid;`

### InventorySlot_Struct L57

Struct · Source-defined layout · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L57-L66)

Referenced by: [OP_GuildTributeDonateItem](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Groups-Adventures#op_guildtributedonateitem), [OP_OpenContainer](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General-Later#op_opencontainer), [OP_RecipeAutoCombine](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce#op_recipeautocombine)

- `+0` `int16 Type;` — Worn and Normal inventory = 0, Bank = 1, Shared Bank = 2, Delete Item = -1
- `+2` `int16 Unknown02;`
- `+4` `int16 Slot;`
- `+6` `int16 SubIndex;`
- `+8` `int16 AugIndex;` — Guessing - Seen 0xffff
- `+10` `int16 Unknown01;` — Normally 0 - Seen 13262 when deleting an item, but didn't match item ID

### ItemBodyStruct L4798

Struct · Source-defined layout · 255 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4798-L4884)

- `+0` `uint32 id;`
- `+4` `int32 weight;` — Seen an item on Live with -0.1 weight
- `+8` `uint8 norent;`
- `+9` `uint8 nodrop;`
- `+10` `uint8 attune;`
- `+11` `uint8 size;`
- `+12` `uint32 slots;`
- `+16` `uint32 price;`
- `+20` `uint32 icon;`
- `+24` `uint8 unknown1;`
- `+25` `uint8 unknown2;`
- `+26` `uint32 BenefitFlag;`
- `+30` `uint8 tradeskills;`
- `+31` `int8 CR;`
- `+32` `int8 DR;`
- `+33` `int8 PR;`
- `+34` `int8 MR;`
- `+35` `int8 FR;`
- `+36` `int8 SVCorruption;`
- `+37` `int8 AStr;`
- `+38` `int8 ASta;`
- `+39` `int8 AAgi;`
- `+40` `int8 ADex;`
- `+41` `int8 ACha;`
- `+42` `int8 AInt;`
- `+43` `int8 AWis;`
- `+44` `int32 HP;`
- `+48` `int32 Mana;`
- `+52` `uint32 Endur;`
- `+56` `int32 AC;`
- `+60` `int32 regen;`
- `+64` `int32 mana_regen;`
- `+68` `int32 end_regen;`
- `+72` `uint32 Classes;`
- `+76` `uint32 Races;`
- `+80` `uint32 Deity;`
- `+84` `int32 SkillModValue;`
- `+88` `int32 SkillModMax;` — Max skill point modification
- `+92` `int32 SkillModType;`
- `+96` `uint32 SkillModExtra;` — Adds a "+value" after the mod percentage
- `+100` `uint32 BaneDmgRace;`
- `+104` `uint32 BaneDmgBody;`
- `+108` `uint32 BaneDmgRaceAmt;`
- `+112` `int32 BaneDmgAmt;`
- `+116` `uint8 Magic;`
- `+117` `int32 CastTime_;`
- `+121` `uint32 ReqLevel;`
- `+125` `uint32 RecLevel;`
- `+129` `uint32 RecSkill;`
- `+133` `uint32 BardType;`
- `+137` `int32 BardValue;`
- `+141` `uint8 Light;`
- `+142` `uint8 Delay;`
- `+143` `uint8 ElemDmgType;`
- `+144` `uint8 ElemDmgAmt;`
- `+145` `uint8 Range;`
- `+146` `uint32 Damage;`
- `+150` `uint32 Color;`
- `+154` `uint32 Prestige;` — New to March 21 2012 client
- `+158` `uint8 ItemType;`
- `+159` `uint32 Material;`
- `+163` `uint32 MaterialUnknown1;`
- `+167` `uint32 EliteMaterial;`
- `+171` `uint32 HerosForgeModel;` — New to March 21 2012 client
- `+175` `uint32 MaterialUnknown2;` — New to December 10th 2012 client - NEW
- `+179` `float SellRate;`
- `+183` `int32 CombatEffects;`
- `+187` `int32 Shielding;`
- `+191` `int32 StunResist;`
- `+195` `int32 StrikeThrough;`
- `+199` `int32 ExtraDmgSkill;`
- `+203` `int32 ExtraDmgAmt;`
- `+207` `int32 SpellShield;`
- `+211` `int32 Avoidance;`
- `+215` `int32 Accuracy;`
- `+219` `uint32 CharmFileID;`
- `+223` `uint32 FactionMod1;`
- `+227` `int32 FactionAmt1;`
- `+231` `uint32 FactionMod2;`
- `+235` `int32 FactionAmt2;`
- `+239` `uint32 FactionMod3;`
- `+243` `int32 FactionAmt3;`
- `+247` `uint32 FactionMod4;`
- `+251` `int32 FactionAmt4;`

### ItemNamePacket_Struct L1789

Struct · Source-defined layout · 72 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L1789-L1794)

- `+0` `uint32 item_id;`
- `+4` `uint32 unkown004;`
- `+8` `char name[64];`

### ItemPacket_Struct L1767

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L1767-L1772)

- `ItemPacketType PacketType;`
- `char SerializedItem[1];` — was 1

### ItemPacketType L1755

Enum · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L1755-L1766)

- `ItemPacketViewLink = 0x00`
- `ItemPacketTradeView = 0x65`
- `ItemPacketLoot = 0x66`
- `ItemPacketTrade = 0x67`
- `ItemPacketCharInventory = 0x69`
- `ItemPacketSummonItem = 0x6A`
- `ItemPacketTributeItem = 0x6C`
- `ItemPacketMerchant = 0x64`
- `ItemPacketWorldContainer = 0x6B`
