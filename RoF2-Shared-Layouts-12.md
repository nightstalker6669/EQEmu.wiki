[Protocol home](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Protocol) · [Opcode index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcode-Index) · [Layout index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layout-Index) · [Serialized formats](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Wire-Formats)

## Shared packet types · NewZone_Struct to QuestReward_Struct

Fields are shown in declaration order. Unknown fields retain their source names.

### NewZone_Struct L374

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 740 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L374-L421)

Referenced by: [OP_NewZone](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Zone-Entry#op_newzone)

- `+0` `char char_name[64];` — Character Name
- `+64` `char zone_short_name[32];` — Zone Short Name
- `+96` `char zone_long_name[278];` — Zone Long Name
- `+374` `uint8 ztype;` — Zone type (usually FF)
- `+375` `uint8 fog_red[4];` — Zone fog (red)
- `+379` `uint8 fog_green[4];` — Zone fog (green)
- `+383` `uint8 fog_blue[4];` — Zone fog (blue)
- `+387` `uint8 unknown323;`
- `+388` `float fog_minclip[4];`
- `+404` `float fog_maxclip[4];`
- `+420` `float gravity;`
- `+424` `uint8 time_type;`
- `+425` `uint8 rain_chance[4];`
- `+429` `uint8 rain_duration[4];`
- `+433` `uint8 snow_chance[4];`
- `+437` `uint8 snow_duration[4];`
- `+441` `uint8 unknown360[33];`
- `+474` `uint8 sky;` — Sky Type
- `+475` `uint8 unknown331[13];` — ***Placeholder
- `+488` `float zone_exp_multiplier;` — Experience Multiplier
- `+492` `float safe_y;` — Zone Safe Y
- `+496` `float safe_x;` — Zone Safe X
- `+500` `float safe_z;` — Zone Safe Z
- `+504` `float max_z;` — Guessed
- `+508` `float underworld;` — Underworld, min z (Not Sure?)
- `+512` `float minclip;` — Minimum View Distance
- `+516` `float maxclip;` — Maximum View DIstance
- `+520` `uint8 unknown_end[84];` — ***Placeholder
- `+604` `char zone_short_name2[68];`
- `+672` `char unknown672[12];`
- `+684` `uint16 zone_id;`
- `+686` `uint16 zone_instance;`
- `+688` `uint32 unknown688;`
- `+692` `uint8 unknown692[8];`
- `+700` `float fog_density;`
- `+704` `uint32 suspend_buffs;`
- `+708` `uint32 fast_regen_hp;`
- `+712` `uint32 fast_regen_mana;`
- `+716` `uint32 fast_regen_endurance;`
- `+720` `uint32 npc_aggro_max_dist;`
- `+724` `uint32 underworld_teleport_index;`
- `+728` `uint32 lava_damage;` — Seen 50
- `+732` `uint32 min_lava_damage;` — Seen 10
- `+736` `float safe_heading;`

### NoMercenaryHired_Struct L6230

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L6230-L6235)

Referenced by: [OP_MercenaryDataUpdate](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Expeditions-Mercenaries#op_mercenarydataupdate)

- `+0` `int32 MercStatus;` — Seen -1 with no merc hired
- `+4` `uint32 MercCount;` — Seen 0 with no merc hired
- `+8` `uint32 MercID;` — Seen 1 when no merc is hired - ID unique to each type of mercenary

### NPC_Emote_Struct L4423

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 521 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4423-L4428)

- `+0` `uint32 emoteid;`
- `+4` `uint8 event_;`
- `+5` `uint8 type;`
- `+6` `char text[515];`

### Object_Struct L2840

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 102 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2840-L2861)

Referenced by: [OP_GroundSpawn](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Zone-Entry#op_groundspawn)

- `+0` `uint32 linked_list_addr[2];` — They are, get this, prev and next, ala linked list
- `+8` `float size;`
- `+12` `uint16 solid_type;`
- `+14` `uint32 drop_id;` — Unique object id for zone
- `+18` `uint16 zone_id;` — Redudant, but: Zone the object appears in
- `+20` `uint16 zone_instance;`
- `+22` `uint32 incline;`
- `+26` `uint32 unknown024;`
- `+30` `float tilt_x;`
- `+34` `float tilt_y;`
- `+38` `float heading;` — heading
- `+42` `float z;` — z coord
- `+46` `float x;` — x coord
- `+50` `float y;` — y coord
- `+54` `char object_name[32];` — Name of object, usually something like IT63_ACTORDEF
- `+86` `uint32 unknown076;`
- `+90` `uint32 object_type;` — Type of object, not directly translated to OP_OpenObject
- `+94` `uint32 unknown084;` — set to 0xFF
- `+98` `uint32 spawn_id;` — Spawn Id of client interacting with object

### OnLevelMessage_Struct L1907

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 4294 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L1907-L1918)

