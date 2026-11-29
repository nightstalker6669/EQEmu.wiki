[Protocol home](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Protocol) · [Opcode index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcode-Index) · [Layout index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layout-Index) · [Serialized formats](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Wire-Formats)

## RoF2 patch layouts · TintProfile anonymous union at L185 to TypelessInventorySlot_Struct

Fields are shown in declaration order. Unknown fields retain their source names.

### TintProfile anonymous union at L185 L185

Union · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L185-L198)

- [Anonymous struct at L186](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-02#anonymous-struct-at-l186-l186)
- `Tint_Struct Slot[EQ::textures::materialCount];`

### TitleEntry_Struct L4077

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4077-L4081)

- `uint32 skill_id;`
- `uint32 skill_value;`
- `char title[1];`

### TitleList_Struct L4095

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4095-L4099)

- `uint32 title_count;`
- `TitleListEntry_Struct titles[0];` — list of title structs

### TitleListEntry_Struct L4089

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4089-L4093)

- `uint32 unknown0;` — title ID
- `char prefix[1];` — variable length, null terminated
- `char postfix[1];` — variable length, null terminated

### Titles_Struct L4083

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4083-L4086)

- `uint32 title_count;`
- `TitleEntry_Struct titles[0];`

### Track_Struct L3484

Struct · Source-defined layout · 76 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3484-L3493)

- `+0` `uint32 entityid;`
- `+4` `float distance;`
- `+8` `uint8 level;`
- `+9` `uint8 is_npc;`
- `+10` `char name[64];`
- `+74` `uint8 is_pet;`
- `+75` `uint8 is_merc;`

### Tracking_Struct L3495

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3495-L3498)

- `uint16 entry_count;`
- `Track_Struct Entrys[0];`

### TrackTarget_Struct L3500

Struct · Source-defined layout · 4 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3500-L3503)

- `+0` `uint32 EntityID;`

### TradeAccept_Struct L2704

Struct · Source-defined layout · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2704-L2708)

- `+0` `uint32 from_mob_id;`
- `+4` `uint32 unknown4;` — seems to be garbage

### TradeCoin_Struct L1872

Struct · Source-defined layout · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L1872-L1878)

- `+0` `uint32 trader;`
- `+4` `uint8 slot;`
- `+5` `uint16 unknown5;`
- `+7` `uint8 unknown7;`
- `+8` `uint32 amount;`

### TradeMoneyUpdate_Struct L1879

Struct · Source-defined layout · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L1879-L1883)

- `+0` `uint32 trader;`
- `+4` `uint32 type;`
- `+8` `uint32 amount;`

### Trader_ShowItems_Struct L3626

Struct · Source-defined layout · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3626-L3631)

Referenced by: [OP_Trader](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce#op_trader)

- `+0` `uint32 action;`
- `+4` `uint32 entity_id;`
- `+8` `uint32 unknown_008;`

### TraderBuy_Struct L3640

Struct · Source-defined layout · 284 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3640-L3658)

Referenced by: [OP_Trader](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce#op_trader), [OP_TraderBuy](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce#op_traderbuy), [OP_TraderShop](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce#op_tradershop)

- `+0` `uint32 action;`
- `+4` `uint32 method;`
- `+8` `uint32 sub_action;`
- `+12` `uint32 unknown_012;`
- `+16` `uint32 trader_id;`
- `+20` `char buyer_name[64];`
- `+84` `char seller_name[64];`
- `+148` `char unknown_148[32];`
- `+180` `char item_name[64];`
- `+244` `char serial_number[17];`
- `+261` `char unknown_261[3];`
- `+264` `uint32 item_id;`
- `+268` `uint32 price;`
- `+272` `uint32 already_sold;`
- `+276` `uint32 unknown_276;`
- `+280` `uint32 quantity;`

### TraderClick_Struct L3683

Struct · Source-defined layout · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3683-L3688)

Referenced by: [OP_TraderShop](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce#op_tradershop)

- `+0` `uint32 action;`
- `+4` `uint32 trader_id;`
- `+8` `uint32 unknown_008;`

### TraderDelItem_Struct L3675

Struct · Source-defined layout · 29 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3675-L3681)

