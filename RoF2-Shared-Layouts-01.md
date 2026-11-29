[Protocol home](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Protocol) · [Opcode index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcode-Index) · [Layout index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layout-Index) · [Serialized formats](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Wire-Formats)

## Shared packet types · AA_Ability to Anonymous enum at L2102

Fields are shown in declaration order. Unknown fields retain their source names.

### AA_Ability L5137

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 16 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5137-L5142)

- `+0` `uint32 skill_id;`
- `+4` `uint32 base_value;`
- `+8` `uint32 limit_value;`
- `+12` `uint32 slot;`

### AA_Action L5188

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 16 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5188-L5193)

- `+0` `uint32 action;`
- `+4` `uint32 ability;`
- `+8` `uint32 target_id;`
- `+12` `uint32 exp_value;`

### AA_Array L727

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L727-L732)

- `+0` `uint32 AA;`
- `+4` `uint32 value;`
- `+8` `uint32 charges;`

### AAExpUpdate_Struct L5195

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5195-L5200)

- `+0` `uint32 unknown00;` — seems to be a value from AA_Action.ability
- `+4` `uint32 aapoints_unspent;`
- `+8` `uint8 aaxp_percent;` — % of exp that goes to AAs
- `+9` `uint8 unknown09[3];` — live dosent always zero these, so they arnt part of aaxp_percent

### AARankEffect_Struct L5127

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 16 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5127-L5133)

Referenced by: [OP_SendAATable](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Zone-Entry#op_sendaatable)

- `+0` `int32 effect_id;`
- `+4` `int32 base_value;`
- `+8` `int32 limit_value;`
- `+12` `int32 slot;`

### AARankInfo_Struct L5093

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 93 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5093-L5119)

Referenced by: [OP_SendAATable](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Zone-Entry#op_sendaatable)

- `+0` `uint32 id;`
- `+4` `int32 upper_hotkey_sid;`
- `+8` `int32 lower_hotkey_sid;`
- `+12` `int32 title_sid;`
- `+16` `int32 desc_sid;`
- `+20` `int32 level_req;`
- `+24` `int32 cost;`
- `+28` `uint32 seq;`
- `+32` `uint32 current_level;`
- `+36` `uint32 type;`
- `+40` `int32 spell;`
- `+44` `int32 spell_type;`
- `+48` `int32 spell_refresh;`
- `+52` `int32 classes;`
- `+56` `int32 max_level;`
- `+60` `int32 prev_id;`
- `+64` `int32 next_id;`
- `+68` `int32 total_cost;`
- `+72` `int32 expansion;`
- `+76` `int32 category;`
- `+80` `uint32 charges;`
- `+84` `uint8 grant_only;`
- `+85` `uint32 total_effects;`
- `+89` `uint32 total_prereqs;`

### AARankPrereq_Struct L5121

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5121-L5125)

- `+0` `int32 aa_id;`
- `+4` `int32 points;`

### AATable_Struct L5215

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5215-L5218)

Referenced by: [OP_RespondAA](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Zone-Entry#op_respondaa)

- `int32 aa_spent;` — Total AAs Spent
- `AA_Array aa_list[MAX_PP_AA_ARRAY];`

### AcceptNewTask_Struct L4647

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4647-L4651)

- `+0` `uint32 task_type;` — type sent in selection window
- `+4` `uint32 task_id;` — set to 0 for 'decline'
- `+8` `uint32 task_master_id;` — entity ID

### Action_Struct L1327

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 31 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L1327-L1347)

Referenced by: [OP_Action](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General#op_action)

- `+0` `uint16 target;` — id of target
- `+2` `uint16 source;` — id of caster
- `+4` `uint16 level;` — level of caster for spells, OSX dump says attack rating, guess spells use it for level
- `+6` `uint32 instrument_mod;` — OSX dump says base damage, spells use it for bard song (different from newer clients)
- `+10` `float force;`
- `+14` `float hit_heading;`
- `+18` `float hit_pitch;`
- `+22` `uint8 type;` — 231 (0xE7) for spells, skill
- `+23` `uint16 unknown23;` — OSX says min_damage
- `+25` `uint16 unknown25;` — OSX says tohit
- `+27` `uint16 spell;` — spell id being cast
- `+29` `uint8 spell_level;`
- `+30` `uint8 effect_flag;` — if this is 4, a buff icon is made

### Adventure_Purchase_Struct L2267

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 16 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2267-L2272)

- `+0` `uint32 Type;` — 1 = LDoN, 2 = Discord, 4 = Norrath's Keepers, 5 = Dark Reign
- `+4` `uint32 npcid;`
- `+8` `uint32 itemid;`
- `+12` `uint32 variable;`