Referenced by: [OP_OnLevelMessage](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General-Later#op_onlevelmessage)

- `+0` `char Title[128];`
- `+128` `char Text[4096];`
- `+4224` `uint32 Buttons;`
- `+4228` `uint32 Duration;`
- `+4232` `uint32 PopupID;`
- `+4236` `uint32 NegativeID;`
- `+4240` `uint32 SoundControls;`
- `+4244` `char ButtonName0[25];`
- `+4269` `char ButtonName1[25];`

### OpenContainer_Struct L5304

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 4 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5304-L5306)

Referenced by: [OP_OpenContainer](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General-Later#op_opencontainer)

- `+0` `int32 slot;`

### Parcel_Struct L2171

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 220 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2171-L2182)

Referenced by: [OP_ShopSendParcel](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce#op_shopsendparcel)

- `+0` `uint32 npc_id;`
- `+4` `uint32 item_slot;`
- `+8` `uint32 quantity;`
- `+12` `uint32 money_flag;`
- `+16` `char send_to[64];`
- `+80` `char note[128];`
- `+208` `uint32 unknown_208;`
- `+212` `uint32 unknown_212;`
- `+216` `uint32 unknown_216;`

### ParcelIcon_Struct L2214

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 4 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2214-L2216)

- `+0` `uint32 status;` — 0 off 1 on 2 overlimit

### ParcelIconActions L2218

Enum · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2218-L2222)

- `IconOff = 0`
- `IconOn = 1`
- `Overlimit = 2`

### ParcelMessaging_Struct L2192

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2192-L2212)

Referenced by: [OP_ItemPacket](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General#op_itempacket)

- `ItemPacketType packet_type;`
- `std::string serialized_item;`
- `uint32 sent_time;`
- `std::string player_name;`
- `std::string note;`
- `uint32 slot_id;`

### ParcelRetrieve_Struct L2184

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 16 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2184-L2190)

- `+0` `uint32 merchant_entity_id;`
- `+4` `uint32 player_entity_id;`
- `+8` `uint32 parcel_slot_id;`
- `+12` `uint32 parcel_item_id;`

### PendingTranslocate_Struct L3014

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 26 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3014-L3023)

- `+0` `uint32 zone_id;`
- `+4` `uint16 instance_id;`
- `+6` `float heading;`
- `+10` `float x;`
- `+14` `float y;`
- `+18` `float z;`
- `+22` `int32 spell_id;`

### PetBuff_Struct L580

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L580-L585)

- `uint32 petid;`
- `int32 spellid[PET_BUFF_COUNT];`
- `int32 ticsremaining[PET_BUFF_COUNT];`
- `uint32 buffcount;`

### PetCommand_Struct L1179

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L1179-L1182)

Referenced by: [OP_PetCommands](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General#op_petcommands)

- `+0` `uint32 command;`
- `+4` `uint32 target;`

### PetCommandState_Struct L1184

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L1184-L1187)

- `+0` `uint32 button_id;`
- `+4` `uint32 state;`

### Petition_Struct L2647

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2647-L2667)

Referenced by: [OP_PetitionCheckIn](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Legacy-Login#op_petitioncheckin), [OP_PetitionCheckout](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Legacy-Login#op_petitioncheckout)

- `uint32 petnumber;`
- `uint32 urgency;`
- `char accountid[32];`
- `char lastgm[32];`
- `uint32 zone;`
- `char charname[64];`
- `uint32 charlevel;`
- `uint32 charclass;`
- `uint32 charrace;`
- `uint32 unknown;`
- `uint32 checkouts;`
- `uint32 unavail;`
- `time_t senttime;`
- `uint32 unknown2;`
- `char petitiontext[1024];`
- `char gmtext[1024];`

### PetitionUpdate_Struct L2636

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2636-L2645)

