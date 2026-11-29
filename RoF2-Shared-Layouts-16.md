[Protocol home](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Protocol) · [Opcode index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcode-Index) · [Layout index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layout-Index) · [Serialized formats](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Wire-Formats)

## Shared packet types · TraderItemUpdate_Struct to ZonePoint_Entry

Fields are shown in declaration order. Unknown fields retain their source names.

### TraderItemUpdate_Struct L3806

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3806-L3812)

- `uint32 Unknown000;`
- `uint32 TraderID;`
- `uint8 FromSlot;`
- `int ToSlot;`
- `uint16 Charges;`

### TraderPriceUpdate_Struct L3814

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 24 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3814-L3821)

Referenced by: [OP_Trader](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce#op_trader)

- `+0` `uint32 Action;`
- `+4` `uint32 SubAction;`
- `+8` `int32 SerialNumber;`
- `+12` `uint32 Unknown012;`
- `+16` `uint32 NewPrice;`
- `+20` `uint32 Unknown016;`

### TraderStatus_Struct L3773

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3773-L3777)

- `+0` `uint32 Code;`
- `+4` `uint32 Uknown04;`
- `+8` `uint32 Uknown08;`

### TradeskillFavorites_Struct L4317

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 2008 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4317-L4321)

- `+0` `uint32 object_type;`
- `+4` `uint32 some_id;`
- `+8` `uint32 favorite_recipes[500];`

### TradeSkillRecipeInspect_Struct L4311

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 72 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4311-L4314)

- `+0` `uint32 recipe_id;`
- `+4` `uint32 padding[17];` — unknown

### Translocate_Struct L3003

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 92 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3003-L3012)

- `+0` `uint32 ZoneID;`
- `+4` `int32 SpellID;`
- `+8` `uint32 unknown008;` — Heading ?
- `+12` `char Caster[64];`
- `+76` `float y;`
- `+80` `float x;`
- `+84` `float z;`
- `+88` `uint32 Complete;`

### Tribute_Struct L756

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L756-L759)

- `+0` `uint32 tribute;`
- `+4` `uint32 tier;`

### TributeAbility_Struct L4109

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4109-L4114)

Referenced by: [OP_TributeInfo](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Zone-Entry#op_tributeinfo)

- `uint32 tribute_id;` — backwards byte order!
- `uint32 tier_count;` — backwards byte order!
- `TributeLevel_Struct tiers[MAX_TRIBUTE_TIERS];`
- `char name[0];`

### TributeInfo_Struct L4260

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4260-L4265)

- `uint32 active;` — 0 == inactive, 1 == active
- `uint32 tributes[EQ::invtype::TRIBUTE_SIZE];` — -1 == NONE
- `uint32 tiers[EQ::invtype::TRIBUTE_SIZE];` — all 00's
- `uint32 tribute_master_id;`

### TributeItem_Struct L4267

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 16 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4267-L4272)

Referenced by: [OP_TributeItem](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Groups-Adventures#op_tributeitem)

- `+0` `uint32 slot;`
- `+4` `uint32 quantity;`
- `+8` `uint32 tribute_master_id;`
- `+12` `int32 tribute_points;`

### TributeLevel_Struct L4103

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4103-L4107)

- `+0` `uint32 level;` — backwards byte order!
- `+4` `uint32 tribute_item_id;` — backwards byte order!
- `+8` `uint32 cost;` — backwards byte order!

### TributeMoney_Struct L4281

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4281-L4285)

- `+0` `uint32 platinum;`
- `+4` `uint32 tribute_master_id;`
- `+8` `int32 tribute_points;`

### TributePoint_Struct L4274

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 16 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4274-L4279)

- `+0` `int32 tribute_points;`
- `+4` `uint32 unknown04;`
- `+8` `int32 career_tribute_points;`
- `+12` `uint32 unknown12;`

### UnderWorld L6435

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L6435-L6441)

- `int spawn_id;`
- `float y;`
- `float x;`
- `float z;`

### Underworld_Struct L2979

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 16 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2979-L2984)

- `+0` `float speed;`
- `+4` `float y;`
- `+8` `float x;`
- `+12` `float z;`

### Untargetable_Struct L6004

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L6004-L6008)

- `+0` `uint32 id;`
- `+4` `uint32 targetable_flag;` — 0 = not targetable, 1 or higher = targetable

### UpdateLeadershipAA_Struct L4848

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4848-L4853)

Referenced by: [OP_UpdateLeadershipAA](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General-Later#op_updateleadershipaa)

- `+0` `uint32 ability_id;`
- `+4` `uint32 new_rank;`
- `+8` `uint32 pointsleft;`

### UpdateMovementEntry L6426

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L6426-L6433)

- `float Y;`
- `float X;`
- `float Z;`
- `uint8 type;`
- `unsigned int timestamp;`

### UseAA_Struct L5085

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5085-L5089)

- `+0` `uint32 begin;`
- `+4` `uint32 ability;`
- `+8` `uint32 end;`

### VeteranClaim L5471

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 76 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5471-L5477)

Referenced by: [OP_VetClaimReply](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General-Later#op_vetclaimreply), [OP_VetClaimRequest](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General-Later#op_vetclaimrequest)

- `+0` `char name[64];` — name + other data
- `+64` `uint32 claim_id;`
- `+68` `uint32 unknown068;`
- `+72` `uint32 action;`

### VoiceMacroIn_Struct L4809

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 140 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4809-L4815)

