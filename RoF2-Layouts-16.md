[Protocol home](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Protocol) · [Opcode index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcode-Index) · [Layout index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layout-Index) · [Serialized formats](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Wire-Formats)

## RoF2 patch layouts · Underworld_Struct to ZoneUnavail_Struct

Fields are shown in declaration order. Unknown fields retain their source names.

### Underworld_Struct L3081

Struct · Source-defined layout · 16 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3081-L3086)

- `+0` `float speed;`
- `+4` `float y;`
- `+8` `float x;`
- `+12` `float z;`

### UpdateLeadershipAA_Struct L4368

Struct · Source-defined layout · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4368-L4373)

- `+0` `uint32 ability_id;`
- `+4` `uint32 new_rank;`
- `+8` `uint32 unknown08;`

### UseAA_Struct L4575

Struct · Source-defined layout · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4575-L4579)

- `+0` `uint32 begin;`
- `+4` `uint32 ability;`
- `+8` `uint32 end;`

### VeteranClaim L5093

Struct · Source-defined layout · 80 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L5093-L5099)

Referenced by: [OP_VetClaimReply](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General-Later#op_vetclaimreply), [OP_VetClaimRequest](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General-Later#op_vetclaimrequest)

- `+0` `char name[68];` — name + other data
- `+68` `uint32 claim_id;`
- `+72` `uint32 unknown072;`
- `+76` `uint32 action;`

### VeteranReward L5087

Struct · Source-defined layout · 4 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L5087-L5091)

Referenced by: [OP_VetRewardsAvaliable](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General-Later#op_vetrewardsavaliable)

- `+0` `uint32 claim_count;`

### VeteranRewardEntry L5078

Struct · Source-defined layout · 13 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L5078-L5085)

Referenced by: [OP_VetRewardsAvaliable](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General-Later#op_vetrewardsavaliable)

- `+0` `uint32 claim_id;` — guessed
- `+4` `uint32 avaliable_count;`
- `+8` `uint32 claim_count;`
- `+12` `char enabled;`

### VeteranRewardItem L5070

Struct · Source-defined layout · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L5070-L5076)

Referenced by: [OP_VetRewardsAvaliable](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General-Later#op_vetrewardsavaliable)

- `+0` `uint32 name_length;`
- `+4` `uint32 item_id;`
- `+8` `uint32 charges;`

### WearChange_Struct L1393

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L1393-L1403)

Referenced by: [OP_WearChange](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Zone-Entry#op_wearchange)

- `uint16 spawn_id;`
- `uint32 material;`
- `uint32 unknown06;`
- `uint32 elite_material;` — 1 for Drakkin Elite Material
- `uint32 hero_forge_model;` — New to VoA
- `uint32 unknown18;` — New to RoF2
- `Tint_Struct color;`
- `uint8 wear_slot_id;`

### Weather_Struct L4673

Struct · Source-defined layout · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4673-L4677)

- `+0` `uint32 val1;` — generall 0x000000FF
- `+4` `uint32 type;` — 0x31=rain, 0x02=snow(i think), 0 = normal
- `+8` `uint32 mode;`

### Who_All_Struct L2777

Struct · Source-defined layout · 156 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2777-L2788)

Referenced by: [OP_WhoAllRequest](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General#op_whoallrequest)

- `+0` `char whom[64];`
- `+64` `uint8 unknown088[64];`
- `+128` `uint32 wrace;` — FF FF = no race
- `+132` `uint32 wclass;` — FF FF = no class
- `+136` `uint32 lvllow;` — FF FF = no numbers
- `+140` `uint32 lvlhigh;` — FF FF = no numbers
- `+144` `uint32 gmlookup;` — FF FF = not doing /who all gm
- `+148` `uint32 guildid;` — Also used for Buyer/Trader/LFG
- `+152` `uint32 type;` — 0 = /who 3 = /who all

### WhoAllPlayer L3519

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3519-L3534)

- `uint32 formatstring;`
- `uint32 pidstring;`
- `int32 unknown64;` — Seen -1
- `char* name;`
- `uint32 rankstring;`
- `char* guild;`
- `uint32 unknown80[2];`
- `uint32 zonestring;`
- `uint32 zone;`
- `uint32 class_;`
- `uint32 level;`
- `uint32 race;`
- `char* account;`
- `uint32 unknown100;`

### WhoAllPlayerPart1 L3554

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3554-L3559)

- `uint32 FormatMSGID;`
- `uint32 Unknown04;`
- `uint32 Unknown08;`
- `char Name[1];`

### WhoAllPlayerPart2 L3561

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3561-L3564)

- `uint32 RankMSGID;`
- `char Guild[1];`

### WhoAllPlayerPart3 L3566

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3566-L3574)

- `uint32 Unknown80[2];`
- `uint32 ZoneMSGID;`
- `uint32 Zone;`
- `uint32 Class_;`
- `uint32 Level;`
- `uint32 Race;`
- `char Account[1];`

### WhoAllPlayerPart4 L3576

Struct · Source-defined layout · 4 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3576-L3578)

- `+0` `uint32 Unknown100;`

### WhoAllReturnStruct L3536

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3536-L3548)