Referenced by: [OP_PetitionDelete](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Legacy-Login#op_petitiondelete), [OP_PetitionUpdate](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Legacy-Login#op_petitionupdate)

- `uint32 petnumber;` — Petition Number
- `uint32 color;` — 0x00 = green, 0x01 = yellow, 0x02 = red
- `uint32 status;`
- `time_t senttime;` — 4 has to be 0x1F
- `char accountid[32];`
- `char gmsenttoo[64];`
- `int32 quetotal;`
- `char charname[64];`

### PickPocket_Struct L3574

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 18 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3574-L3583)

- `+0` `uint32 to;`
- `+4` `uint32 from;`
- `+8` `uint16 myskill;`
- `+10` `uint8 type;` — -1 you are being picked, 0 failed , 1 = plat, 2 = gold, 3 = silver, 4 = copper, 5 = item
- `+11` `uint8 unknown1;` — 0 for response, unknown for input
- `+12` `uint32 coin;`
- `+16` `uint8 lastsix[2];`

### PickZone_Struct L6568

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L6568-L6571)

- `+0` `int64 session_id;`
- `+8` `int32 selection_id;`

### PickZoneEntry_Struct L6553

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L6553-L6558)

- `+0` `int16 zone_id;`
- `+2` `int16 unknown;`
- `+4` `int32 player_count;`
- `+8` `int32 instance_id;`

### PickZoneWindow_Struct L6560

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 216 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L6560-L6566)

- `+0` `char padding000[64];`
- `+64` `int64 session_id;`
- `+72` `int8 option_count;`
- `+73` `char padding073[23];`
- `+96` `PickZoneEntry_Struct entries[10];`

### PlayerAA_Struct L5211

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5211-L5213)

- `AA_Array aa_list[MAX_PP_AA_ARRAY];`

### PlayerPositionUpdateClient_Struct L1437

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L1437-L1456)

- `uint16 sequence;` — increments one each packet - Verified
- `uint16 spawn_id;` — Player's spawn id
- `uint16 vehicle_id;` — Player's vehicle spawn id
- `uint8 unknown0004[4];` — ***Placeholder
- `float delta_x;` — Change in x
- `unsigned heading : 12;` — Directional heading
- `unsigned padding0040 : 20;` — ***Placeholder
- `float x_pos;` — x coord (2nd loc value)
- `float delta_z;` — Change in z
- `float z_pos;` — z coord (3rd loc value)
- `float y_pos;` — y coord (1st loc value)
- `unsigned animation : 10;` — ***Placeholder
- `unsigned padding0024 : 22;` — animation
- `float delta_y;` — Change in y
- `signed delta_heading : 10;` — change in heading
- `unsigned padding0041 : 22;` — ***Placeholder

### PlayerPositionUpdateServer_Struct L1409

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L1409-L1429)

- `uint16 spawn_id;`
- `uint16 vehicle_id;`
- `signed padding0004 : 12;`
- `signed y_pos : 19;` — y coord
- `unsigned padding : 1;`
- `signed delta_z : 13;` — change in z
- `signed delta_x : 13;` — change in x
- `signed padding0008 : 6;`
- `signed x_pos : 19;` — x coord
- `unsigned heading : 12;` — heading
- `signed padding0016 : 1;`
- `signed delta_heading : 10;` — change in heading
- `signed z_pos : 19;` — z coord
- `signed padding0020 : 3;`
- `signed animation : 10;` — animation
- `signed delta_y : 13;` — change in y
- `signed padding0024 : 9;`

### PlayerProfile_Struct L955

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L955-L1156)

