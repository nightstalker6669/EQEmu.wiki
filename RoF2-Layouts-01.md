[Protocol home](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Protocol) · [Opcode index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcode-Index) · [Layout index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layout-Index) · [Serialized formats](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Wire-Formats)

## RoF2 patch layouts · AA_Ability to Animation_Struct

Fields are shown in declaration order. Unknown fields retain their source names.

### AA_Ability L4581

Struct · Source-defined layout · 16 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4581-L4587)

Referenced by: [OP_SendAATable](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Zone-Entry#op_sendaatable)

- `+0` `uint32 skill_id;`
- `+4` `uint32 base_value;`
- `+8` `uint32 limit_value;`
- `+12` `uint32 slot;`

### AA_Action L4633

Struct · Source-defined layout · 16 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4633-L4639)

- `+0` `uint32 action;`
- `+4` `uint32 ability;`
- `+8` `uint32 target_id;`
- `+12` `uint32 exp_value;`

### AA_Array L911

Struct · Source-defined layout · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L911-L916)

- `+0` `uint32 AA;`
- `+4` `uint32 value;`
- `+8` `uint32 charges;` — expendable charges

### AA_List L4629

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4629-L4631)

- `SendAA_Struct* aa[0];`

### AAExpUpdate_Struct L4642

Struct · Source-defined layout · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4642-L4648)

- `+0` `uint32 unknown00;` — seems to be a value from AA_Action.ability
- `+4` `uint32 aapoints_unspent;`
- `+8` `uint8 aaxp_percent;` — % of exp that goes to AAs
- `+9` `uint8 unknown09[3];` — live doesn't always zero these, so they arnt part of aaxp_percent

### AATable_Struct L4663

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4663-L4671)

Referenced by: [OP_RespondAA](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Zone-Entry#op_respondaa)

- `uint32 aa_spent;` — Total AAs Spent
- `uint32 aapoints_assigned;` — Number of Assigned AA points - Seen 206 (total of the 4 fields below)
- `uint32 aa_spent_general;` — Seen 63
- `uint32 aa_spent_archetype;` — Seen 40
- `uint32 aa_spent_class;` — Seen 103
- `uint32 aa_spent_special;` — Seen 0
- `AA_Array aa_list[MAX_PP_AA_ARRAY];`

### AcceptNewTask_Struct L4186

Struct · Source-defined layout · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4186-L4190)

- `+0` `uint32 unknown00;`
- `+4` `uint32 task_id;` — set to 0 for 'decline'
- `+8` `uint32 task_master_id;` — entity ID

### Action_Struct L1464

Struct · Source-defined layout · 39 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L1464-L1481)

- `+0` `uint16 target;` — id of target
- `+2` `uint16 source;` — id of caster
- `+4` `uint16 level;` — level of caster for spells, OSX dump says attack rating, guess spells use it for level
- `+6` `uint32 unknown06;` — OSX dump says base_damage, was used for bard mod too, this is 0'd :(
- `+10` `float instrument_mod;`
- `+14` `float force;`
- `+18` `float hit_heading;`
- `+22` `float hit_pitch;`
- `+26` `uint8 type;` — 231 (0xE7) for spells, skill
- `+27` `uint32 damage;` — OSX says min_damage
- `+31` `uint16 unknown31;` — OSX says tohit
- `+33` `uint32 spell;` — spell id being cast
- `+37` `uint8 spell_level;` — level of caster again? Or maybe the castee
- `+38` `uint8 effect_flag;` — if this is 4, the effect is valid: or if two are sent at the same time?

### ActionAlt_Struct L1486

Struct · Source-defined layout · 56 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L1486-L1506)

Referenced by: [OP_Action](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General#op_action)

- `+0` `uint16 target;` — id of target
- `+2` `uint16 source;` — id of caster
- `+4` `uint16 level;` — level of caster for spells, OSX dump says attack rating, guess spells use it for level
- `+6` `uint32 unknown06;` — OSX dump says base_damage, was used for bard mod too, this is 0'd :(
- `+10` `float instrument_mod;`
- `+14` `float force;`
- `+18` `float hit_heading;`
- `+22` `float hit_pitch;`
- `+26` `uint8 type;` — 231 (0xE7) for spells, skill
- `+27` `uint32 damage;` — OSX says min_damage
- `+31` `uint16 unknown31;` — OSX says tohit
- `+33` `uint32 spell;` — spell id being cast
- `+37` `uint8 spell_level;` — level of caster again? Or maybe the castee
- `+38` `uint8 effect_flag;` — if this is 4, the effect is valid: or if two are sent at the same time?
- `+39` `uint8 spell_gem;`
- `+40` `InventorySlot_Struct slot;`
- `+52` `uint32 item_cast_type;` — ItemSpellTypes enum from MQ2

### Adventure_Purchase_Struct L2423

Struct · Source-defined layout · 16 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2423-L2428)