### Adventure_Sell_Struct L2274

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 20 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2274-L2280)

Referenced by: [OP_AdventureMerchantSell](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Groups-Adventures#op_adventuremerchantsell)

- `+0` `uint32 unknown000;`
- `+4` `uint32 npcid;`
- `+8` `uint32 slot;`
- `+12` `uint32 charges;`
- `+16` `uint32 sell_price;`

### AdventureCountUpdate_Struct L2331

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2331-L2336)

- `+0` `uint32 current;`
- `+4` `uint32 total;`

### AdventureFinish_Struct L2299

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2299-L2303)

- `+0` `uint32 win_lose;` — Cofruben: 00 is a lose,01 is win.
- `+4` `uint32 points;`

### AdventureLeaderboard_Struct L2376

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 7220 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2376-L2384)

- `+0` `uint32 unknown000;`
- `+4` `uint32 unknown004;`
- `+8` `uint32 success;`
- `+12` `uint32 failure;`
- `+16` `uint32 our_rank;`
- `+20` `AdventureLeaderboardEntry_Struct entries[100];`

### AdventureLeaderboardEntry_Struct L2360

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 72 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2360-L2366)

- `+0` `char name[64];`
- `+64` `uint32 success;`
- `+68` `uint32 failure;`

### AdventureLeaderboardRequest_Struct L2368

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2368-L2374)

- `+0` `uint32 type;`
- `+4` `uint32 theme;`
- `+8` `uint32 risk;`

### AdventureMerchant_Struct L5060

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5060-L5063)

- `+0` `uint32 Type;` — 1 = LDoN, 2 = Discord, 4 = Norrath's Keepers, 5 = Dark Reign
- `+4` `uint32 entity_id;`

### AdventureObjective L111

Enum · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L111-L118)

- `Adventure_Random = 0`
- `Adventure_Assassinate = 1`
- `Adventure_Kill = 2`
- `Adventure_Collect = 3`
- `Adventure_Rescue = 4`

### AdventurePoints_Update_Struct L2283

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 140 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2283-L2297)

- `+0` `uint32 ldon_available_points;` — Total available points
- `+4` `uint8 unknown004[36];`
- `+40` `uint8 unknown040[16];`
- `+56` `uint32 ldon_guk_points;` — Earned Deepest Guk points
- `+60` `uint8 unknown060[16];`
- `+76` `uint32 ldon_mirugal_points;` — Earned Mirugal' Menagerie points
- `+80` `uint8 unknown080[16];`
- `+96` `uint32 ldon_mistmoore_points;` — Earned Mismoore Catacombs Points
- `+100` `uint8 unknown100[16];`
- `+116` `uint32 ldon_rujarkian_points;` — Earned Rujarkian Hills points
- `+120` `uint8 unknown120[16];`
- `+136` `uint32 ldon_takish_points;` — Earned Takish points

### AdventureRequest_Struct L2311

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2311-L2316)

- `+0` `uint32 risk;` — 1 normal,2 hard.
- `+4` `uint32 entity_id;`
- `+8` `uint32 type;`

### AdventureRequestResponse_Struct L2317

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 2084 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2317-L2329)

- `+0` `uint32 unknown000;`
- `+4` `char text[2048];`
- `+2052` `uint32 timetoenter;`
- `+2056` `uint32 timeleft;`
- `+2060` `uint32 risk;`
- `+2064` `float x;`
- `+2068` `float y;`
- `+2072` `float z;`
- `+2076` `uint32 showcompass;`
- `+2080` `uint32 unknown2080;`

### AdventureStats_Struct L2349

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 96 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2349-L2356)

Referenced by: [OP_AdventureStatsReply](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Groups-Adventures#op_adventurestatsreply)

- `+0` `AdventureStatsColumn_Struct success;`
- `+24` `AdventureStatsColumn_Struct failure;`
- `+48` `AdventureStatsColumn_Struct rank;`
- `+72` `AdventureStatsColumn_Struct rank2;`

### AdventureStatsColumn_Struct L2338

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 24 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2338-L2347)

- `+0` `uint32 total;`
- `+4` `uint32 guk;`
- `+8` `uint32 mir;`
- `+12` `uint32 mmc;`
- `+16` `uint32 ruj;`
- `+20` `uint32 tak;`

### AltAdvStats_Struct L5203

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5203-L5209)

- `+0` `uint32 experience;`
- `+4` `uint16 unspent;`
- `+6` `uint16 unknown006;`
- `+8` `uint8 percentage;`
- `+9` `uint8 unknown009[3];`

### AltChangeName_Struct L5879

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5879-L5883)

- `char new_name[64];`
- `char old_name[64];`
- `int response_code;`

### AltCurrencyDefinition_Struct L4418

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4418-L4421)