Referenced by: [OP_PlayerProfile](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Zone-Entry#op_playerprofile)

- `char name[64];` — Name of player sizes not right
- `char last_name[32];` — Last name of player sizes not right
- `uint32 gender;` — Player Gender - 0 Male, 1 Female
- `uint32 race;` — Player race
- `uint32 class_;` — Player class
- `uint32 unknown0112;`
- `uint32 level;` — Level of player (might be one byte)
- `BindStruct binds[5];` — Bind points (primary is first, home city is fifth)
- `uint32 deity;` — deity
- `uint32 guild_id;`
- `uint32 birthday;` — characters bday
- `uint32 lastlogin;` — last login or zone time
- `uint32 timePlayedMin;` — in minutes
- `uint8 pvp;`
- `uint8 level2;` — no idea why this is here, but thats how it is on live
- `uint8 anon;` — 2=roleplay, 1=anon, 0=not anon
- `uint8 gm;`
- `uint8 guildrank;`
- `uint8 guildbanker;`
- `uint8 unknown0246[6];`
- `uint32 intoxication;`
- `uint32 spellSlotRefresh[EQ::spells::SPELL_GEM_COUNT];` — in ms
- `uint32 abilitySlotRefresh;`
- `uint8 haircolor;` — Player hair color
- `uint8 beardcolor;` — Player beard color
- `uint8 eyecolor1;` — Player left eye color
- `uint8 eyecolor2;` — Player right eye color
- `uint8 hairstyle;` — Player hair style
- `uint8 beard;` — Beard type
- `uint8 ability_time_seconds;` — The following four spots are unknown right now.....
- `uint8 ability_number;` — ability used
- `uint8 ability_time_minutes;`
- `uint8 ability_time_hours;` — place holder
- `uint8 unknown0306[6];` — @bp Spacer/Flag?
- `EQ::TextureMaterialProfile item_material;` — Item texture/material of worn/held items
- `uint8 unknown0348[44];`
- `EQ::TintProfile item_tint;`
- `AA_Array aa_array[MAX_PP_AA_ARRAY];`
- `float unknown2384;` — seen ~128, ~47
- `char servername[32];` — length probably not right
- `char title[32];` — length might be wrong
- `char suffix[32];` — length might be wrong
- `uint32 guildid2;`
- `uint32 exp;` — Current Experience
- `uint32 unknown2492;`
- `uint32 points;` — Unspent Practice points
- `uint32 mana;` — current mana
- `uint32 cur_hp;` — current hp
- `uint32 unknown2508;`
- `uint32 STR;` — Strength
- `uint32 STA;` — Stamina
- `uint32 CHA;` — Charisma
- `uint32 DEX;` — Dexterity
- `uint32 INT;` — Intelligence
- `uint32 AGI;` — Agility
- `uint32 WIS;` — Wisdom
- `uint8 face;` — Player face
- `uint8 unknown2541[47];`
- `uint8 languages[MAX_PP_LANGUAGE];`
- `uint8 unknown2616[4];`
- `int32 spell_book[EQ::spells::SPELLBOOK_SIZE];`
- `uint8 unknown4540[128];` — Was [428] all 0xff
- `uint32 mem_spells[EQ::spells::SPELL_GEM_COUNT];`
- `uint8 unknown4704[32];`
- `float y;` — Player y position
- `float x;` — Player x position
- `float z;` — Player z position
- `float heading;` — Direction player is facing
- `uint8 unknown4752[4];`
- `int32 platinum;` — Platinum Pieces on player
- `int32 gold;` — Gold Pieces on player
- `int32 silver;` — Silver Pieces on player
- `int32 copper;` — Copper Pieces on player
- `int32 platinum_bank;` — Platinum Pieces in Bank
- `int32 gold_bank;` — Gold Pieces in Bank
- `int32 silver_bank;` — Silver Pieces in Bank
- `int32 copper_bank;` — Copper Pieces in Bank
- `int32 platinum_cursor;` — Platinum on cursor
- `int32 gold_cursor;` — Gold on cursor
- `int32 silver_cursor;` — Silver on cursor
- `int32 copper_cursor;` — Copper on cursor
- `int32 platinum_shared;` — Platinum shared between characters
- `uint8 unknown4808[24];`
- `uint32 skills[MAX_PP_SKILL];` — [400] List of skills // 100 dword buffer
- `uint32 InnateSkills[MAX_PP_INNATE_SKILL];`
- `uint8 unknown5132[84];`
- `uint32 pvp2;`
- `uint32 unknown5420;`
- `uint32 pvptype;`
- `uint32 unknown5428;`
- `uint32 ability_down;` — Guessing
- `uint8 unknown5436[8];`
- `uint32 autosplit;` — not used right now
- `uint8 unknown5448[8];`
- `uint32 zone_change_count;` — Number of times user has zoned in their career (guessing)
- `uint8 unknown5460[16];`
- `uint32 drakkin_heritage;`
- `uint32 drakkin_tattoo;`
- `uint32 drakkin_details;`
- `uint32 expansions;` — expansion setting, bit field of expansions avaliable
- `int32 toxicity;` — from drinking potions, seems to increase by 3 each time you drink
- `char unknown5496[16];`
- `int32 hunger_level;`
- `int32 thirst_level;`
- `uint32 ability_up;`
- `char unknown5524[16];`
- `uint16 zone_id;` — Current zone of the player
- `uint16 zoneInstance;` — Instance ID
- `SpellBuff_Struct buffs[BUFF_COUNT];` — Buffs currently on the player
- `char groupMembers[6][64];`
- `char unknown6428[656];`
- `uint32 entityid;`
- `uint32 leadAAActive;`
- `uint32 unknown7092;`
- `int32 ldon_points_guk;` — client uses these as signed
- `int32 ldon_points_mir;`
- `int32 ldon_points_mmc;`
- `int32 ldon_points_ruj;`
- `int32 ldon_points_tak;`
- `int32 ldon_points_available;`
- `int32 ldon_wins_guk;`
- `int32 ldon_wins_mir;`
- `int32 ldon_wins_mmc;`
- `int32 ldon_wins_ruj;`
- `int32 ldon_wins_tak;`
- `int32 ldon_losses_guk;`
- `int32 ldon_losses_mir;`
- `int32 ldon_losses_mmc;`
- `int32 ldon_losses_ruj;`
- `int32 ldon_losses_tak;`
- `uint8 unknown7160[72];`
- `uint32 tribute_time_remaining;` — in miliseconds
- `uint32 showhelm;`
- `uint32 career_tribute_points;`
- `uint32 unknown7244;`
- `uint32 tribute_points;`
- `uint32 unknown7252;`
- `uint32 tribute_active;` — 1=active
- `Tribute_Struct tributes[EQ::invtype::TRIBUTE_SIZE];`
- `Disciplines_Struct disciplines;`
- `uint32 recastTimers[MAX_RECAST_TYPES];` — Timers (GMT of last use)
- `char unknown7780[160];`
- `uint32 endurance;`
- `uint32 group_leadership_exp;` — 0-1000
- `uint32 raid_leadership_exp;` — 0-2000
- `uint32 group_leadership_points;`
- `uint32 raid_leadership_points;`
- `LeadershipAA_Struct leader_abilities;`
- `uint8 unknown8088[132];`
- `uint32 air_remaining;`
- `uint32 PVPKills;`
- `uint32 PVPDeaths;`
- `uint32 PVPCurrentPoints;`
- `uint32 PVPCareerPoints;`
- `uint32 PVPBestKillStreak;`
- `uint32 PVPWorstDeathStreak;`
- `uint32 PVPCurrentKillStreak;`
- `PVPStatsEntry_Struct PVPLastKill;`
- `PVPStatsEntry_Struct PVPLastDeath;`
- `uint32 PVPNumberOfKillsInLast24Hours;`
- `PVPStatsEntry_Struct PVPRecentKills[50];`
- `uint32 aapoints_spent;`
- `uint32 expAA;`
- `uint32 aapoints;` — avaliable, unspent
- `uint8 unknown12844[36];`
- `Bandolier_Struct bandoliers[EQ::profile::BANDOLIERS_SIZE];`
- `uint8 unknown14160[4506];`
- `SuspendedMinion_Struct SuspendedMinion;` — No longer in use
- `uint32 timeentitledonaccount;`
- `PotionBelt_Struct potionbelt;` — there should be 3 more of these
- `uint8 unknown19568[8];`
- `uint32 currentRadCrystals;` — Current count of radiant crystals
- `uint32 careerRadCrystals;` — Total count of radiant crystals ever
- `uint32 currentEbonCrystals;` — Current count of ebon crystals
- `uint32 careerEbonCrystals;` — Total count of ebon crystals ever
- `uint8 groupAutoconsent;` — 0=off, 1=on
- `uint8 raidAutoconsent;` — 0=off, 1=on
- `uint8 guildAutoconsent;` — 0=off, 1=on
- `uint8 unknown19595[5];` — ***Placeholder (6/29/2005)
- `uint32 RestTimer;`
- `uint32 char_id;` — Found as part of bazaar revamp (5/15/2024)
- `bool shroud_native_stats_valid{};`
- `bool shroud_native_resources_valid{};`
- `uint32 shroud_native_stats[18]{};`
- `EQ::versions::MobVersion m_player_profile_version;`

### PlayerState_Struct L344

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L344-L347)