- `+0` `char Unknown000[64];`
- `+64` `uint32 Type;` — 1 = Tell, 2 = Group, 3 = Raid
- `+68` `char Target[64];`
- `+132` `uint32 Unknown132;` — Seems to be 0x0000000c always
- `+136` `uint32 MacroNumber;`

### VoiceMacroOut_Struct L4817

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 140 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4817-L4824)

- `+0` `char From[64];`
- `+64` `uint32 Type;` — 1 = Tell, 2 = Group, 3 = Raid
- `+68` `uint32 Unknown068;`
- `+72` `uint32 Voice;`
- `+76` `uint32 MacroNumber;`
- `+80` `char Unknown080[60];`

### WearChange_Struct L1259

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L1259-L1269)

Referenced by: [OP_WearChange](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Zone-Entry#op_wearchange)

- `uint16 spawn_id;`
- `uint32 material;`
- `uint32 unknown06;`
- `uint32 elite_material;` — 1 for Drakkin Elite Material
- `uint32 hero_forge_model;` — New to VoA
- `uint32 unknown18;` — New to RoF
- `EQ::textures::Tint_Struct color;`
- `uint8 wear_slot_id;`

### Weather_Struct L5220

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5220-L5224)

- `+0` `uint32 val1;` — generall 0x000000FF
- `+4` `uint32 type;` — 0x31=rain, 0x02=snow(i think), 0 = normal
- `+8` `uint32 mode;`

### Weblink_Struct L2305

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2305-L2308)

- `char weblink[1];`

### Who_All_Struct L2670

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 156 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2670-L2682)

Referenced by: [OP_WhoAllRequest](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General#op_whoallrequest)

- `+0` `char whom[64];`
- `+64` `uint32 wrace;` — FF FF = no race
- `+68` `uint32 wclass;` — FF FF = no class
- `+72` `uint32 lvllow;` — FF FF = no numbers
- `+76` `uint32 lvlhigh;` — FF FF = no numbers
- `+80` `uint32 gmlookup;` — FF FF = not doing /who all gm
- `+84` `uint32 guildid;`
- `+88` `uint8 unknown076[64];`
- `+152` `uint32 type;` — New for SoF. 0 = /who 3 = /who all

### WhoAllPlayer L3685

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3685-L3699)

- `uint32 formatstring;`
- `uint32 pidstring;`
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

### WhoAllPlayerPart1 L3705

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3705-L3709)

- `uint32 FormatMSGID;`
- `uint32 PIDMSGID;`
- `char Name[1];`

### WhoAllPlayerPart2 L3711

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3711-L3714)

- `uint32 RankMSGID;`
- `char Guild[1];`

### WhoAllPlayerPart3 L3716

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3716-L3724)

- `uint32 Unknown80[2];`
- `uint32 ZoneMSGID;`
- `uint32 Zone;`
- `uint32 Class_;`
- `uint32 Level;`
- `uint32 Race;`
- `char Account[1];`

### WhoAllPlayerPart4 L3726

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 4 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3726-L3728)

- `+0` `uint32 Unknown100;`

### WhoAllReturnStruct L3730

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3730-L3742)

Referenced by: [OP_WhoAllResponse](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General#op_whoallresponse)

- `uint32 id;`
- `uint32 playerineqstring;`
- `char line[27];`
- `uint8 unknown35;`
- `uint32 unknown36;`
- `uint32 playersinzonestring;`
- `uint32 unknown44[2];`
- `uint32 unknown52;`
- `uint32 unknown56;`
- `uint32 playercount;`
- `struct WhoAllPlayer player[0];`

### ZoneChange_Struct L1291

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 88 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L1291-L1301)

Referenced by: [OP_ZoneChange](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Zone-Entry#op_zonechange)

- `+0` `char char_name[64];` — Character Name
- `+64` `uint16 zoneID;`
- `+66` `uint16 instanceID;`
- `+68` `float y;`
- `+72` `float x;`
- `+76` `float z;`
- `+80` `uint32 zone_reason;` — 0x0A == death, I think
- `+84` `int32 success;` — =0 client-&gt;server, =1 server-&gt;client, -X=specific error

### ZoneInSendName_Struct L4083

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 136 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4083-L4088)

- `+0` `uint32 unknown0;`
- `+4` `char name[64];`
- `+68` `char name2[64];`
- `+132` `uint32 unknown132;`

### ZoneInSendName_Struct2 L4089

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 648 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4089-L4093)

- `+0` `uint32 unknown0;`
- `+4` `char name[64];`
- `+68` `uint32 unknown68[145];`

### ZoneInUnknown_Struct L5226

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5226-L5230)

- `+0` `uint32 val1;`
- `+4` `uint32 val2;`
- `+8` `uint32 val3;`

### ZonePlayerToBind_Struct L5253

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5253-L5261)

Referenced by: [OP_ZonePlayerToBind](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General#op_zoneplayertobind)

- `uint16 bind_zone_id;`
- `uint16 bind_instance_id;`
- `float x;`
- `float y;`
- `float z;`
- `float heading;`
- `char zone_name[1];`

### ZonePoint_Entry L2467

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 24 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2467-L2475)

- `+0` `uint32 iterator;`
- `+4` `float y;`
- `+8` `float x;`
- `+12` `float z;`
- `+16` `float heading;`
- `+20` `uint16 zoneid;`
- `+22` `uint16 zoneinstance;` — LDoN instance