- `+0` `uint32 some_flag;` — set to 1 generally...
- `+4` `uint32 npcid;`
- `+8` `uint32 itemid;`
- `+12` `uint32 variable;`

### Adventure_Sell_Struct L2430

Struct · Source-defined layout · 24 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2430-L2437)

Referenced by: [OP_AdventureMerchantSell](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Groups-Adventures#op_adventuremerchantsell)

- `+0` `uint32 unknown000;` — 0x01 - Stack Size/Charges?
- `+4` `uint32 npcid;`
- `+8` `TypelessInventorySlot_Struct inventory_slot;`
- `+16` `uint32 charges;`
- `+20` `uint32 sell_price;`

### AdventureFinish_Struct L2451

Struct · Source-defined layout · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2451-L2454)

- `+0` `uint32 win_lose;` — Cofruben: 00 is a lose,01 is win.
- `+4` `uint32 points;`

### AdventureInfo L143

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L143-L159)

- `uint32 QuestID;`
- `uint32 NPCID;`
- `bool in_use;`
- `uint32 status;`
- `bool ShowCompass;`
- `uint32 Objetive;` — can be item to collect,mobs to kill,boss to kill and someone to rescue.
- `uint32 ObjetiveValue;` — number of items,or number of needed mob kills.
- `char text[512];`
- `uint8 type;`
- `uint32 minutes;`
- `uint32 points;`
- `float x;`
- `float y;`
- `uint32 zoneid;`
- `uint32 zonedungeonid;`

### AdventureLeaderboard_Struct L2483

Struct · Source-defined layout · 20 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2483-L2491)

- `+0` `uint32 unknown000;`
- `+4` `uint32 unknown004;`
- `+8` `uint32 success;`
- `+12` `uint32 failure;`
- `+16` `uint32 our_rank;`

### AdventureLeaderboardEntry_Struct L2475

Struct · Source-defined layout · 72 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2475-L2481)

- `+0` `char name[64];`
- `+64` `uint32 success;`
- `+68` `uint32 failure;`

### AdventureMerchant_Struct L4551

Struct · Source-defined layout · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4551-L4554)

- `+0` `uint32 unknown_flag;` — seems to be 1
- `+4` `uint32 entity_id;`

### AdventurePoints_Update_Struct L2439

Struct · Source-defined layout · 260 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2439-L2448)

- `+0` `uint32 ldon_available_points;` — Total available points
- `+4` `uint8 unkown_apu004[20];`
- `+24` `uint32 ldon_guk_points;` — Earned Deepest Guk points
- `+28` `uint32 ldon_mirugal_points;` — Earned Mirugal' Mebagerie points
- `+32` `uint32 ldon_mistmoore_points;` — Earned Mismoore Catacombs Points
- `+36` `uint32 ldon_rujarkian_points;` — Earned Rujarkian Hills points
- `+40` `uint32 ldon_takish_points;` — Earned Takish points
- `+44` `uint8 unknown_apu042[216];`

### AdventureRequest_Struct L2456

Struct · Source-defined layout · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2456-L2459)

- `+0` `uint32 risk;` — 1 normal,2 hard.
- `+4` `uint32 entity_id;`

### AdventureRequestResponse_Struct L2460

Struct · Source-defined layout · 2084 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2460-L2471)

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

### AltAdvStats_Struct L4650

Struct · Source-defined layout · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4650-L4657)

- `+0` `uint32 experience;`
- `+4` `uint16 unspent;`
- `+6` `uint16 unknown006;`
- `+8` `uint8 percentage;`
- `+9` `uint8 unknown009[3];`

### AltCurrencyDefinition_Struct L2310

Struct · Source-defined layout · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2310-L2313)

- `+0` `uint32 id;`
- `+4` `uint32 item_id;`

### AltCurrencyPopulate_Struct L2336

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2336-L2340)