- `+0` `uint32 spawn_id;`
- `+4` `uint32 state;`

### PlayMP3_Struct L4456

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4456-L4458)

- `char filename[0];`

### PopupResponse_Struct L1920

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L1920-L1923)

- `+0` `uint32 unknown0000;`
- `+4` `uint32 popupid;`

### PotionBelt_Struct L794

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L794-L797)

- `PotionBeltItem_Struct Items[EQ::profile::POTION_BELT_SIZE];`

### PotionBeltItem_Struct L786

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 72 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L786-L791)

- `+0` `uint32 ID;`
- `+4` `uint32 Icon;`
- `+8` `char Name[64];`

### PVPLeaderBoard_Struct L5413

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 8024 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5413-L5423)

Referenced by: [OP_PVPLeaderBoardReply](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General-Later#op_pvpleaderboardreply)

- `+0` `uint32 Unknown0000;`
- `+4` `uint32 MyKills;`
- `+8` `uint32 MyTotalPoints;`
- `+12` `uint32 MyRank;`
- `+16` `uint32 MyDeaths;`
- `+20` `uint32 MyInfamy;`
- `+24` `PVPLeaderBoardEntry_Struct Entries[100];`

### PVPLeaderBoardDetailsReply_Struct L5432

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 168 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5432-L5447)

