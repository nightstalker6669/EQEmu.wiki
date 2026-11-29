[Protocol home](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Protocol) · [Opcode index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcode-Index) · [Layout index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layout-Index) · [Serialized formats](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Wire-Formats)

## RoF2 patch layouts · BandolierSet_Struct to BuyerItemSearchResults_Struct

Fields are shown in declaration order. Unknown fields retain their source names.

### BandolierSet_Struct L4512

Struct · Source-defined layout · 40 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4512-L4517)

- `+0` `uint32 Action;`
- `+4` `uint8 Number;`
- `+5` `uint8 Unknown05[35];`

### BankerChange_Struct L4348

Struct · Source-defined layout · 32 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4348-L4358)

- `+0` `uint32 platinum;`
- `+4` `uint32 gold;`
- `+8` `uint32 silver;`
- `+12` `uint32 copper;`
- `+16` `uint32 platinum_bank;`
- `+20` `uint32 gold_bank;`
- `+24` `uint32 silver_bank;`
- `+28` `uint32 copper_bank;`

### BarterItemSearchLinkRequest_Struct L3167

Struct · Source-defined layout · 32 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3167-L3176)

Referenced by: [OP_Barter](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce#op_barter)

- `+0` `uint32 action;`
- `+4` `uint32 unknown_004;`
- `+8` `uint32 seller_id;`
- `+12` `uint32 buyer_id;`
- `+16` `uint32 unknown_016;`
- `+20` `uint32 slot_id;` — 0xffffffff main buy line 0x0 trade_item_1, 0x1 trade_item_2
- `+24` `uint32 item_id;`
- `+28` `uint32 unknown_028;`

### BazaarDeliveryCost_Struct L3297

Struct · Source-defined layout · 16 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3297-L3302)

- `+0` `uint32 action;`
- `+4` `uint32 voucher_delivery_cost;`
- `+8` `float parcel_deliver_cost;` — percentage of item cost
- `+12` `uint32 unknown_010;`

### BazaarInspect_Struct L3334

Struct · Source-defined layout · 40 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3334-L3342)

Referenced by: [OP_TraderShop](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce#op_tradershop)

- `+0` `uint32 action;`
- `+4` `uint32 unknown_004;`
- `+8` `uint32 trader_id;`
- `+12` `char serial_number[17];`
- `+29` `char unknown_029[3];`
- `+32` `uint32 item_id;`
- `+36` `uint32 unknown_036;`

### BazaarReturnDone_Struct L3354

Struct · Source-defined layout · 20 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3354-L3360)

- `+0` `uint32 Type;`
- `+4` `uint32 TraderID;`
- `+8` `uint32 Unknown008;`
- `+12` `uint32 Unknown012;`
- `+16` `uint32 Unknown016;`

### BazaarSearch_Struct L3311

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3311-L3332)

Referenced by: [OP_TraderShop](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce#op_tradershop)

- `uint32 action;`
- `uint8 search_scope;` — 1 all traders 0 local traders
- `uint8 unknown_005{0};`
- `uint16 unknown_006{0};`
- `uint32 unknown_008{0};`
- `uint32 unknown_012{0};`
- `uint32 trader_id;`
- `uint32 _class;`
- `uint32 race;`
- `uint32 item_stat;`
- `uint32 slot;`
- `uint32 type;`
- `char item_name[64];`
- `uint32 min_cost;`
- `uint32 max_cost;`
- `uint32 min_level;`
- `uint32 max_level;`
- `uint32 max_results;`
- `uint32 prestige;`
- `uint32 augment;`

### BazaarSearchDetails_Struct L3362

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3362-L3371)

- `uint32 trader_id;`
- `char serial_num[17];`
- `uint32 cost;`
- `uint32 quanity;`
- `uint32 id;`
- `uint32 icon;`
- `char name[1];`
- `uint32 stat;`

### BazaarSearchResults_Struct L3373

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3373-L3379)

- `uint32 unknown000;`
- `uint16 zone_id;`
- `uint32 entity_id;`
- `uint32 num_items;`
- `BazaarSearchDetails_Struct items[];`

### BazaarWelcome_Struct L3304

Struct · Source-defined layout · 16 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3304-L3309)

Referenced by: [OP_BazaarSearch](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce#op_bazaarsearch)

- `+0` `uint32 action;`
- `+4` `uint32 unknown_004;`
- `+8` `uint32 num_of_traders;`
- `+12` `uint32 num_of_items;`

### BazaarWindowRemoveTrader_Struct L3613

Struct · Source-defined layout · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3613-L3616)

Referenced by: [OP_BecomeTrader](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce#op_becometrader)

- `+0` `uint32 action;`
- `+4` `uint32 trader_id;`

### BazaarWindowStart_Struct L3291

Struct · Source-defined layout · 4 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3291-L3295)

- `+0` `uint8 Action;`
- `+1` `uint8 Unknown001;`
- `+2` `uint16 Unknown002;`

### BecomeCorpse_Struct L1558

Struct · Source-defined layout · 16 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L1558-L1563)