Referenced by: [OP_AltCurrency](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General-Later#op_altcurrency)

- `uint32 opcode;` — 8 for populate
- `uint32 count;` — number of entries
- `AltCurrencyPopulateEntry_Struct entries[0];`

### AltCurrencyPopulateEntry_Struct L2324

Struct · Source-defined layout · 25 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2324-L2334)

Referenced by: [OP_AltCurrency](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General-Later#op_altcurrency)

- `+0` `uint32 currency_number;` — corresponds to a dbstr id as well, the string matches what shows up in the "alternate currency" tab.
- `+4` `uint32 unknown00;` — always 1
- `+8` `uint32 currency_number2;` — always same as currency number
- `+12` `uint32 item_id;` — appears to be the item id
- `+16` `uint32 item_icon;` — actual icon
- `+20` `uint32 stack_size;` — most are set to 1000, the stack size for the item; should match db i think or there will be problems.
- `+24` `uint8 display;` — If set to 0, will not display by default.

### AltCurrencyPurchaseItem_Struct L2399

Struct · Source-defined layout · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2399-L2403)

- `+0` `uint32 merchant_entity_id;`
- `+4` `uint32 item_id;`
- `+8` `uint32 unknown008;`

### AltCurrencyReclaim_Struct L2407

Struct · Source-defined layout · 16 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2407-L2412)

- `+0` `uint32 currency_id;`
- `+4` `uint32 unknown004;`
- `+8` `uint32 count;`
- `+12` `uint32 reclaim_flag;` — 1 = this is reclaim

### AltCurrencySelectItem_Struct L2356

Struct · Source-defined layout · 80 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2356-L2378)

Referenced by: [OP_AltCurrencySellSelection](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General-Later#op_altcurrencysellselection)

- `+0` `uint32 merchant_entity_id;`
- `+4` `TypelessInventorySlot_Struct inventory_slot;`
- `+12` `uint32 unknown008;`
- `+16` `uint32 unknown012;`
- `+20` `uint32 unknown016;`
- `+24` `uint32 unknown020;`
- `+28` `uint32 unknown024;`
- `+32` `uint32 unknown028;`
- `+36` `uint32 unknown032;`
- `+40` `uint32 unknown036;`
- `+44` `uint32 unknown040;`
- `+48` `uint32 unknown044;`
- `+52` `uint32 unknown048;`
- `+56` `uint32 unknown052;`
- `+60` `uint32 unknown056;`
- `+64` `uint32 unknown060;`
- `+68` `uint32 unknown064;`
- `+72` `uint32 unknown068;`
- `+76` `uint32 unknown072;`

### AltCurrencySelectItemReply_Struct L2384

Struct · Source-defined layout · 88 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2384-L2395)

- `+0` `uint32 unknown000;`
- `+4` `uint8 unknown004;`
- `+5` `uint8 unknown005;`
- `+6` `uint8 unknown006;`
- `+7` `uint8 unknown007;`
- `+8` `char item_name[64];`
- `+72` `uint32 unknown074;`
- `+76` `uint32 cost;`
- `+80` `uint32 unknown080;`
- `+84` `uint32 unknown084;`

### AltCurrencySellItem_Struct L2414

Struct · Source-defined layout · 20 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2414-L2421)

Referenced by: [OP_AltCurrencySell](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General-Later#op_altcurrencysell)

- `+0` `uint32 merchant_entity_id;`
- `+4` `TypelessInventorySlot_Struct inventory_slot;`
- `+12` `uint32 charges;`
- `+16` `uint32 cost;`

### AltCurrencyUpdate_Struct L2344

Struct · Source-defined layout · 88 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2344-L2352)

- `+0` `uint32 opcode;` — 7 for update
- `+4` `char name[64];` — name of client (who knows why just do it)
- `+68` `uint32 currency_number;` — matches currency_number from populate entry
- `+72` `uint32 unknown072;` — always 1
- `+76` `uint32 amount;` — new amount
- `+80` `uint32 unknown080;` — seen 0
- `+84` `uint32 unknown084;` — seen 0

### Animation_Struct L1454

Struct · Source-defined layout · 4 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L1454-L1459)

Referenced by: [OP_Animation](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General#op_animation)

- `+0` `uint16 spawnid;`
- `+2` `uint8 action;`
- `+3` `uint8 speed;`