Referenced by: [OP_PVPLeaderBoardDetailsReply](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General-Later#op_pvpleaderboarddetailsreply)

- `+0` `char Name[64];`
- `+64` `uint8 Unknown064[64];`
- `+128` `uint32 Level;`
- `+132` `uint32 Race;`
- `+136` `uint32 Class;`
- `+140` `uint32 GuildID;`
- `+144` `uint32 TotalAA;`
- `+148` `uint32 Unknown148;`
- `+152` `uint32 Kills;`
- `+156` `uint32 Deaths;`
- `+160` `uint32 Infamy;`
- `+164` `uint32 Points;`

### PVPLeaderBoardDetailsRequest_Struct L5425

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 68 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5425-L5430)

- `+0` `uint32 Unknown00;`
- `+4` `char Name[64];`

### PVPLeaderBoardEntry_Struct L5395

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 80 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5395-L5403)

- `+0` `char Name[64];`
- `+64` `uint32 Kills;`
- `+68` `uint32 Deaths;`
- `+72` `uint32 TotalPoints;`
- `+76` `uint32 Infamy;`

### PVPLeaderBoardRequest_Struct L5407

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 4 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5407-L5411)

- `+0` `uint32 SortType;`

### PVPStats_Struct L5378

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 4612 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5378-L5393)

- `+0` `uint32 Kills;`
- `+4` `uint32 Deaths;`
- `+8` `uint32 PVPPointsAvailable;`
- `+12` `uint32 TotalPVPPoints;`
- `+16` `uint32 BestKillStreak;`
- `+20` `uint32 WorstDeathStreak;`
- `+24` `uint32 CurrentKillStreak;`
- `+28` `uint32 Infamy;`
- `+32` `uint32 Vitality;`
- `+36` `PVPStatsEntry_Struct LastDeath;`
- `+124` `PVPStatsEntry_Struct LastKill;`
- `+212` `PVPStatsEntry_Struct KillsLast24Hours[50];`

### PVPStatsEntry_Struct L735

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 88 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L735-L745)

- `+0` `char Name[64];`
- `+64` `uint32 Level;`
- `+68` `uint32 Race;`
- `+72` `uint32 Class;`
- `+76` `uint32 Zone;`
- `+80` `uint32 Time;`
- `+84` `uint32 Points;`

### QuestReward_Struct L2437

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2437-L2450)

- `uint32 mob_id;` — ID of mob awarding the client
- `uint32 target_id;`
- `uint32 exp_reward;`
- `uint32 faction;`
- `int32 faction_mod;`
- `uint32 copper;` — Gives copper to the client
- `uint32 silver;` — Gives silver to the client
- `uint32 gold;` — Gives gold to the client
- `uint32 platinum;` — Gives platinum to the client
- `int32 item_id[QUESTREWARD_COUNT];` — -1 for nothing