Referenced by: [OP_TraderDelItem](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce#op_traderdelitem)

- `+0` `uint32 Unknown000;`
- `+4` `uint32 TraderID;`
- `+8` `char SerialNumber[17];`
- `+25` `uint32 Unknown012;`

### TradeRequest_Struct L2698

Struct · Source-defined layout · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2698-L2702)

- `+0` `uint32 to_mob_id;`
- `+4` `uint32 from_mob_id;`

### TraderItemSerial_Struct L3580

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3580-L3588)

Referenced by: [OP_Trader](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce#op_trader)

- `char serial_number[17];`
- `uint8 unknown_018;`

### TraderItemUpdate_Struct L3660

Struct · Source-defined layout · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3660-L3666)

- `+0` `uint32 unknown0;`
- `+4` `uint32 traderid;`
- `+8` `uint8 fromslot;`
- `+9` `uint8 toslot;`
- `+10` `uint16 charges;`

### TraderPriceUpdate_Struct L3618

Struct · Source-defined layout · 32 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3618-L3624)

Referenced by: [OP_Trader](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce#op_trader)

- `+0` `uint32 action;`
- `+4` `char serial_number[17];`
- `+21` `char unknown_021[3];`
- `+24` `uint32 unknown_024;`
- `+28` `uint32 new_price;`

### TraderStatus_Struct L3633

Struct · Source-defined layout · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3633-L3638)

Referenced by: [OP_Trader](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce#op_trader)

- `+0` `uint32 action;`
- `+4` `uint32 sub_action;`
- `+8` `uint32 uknown_008;`

### TradeskillFavorites_Struct L3967

Struct · Source-defined layout · 2008 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3967-L3971)

- `+0` `uint32 object_type;`
- `+4` `uint32 some_id;`
- `+8` `uint32 favorite_recipes[500];`

### TradeSkillRecipeInspect_Struct L3960

Struct · Source-defined layout · 72 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3960-L3963)

- `+0` `uint32 recipe_id;`
- `+4` `uint32 padding[17];`

### Tribute_Struct L930

Struct · Source-defined layout · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L930-L933)

- `+0` `uint32 tribute;`
- `+4` `uint32 tier;`

### TributeAbility_Struct L3882

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3882-L3888)

Referenced by: [OP_TributeInfo](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Zone-Entry#op_tributeinfo)

- `uint32 tribute_id;` — backwards byte order!
- `uint32 tier_count;` — backwards byte order!
- `TributeLevel_Struct tiers[MAX_TRIBUTE_TIERS];`
- `uint32 unknown128;` — New to RoF2
- `char name[0];`

### TributeInfo_Struct L3907

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3907-L3912)

- `uint32 active;` — 0 == inactive, 1 == active
- `uint32 tributes[MAX_PLAYER_TRIBUTES];` — -1 == NONE
- `uint32 tiers[MAX_PLAYER_TRIBUTES];` — all 00's
- `uint32 tribute_master_id;`

### TributeItem_Struct L3914

Struct · Source-defined layout · 24 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3914-L3921)

Referenced by: [OP_TributeItem](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Groups-Adventures#op_tributeitem)

- `+0` `InventorySlot_Struct inventory_slot;`
- `+12` `uint32 quantity;`
- `+16` `uint32 tribute_master_id;`
- `+20` `int32 tribute_points;`

### TributeLevel_Struct L3876

Struct · Source-defined layout · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3876-L3880)

- `+0` `uint32 level;` — backwards byte order!
- `+4` `uint32 tribute_item_id;` — backwards byte order!
- `+8` `uint32 cost;` — backwards byte order!

### TributeMoney_Struct L3930

Struct · Source-defined layout · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3930-L3934)

- `+0` `uint32 platinum;`
- `+4` `uint32 tribute_master_id;`
- `+8` `int32 tribute_points;`

### TributePoint_Struct L3923

Struct · Source-defined layout · 16 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3923-L3928)

- `+0` `int32 tribute_points;`
- `+4` `uint32 unknown04;`
- `+8` `int32 career_tribute_points;`
- `+12` `uint32 unknown12;`

### TypelessInventorySlot_Struct L70

Struct · Source-defined layout · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L70-L77)

- `+0` `int16 Slot;`
- `+2` `int16 SubIndex;`
- `+4` `int16 AugIndex;`
- `+6` `int16 Unknown01;`