- `uint32 id;`
- `uint32 playerineqstring;`
- `char line[27];`
- `uint8 unknown35;`
- `uint32 unknown36;` — Seen 208243456
- `uint32 playersinzonestring;`
- `uint32 unknown52;` — Same as playercount?
- `uint32 unknown44[2];`
- `uint32 unknown56;` — Same as playercount?
- `uint32 playercount;` — Player Count in the who list
- `struct WhoAllPlayer player[0];`

### WorldObfuscator_Struct L4710

Struct · Source-defined layout · 24 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4710-L4718)

- `+0` `uint32 var1;`
- `+4` `uint32 Unknown1;`
- `+8` `uint32 Unknown2;`
- `+12` `uint32 Unknown3;`
- `+16` `uint32 var2;`
- `+20` `uint32 Unknown4;`

### WorldObjectsSent_Struct L53

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L53-L54)

No field declarations recorded here. See source for methods or an empty declaration.

### WornEffectStruct L4983

Struct · Source-defined layout · 30 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4983-L4996)

- `+0` `int32 effect;`
- `+4` `uint8 level2;`
- `+5` `uint32 type;`
- `+9` `uint8 level;`
- `+10` `uint32 unknown1;`
- `+14` `uint32 unknown2;`
- `+18` `uint32 unknown3;`
- `+22` `uint32 unknown4;`
- `+26` `uint32 unknown5;`

### ZoneChange_Struct L1425

Struct · Source-defined layout · 100 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L1425-L1438)

Referenced by: [OP_ZoneChange](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Zone-Entry#op_zonechange)

- `+0` `char char_name[64];` — Character Name
- `+64` `uint16 zoneID;`
- `+66` `uint16 instanceID;`
- `+68` `uint32 Unknown068;`
- `+72` `uint32 Unknown072;`
- `+76` `float y;`
- `+80` `float x;`
- `+84` `float z;`
- `+88` `uint32 zone_reason;` — 0x0A == death, I think
- `+92` `int32 success;` — =0 client-&gt;server, =1 server-&gt;client, -X=specific error
- `+96` `uint32 Unknown096;` — Not sure the extra 4 bytes goes here or earlier in the struct.

### ZoneInSendName_Struct L3858

Struct · Source-defined layout · 136 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3858-L3863)

- `+0` `uint32 unknown0;`
- `+4` `char name[64];`
- `+68` `char name2[64];`
- `+132` `uint32 unknown132;`

### ZoneInSendName_Struct2 L3864

Struct · Source-defined layout · 648 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3864-L3868)

- `+0` `uint32 unknown0;`
- `+4` `char name[64];`
- `+68` `uint32 unknown68[145];`

### ZoneInUnknown_Struct L4679

Struct · Source-defined layout · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4679-L4683)

- `+0` `uint32 val1;`
- `+4` `uint32 val2;`
- `+8` `uint32 val3;`

### ZonePlayerToBind_Struct L1565

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L1565-L1577)

Referenced by: [OP_ZonePlayerToBind](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General#op_zoneplayertobind)

- `uint16 bind_zone_id;`
- `uint16 bind_instance_id;`
- `float x;`
- `float y;`
- `float z;`
- `float heading;`
- `char zone_name[1];` — Or "Bind Location"
- `uint8 unknown021;` — Seen 1 - Maybe 0 would be to force a rezone and 1 is just respawn
- `uint32 unknown022;` — Seen 32 or 59
- `uint32 unknown023;` — Seen 0
- `uint32 unknown024;` — Seen 21 or 43

### ZonePlayerToBindFooter_Struct L1590

Struct · Source-defined layout · 13 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L1590-L1596)

- `+0` `uint8 unknown021;` — Seen 1 - Maybe 0 would be to force a rezone and 1 is just respawn
- `+1` `uint32 unknown022;` — Seen 32 or 59
- `+5` `uint32 unknown023;` — Seen 0
- `+9` `uint32 unknown024;` — Seen 21 or 43

### ZonePlayerToBindHeader_Struct L1579

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L1579-L1588)

- `uint16 bind_zone_id;`
- `uint16 bind_instance_id;`
- `float x;`
- `float y;`
- `float z;`
- `float heading;`
- `char zone_name[1];` — Or "Bind Location"

### ZonePoint_Entry L2530

Struct · Source-defined layout · 32 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2530-L2541)

Referenced by: [OP_SendZonepoints](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Zone-Entry#op_sendzonepoints)

- `+0` `uint32 iterator;`
- `+4` `float y;`
- `+8` `float x;`
- `+12` `float z;`
- `+16` `float heading;`
- `+20` `uint16 zoneid;`
- `+22` `uint16 zoneinstance;` — LDoN instance
- `+24` `uint32 unknown024;`
- `+28` `uint32 unknown028;`

### ZonePoints L2543

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2543-L2547)

Referenced by: [OP_SendZonepoints](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Zone-Entry#op_sendzonepoints)

- `uint32 count;`
- `struct ZonePoint_Entry zpe[0];` — Always add one extra to the end after all zonepoints

### ZoneServerInfo_Struct L3513

Struct · Source-defined layout · 130 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3513-L3517)

- `+0` `char ip[128];`
- `+128` `uint16 port;`

### ZoneUnavail_Struct L2559

Struct · Source-defined layout · 24 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2559-L2563)

- `+0` `char zonename[16];`
- `+16` `int16 unknown[4];`