- `+0` `uint32 spawn_id;`
- `+4` `float y;`
- `+8` `float x;`
- `+12` `float z;`

### BecomeNPC_Struct L3076

Struct · Source-defined layout · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3076-L3079)

- `+0` `uint32 id;`
- `+4` `int32 maxlevel;`

### BecomeTrader_Struct L3608

Struct · Source-defined layout · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3608-L3611)

Referenced by: [OP_BecomeTrader](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce#op_becometrader)

- `+0` `uint32 entity_id;`
- `+4` `uint32 action;`

### BeginCast_Struct L720

Struct · Source-defined layout · 10 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L720-L726)

Referenced by: [OP_BeginCast](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General#op_begincast)

- `+0` `int32 spell_id;`
- `+4` `uint16 caster_id;`
- `+6` `uint32 cast_time;` — in miliseconds

### BeginTrader_Struct L3590

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3590-L3595)

Referenced by: [OP_Trader](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce#op_trader)

- `uint32 action;`
- `TraderItemSerial_Struct items[200];`
- `uint32 item_cost[200];`

### BindStruct L1059

Struct · Source-defined layout · 20 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L1059-L1066)

- `+0` `uint32 zone_id;`
- `+4` `float x;`
- `+8` `float y;`
- `+12` `float z;`
- `+16` `float heading;`

### BindWound_Struct L1410

Struct · Source-defined layout · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L1410-L1416)

- `+0` `uint16 to;` — TargetID
- `+2` `uint16 unknown2;` — ***Placeholder
- `+4` `uint16 type;`
- `+6` `uint16 unknown6;`

### BlockedBuffs_Struct L4700

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4700-L4707)

Referenced by: [OP_BlockedBuffs](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Zone-Entry#op_blockedbuffs)

- `int32 SpellID[BLOCKED_BUFF_COUNT];`
- `uint32 Count;`
- `uint8 Pet;`
- `uint8 Initialise;`
- `uint16 Flags;`

### BookButton_Struct L2931

Struct · Source-defined layout · 16 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2931-L2937)

Referenced by: [OP_BookButton](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General-Later#op_bookbutton)

- `+0` `TypelessInventorySlot_Struct slot;` — book ItemIndex (with int16_t alignment padding)
- `+8` `int32 target_id;` — client's target when using the book button
- `+12` `int32 unused;` — always 0 from button packets

### BookRequest_Struct L2919

Struct · Source-defined layout · 8216 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2919-L2928)

Referenced by: [OP_ReadBook](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General-Later#op_readbook)

- `+0` `uint32 window;` — where to display the text (0xFFFFFFFF means new window).
- `+4` `TypelessInventorySlot_Struct invslot;` — book ItemIndex (with int16_t alignment padding)
- `+12` `uint32 type;` — 0 = Scroll, 1 = Book, 2 = Item Info. Possibly others
- `+16` `uint32 target_id;` — client's target when using the book
- `+20` `uint8 can_cast;` — show Cast Spell button in book window
- `+21` `uint8 can_scribe;` — show Scribe button in book window
- `+22` `char txtfile[8194];`

### BookText_Struct L2911

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2911-L2915)

- `uint8 window;` — where to display the text (0xFF means new window)
- `uint8 type;` — type: 0=scroll, 1=book, 2=item info.. prolly
- `char booktext[1];` — Variable Length - was 1

### BuffIcon_Struct L802

Struct · Source-defined layout · Inactive example · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L802-L808)

- `uint32 entity_id;`
- `uint32 unknown004;`
- `uint8 all_buffs;` — 1 when updating all buffs, 0 when doing one
- `uint16 count;`
- `BuffIconEntry_Struct entires[0];`

### BuffIconEntry_Struct L792

Struct · Source-defined layout · Inactive example · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L792-L799)

- `uint32 buff_slot;`
- `int32 spell_id;`
- `uint32 tics_remaining;`
- `uint32 num_hits;`

### BuffRemoveRequest_Struct L783

Struct · Source-defined layout · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L783-L788)

Referenced by: [OP_BuffRemoveRequest](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General#op_buffremoverequest)

- `+0` `uint32 SlotID;`
- `+4` `uint32 EntityID;`

### BulkItemPacket_Struct L1774

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L1774-L1778)

- `char SerializedItem[0];`

### Buyer_SetAppearance_Struct L3185

Struct · Source-defined layout · 76 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3185-L3190)

Referenced by: [OP_Barter](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce#op_barter)

- `+0` `uint32 action;`
- `+4` `uint32 entity_id;`
- `+8` `char unknown[64];`
- `+72` `uint32 enabled;`

### BuyerItemSearchResultEntry_Struct L3255

Struct · Source-defined layout · 76 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3255-L3260)

Referenced by: [OP_Barter](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce#op_barter)

- `+0` `char item_name[64];`
- `+64` `uint32 item_id;`
- `+68` `uint32 item_icon;`
- `+72` `uint32 unknown_072;`

### BuyerItemSearchResults_Struct L3262

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3262-L3266)

- `uint32 action;`
- `uint32 result_count;`
- `BuyerItemSearchResultEntry_Struct results[];`