- `+0` `uint32 id;`
- `+4` `uint32 item_id;`

### AltCurrencyPopulate_Struct L5920

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5920-L5924)

Referenced by: [OP_AltCurrency](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General-Later#op_altcurrency)

- `uint32 opcode;` — 8 for populate
- `uint32 count;` — number of entries
- `AltCurrencyPopulateEntry_Struct entries[0];`

### AltCurrencyPopulateEntry_Struct L5910

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 24 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5910-L5918)

- `+0` `uint32 currency_number;` — corresponds to a dbstr id as well, the string matches what shows up in the "alternate currency" tab.
- `+4` `uint32 unknown00;` — always 1
- `+8` `uint32 currency_number2;` — always same as currency number
- `+12` `uint32 item_id;` — appears to be the item id
- `+16` `uint32 item_icon;` — actual icon
- `+20` `uint32 stack_size;` — most are set to 1000, the stack size for the item; should match db i think or there will be problems.

### AltCurrencyPurchaseItem_Struct L5982

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5982-L5986)

- `+0` `uint32 merchant_entity_id;`
- `+4` `uint32 item_id;`
- `+8` `uint32 unknown008;`

### AltCurrencyReclaim_Struct L5990

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 16 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5990-L5995)

- `+0` `uint32 currency_id;`
- `+4` `uint32 unknown004;`
- `+8` `uint32 count;`
- `+12` `uint32 reclaim_flag;` — 1 = this is reclaim

### AltCurrencySelectItem_Struct L5940

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 80 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5940-L5961)

Referenced by: [OP_AltCurrencySellSelection](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General-Later#op_altcurrencysellselection)

- `+0` `uint32 merchant_entity_id;`
- `+4` `uint32 slot_id;`
- `+8` `uint32 unknown008;`
- `+12` `uint32 unknown012;`
- `+16` `uint32 unknown016;`
- `+20` `uint32 unknown020;`
- `+24` `uint32 unknown024;`
- `+28` `uint32 unknown028;`
- `+32` `uint32 unknown032;`
- `+36` `uint32 unknown036;`
- `+40` `uint32 unknown040;`
- `+44` `uint32 unknown044;`
- `+48` `uint32 unknown048;`
- `+52` `uint32 unknown052;`
- `+56` `uint32 unknown056;`
- `+60` `uint32 unknown060;`
- `+64` `uint32 unknown064;`
- `+68` `uint32 unknown068;`
- `+72` `uint32 unknown072;`
- `+76` `uint32 unknown076;`

### AltCurrencySelectItemReply_Struct L5967

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 88 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5967-L5978)

Referenced by: [OP_AltCurrencySellSelection](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General-Later#op_altcurrencysellselection)

- `+0` `uint32 unknown000;`
- `+4` `uint8 unknown004;`
- `+5` `uint8 unknown005;`
- `+6` `uint16 unknown006;` — 0xffff
- `+8` `uint16 unknown008;` — 0xffff
- `+10` `char item_name[64];`
- `+74` `uint16 unknown074;`
- `+76` `uint32 cost;`
- `+80` `uint32 unknown080;`
- `+84` `uint32 unknown084;`

### AltCurrencySellItem_Struct L5997

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 16 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5997-L6002)

Referenced by: [OP_AltCurrencySell](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General-Later#op_altcurrencysell)

- `+0` `uint32 merchant_entity_id;`
- `+4` `uint32 slot_id;`
- `+8` `uint32 charges;`
- `+12` `uint32 cost;`

### AltCurrencyUpdate_Struct L5928

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 88 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5928-L5936)

Referenced by: [OP_AltCurrency](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General-Later#op_altcurrency)

- `+0` `uint32 opcode;` — 7 for update
- `+4` `char name[64];` — name of client (who knows why just do it)
- `+68` `uint32 currency_number;` — matches currency_number from populate entry
- `+72` `uint32 unknown072;` — always 1
- `+76` `uint32 amount;` — new amount
- `+80` `uint32 unknown080;` — seen 0
- `+84` `uint32 unknown084;` — seen 0

### Animation_Struct L1317

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 4 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L1317-L1322)

Referenced by: [OP_Animation](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General#op_animation)

- `+0` `uint16 spawnid;`
- `+2` `uint8 speed;`
- `+3` `uint8 action;`

### AnnoyingZoneUnknown_Struct L5237

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5237-L5240)

- `+0` `uint32 entity_id;`
- `+4` `uint32 value;` — always 4

### Anonymous enum at L2102 L2102

Enum · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2102-L2105)

- `LFPOff = 0`
- `LFPOn = 1`
- `LFPMemberUpdate = 255` — Internal use, not sent by client
