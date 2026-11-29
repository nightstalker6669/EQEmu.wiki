[Protocol home](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Protocol) · [Opcode index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcode-Index) · [Layout index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layout-Index) · [Serialized formats](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Wire-Formats)

## Shared packet types · BazaarPurchaseActions to BuyerItemSearchResultEntry_Struct

Fields are shown in declaration order. Unknown fields retain their source names.

### BazaarPurchaseActions L6463

Enum · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L6463-L6470)

- `BazaarByVendor = 0`
- `BazaarByParcel = 1`
- `BazaarByDirectToInventory = 2`
- `BarterByVendor = 0`
- `BarterInBazaar = 1`
- `BarterOutsideBazaar = 2`

### BazaarPurchaseSubActions L6472

Enum · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L6472-L6479)

- `Success = 0`
- `Failed = 1`
- `DataOutDated = 3`
- `TooManyParcels = 5`
- `TransactionInProgress = 6`
- `InsufficientFunds = 7`

### BazaarReturnDone_Struct L3130

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 20 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3130-L3136)

- `+0` `uint32 Type;`
- `+4` `uint32 TraderID;`
- `+8` `uint32 Unknown008;`
- `+12` `uint32 Unknown012;`
- `+16` `uint32 Unknown016;`

### BazaarSearchCriteria_Struct L3090

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3090-L3110)

Referenced by: [OP_TraderShop](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce#op_tradershop)

- `uint32 action{0};`
- `uint32 search_scope{0};` — 1 all traders 0 local traders
- `uint32 unknown_008{0};`
- `uint32 unknown_012{0};`
- `uint32 trader_id{0};`
- `uint32 _class{0};`
- `uint32 race{0};`
- `uint32 item_stat{0};`
- `uint32 slot{0};`
- `uint32 type{0};`
- `char item_name[64]{""};`
- `uint32 min_cost{0};`
- `uint32 max_cost{0};`
- `uint32 min_level{1};`
- `uint32 max_level{0};`
- `uint32 max_results{0};`
- `uint32 prestige{0};`
- `uint32 augment{0};`
- `uint32 trader_entity_id{0};`

### BazaarSearchMessaging_Struct L6534

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L6534-L6546)

Referenced by: [OP_BazaarSearch](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce#op_bazaarsearch)

- `uint32 action;`
- `char payload[];`

### BazaarSearchResults_Struct L3145

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 160 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3145-L3158)

- `+0` `BazaarWindowStart_Struct Beginning;`
- `+4` `uint32 NumItems;`
- `+8` `uint32 SerialNumber;`
- `+12` `uint32 SellerID;`
- `+16` `uint32 Cost;`
- `+20` `uint32 ItemStat;`
- `+24` `char ItemName[64];`
- `+88` `char SellerName[64];`
- `+152` `uint32 ItemID;`
- `+156` `uint32 ItemID2;`

### BazaarSearchResultsFromDB_Struct L6487

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L6487-L6532)

Referenced by: [OP_BazaarSearch](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce#op_bazaarsearch)

- `uint32 count;`
- `uint32 trader_id;`
- `uint32 item_id;`
- `uint32 serial_number;`
- `uint32 charges;`
- `uint32 cost;`
- `uint32 slot_id;`
- `uint32 icon_id;`
- `uint32 sum_charges;`
- `uint32 trader_zone_id;`
- `int32 trader_zone_instance_id;`
- `uint32 trader_entity_id;`
- `uint32 item_stat;`
- `bool stackable;`
- `std::string item_name;`
- `std::string serial_number_RoF;`
- `std::string trader_name;`
- `uint64 offline_parcel_listing_id = 0;`

### BazaarSearchScopes L6481

Enum · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L6481-L6485)

- `Local_Scope = 0`
- `AllTraders_Scope = 1`
- `NonRoFBazaarSearchScope = 99`

### BazaarTraderBarterActions L6443

Enum · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L6443-L6461)

- `TraderOff = 0`
- `TraderOn = 1`
- `PriceUpdate = 3`
- `EndTransaction = 4`
- `BazaarSearch = 7`
- `WelcomeMessage = 9`
- `BuyTraderItem = 10`
- `ListTraderItems = 11`
- `CustomerBrowsing = 13`
- `BazaarInspect = 18`
- `ItemMove = 19`
- `TraderAck2 = 22`
- `AddTraderToBazaarWindow = 24`
- `RemoveTraderFromBazaarWindow = 25`
- `FirstOpenSearch = 26`
- `ClickTrader = 28`
- `DeliveryCostUpdate = 29`

### BazaarWelcome_Struct L3082

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 20 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3082-L3088)

Referenced by: [OP_BazaarSearch](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce#op_bazaarsearch)

- `+0` `uint32 action;`
- `+4` `uint32 traders;`
- `+8` `uint32 items;`
- `+12` `uint32 unknown_012;`
- `+16` `uint32 unknown_016;`

### BazaarWindowStart_Struct L3075

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 4 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3075-L3079)

- `+0` `uint8 Action;`
- `+1` `uint8 Unknown001;`
- `+2` `uint16 Unknown002;`

### BecomeCorpse_Struct L1396

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 16 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L1396-L1401)

- `+0` `uint32 spawn_id;`
- `+4` `float y;`
- `+8` `float x;`
- `+12` `float z;`

### BecomeNPC_Struct L2974

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2974-L2977)

- `+0` `uint32 id;`
- `+4` `int32 maxlevel;`

### BecomeTrader_Struct L3764

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 80 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3764-L3771)

Referenced by: [OP_BecomeTrader](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce#op_becometrader)

- `+0` `uint32 action;`
- `+4` `uint16 zone_id;`
- `+6` `uint16 zone_instance_id;`
- `+8` `uint32 trader_id;`
- `+12` `uint32 entity_id;`
- `+16` `char trader_name[64];`

### BeggingResponse_Struct L5494

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 20 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5494-L5501)

Referenced by: [OP_Begging](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General#op_begging)

- `+0` `uint32 Unknown00;`
- `+4` `uint32 Unknown04;`
- `+8` `uint32 Unknown08;`
- `+12` `uint32 Result;` — 0 = Fail, 1 = Plat, 2 = Gold, 3 = Silver, 4 = Copper
- `+16` `uint32 Amount;`

### BeginCast_Struct L493

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L493-L499)

Referenced by: [OP_BeginCast](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General#op_begincast)

- `+0` `uint16 caster_id;`
- `+2` `int16 spell_id;`
- `+4` `uint32 cast_time;` — in miliseconds

### BindStruct L871

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 24 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L871-L879)

- `+0` `uint32 zone_id;`
- `+4` `float x;`
- `+8` `float y;`
- `+12` `float z;`
- `+16` `float heading;`
- `+20` `uint32 instance_id;`

### BindWound_Struct L1276

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L1276-L1282)

- `+0` `uint16 to;` — TargetID
- `+2` `uint16 unknown2;` — ***Placeholder
- `+4` `uint16 type;`
- `+6` `uint16 unknown6;`

### BlockedBuffs_Struct L587

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L587-L594)

Referenced by: [OP_BlockedBuffs](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Zone-Entry#op_blockedbuffs), [OP_RemoveBlockedBuffs](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Zone-Entry#op_removeblockedbuffs)

- `int32 SpellID[BLOCKED_BUFF_COUNT];`
- `uint32 Count;`
- `uint8 Pet;`
- `uint8 Initialise;`
- `uint16 Flags;`

### BookButton_Struct L2826

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 6 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2826-L2830)

Referenced by: [OP_BookButton](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General-Later#op_bookbutton)

- `+0` `int16 invslot;` — server slot
- `+2` `int32 target_id;`

### BookRequest_Struct L2817

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 28 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2817-L2823)

Referenced by: [OP_ReadBook](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General-Later#op_readbook)

- `+0` `uint8 window;` — where to display the text (0xFF means new window)
- `+1` `uint8 type;` — type: 0=scroll, 1=book, 2=item info.. prolly others.
- `+2` `int16 invslot;` — Only used in Sof and later clients;
- `+4` `int32 target_id;`
- `+8` `char txtfile[20];`

### BookText_Struct L2805

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2805-L2813)

Referenced by: [OP_ReadBook](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General-Later#op_readbook)

- `uint8 window;` — where to display the text (0xFF means new window)
- `uint8 type;` — type: 0=scroll, 1=book, 2=item info.. prolly others.
- `int16 invslot;` — Only used in SoF and later clients.
- `int32 target_id;`
- `int8 can_cast;`
- `int8 can_scribe;`
- `char booktext[1];` — Variable Length

### BuffIcon_Struct L5678

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5678-L5687)

- `uint32 entity_id;`
- `uint8 all_buffs;`
- `uint16 count;`
- `uint8 type;` — 0 = self buff window, 1 = self target window, 2 = pet buff or target window, 4 = group, 5 = PC, 7 = NPC
- `int32 tic_timer;`
- `int32 name_lengths;`
- `BuffIconEntry_Struct entries[0];`

### BuffIconEntry_Struct L5669

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 80 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5669-L5676)

- `+0` `uint32 buff_slot;`
- `+4` `int32 spell_id;`
- `+8` `int32 tics_remaining;`
- `+12` `uint32 num_hits;`
- `+16` `char caster[64];`

### BuffRemoveRequest_Struct L573

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L573-L578)

Referenced by: [OP_BuffRemoveRequest](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General#op_buffremoverequest)

- `+0` `uint32 SlotID;`
- `+4` `uint32 EntityID;`

### BugReport_Struct L4005

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 8740 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4005-L4029)

- `+0` `uint32 category_id;`
- `+4` `char category_name[64];`
- `+68` `char reporter_name[64];`
- `+132` `char unused_0132[32];`
- `+164` `char ui_path[128];`
- `+292` `float pos_x;`
- `+296` `float pos_y;`
- `+300` `float pos_z;`
- `+304` `uint32 heading;`
- `+308` `uint32 unused_0308;`
- `+312` `uint32 time_played;`
- `+316` `char padding_0316[8];`
- `+324` `uint32 target_id;`
- `+328` `char padding_0328[140];`
- `+468` `uint32 unknown_0468;` — seems to always be '0'
- `+472` `char target_name[64];`
- `+536` `uint32 optional_info_mask;`
- `+540` `char unused_0540[2052];`
- `+2592` `char bug_report[2050];`
- `+4642` `char system_info[4098];`

### BulkItemPacket_Struct L1614

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L1614-L1618)

- `char SerializedItem[0];`

### BuyerAddBuyertoBarterWindow_Struct L3248

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 80 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3248-L3254)

- `+0` `uint32 action;`
- `+4` `uint32 zone_id;`
- `+8` `uint32 buyer_id;`
- `+12` `uint32 buyer_entity_id;`
- `+16` `char buyer_name[64];`

### BuyerBarter L3207

Enum · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3207-L3210)

- `Off = 0`
- `On = 1`

### BuyerBrowsing_Struct L3261

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 68 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3261-L3264)

- `+0` `uint32 action;`
- `+4` `char char_name[64];`

### BuyerBuyLines_Struct L3327

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3327-L3344)

Referenced by: [OP_BuyerItems](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce#op_buyeritems)

- `uint32 action;`
- [BuyerBuyLines_Struct anonymous union at L3329](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-03#buyerbuylines_struct-anonymous-union-at-l3329-l3329)
- `std::vector<BuyerLineItems_Struct> buy_lines;`

### BuyerBuyLines_Struct anonymous union at L3329 L3329

Union · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 4 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3329-L3332)

- `uint32 no_items;`
- `uint32 string_length;`

### BuyerGeneric_Struct L3224

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3224-L3227)

Referenced by: [OP_Barter](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce#op_barter), [OP_BuyerItems](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce#op_buyeritems)

- `uint32 action;`
- `char payload[];`

### BuyerGreeting_Struct L3266

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3266-L3269)

- `+0` `uint32 action;`
- `+4` `uint32 buyer_id;`

### BuyerInspectRequest_Struct L3472

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3472-L3476)

Referenced by: [OP_Barter](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce#op_barter)

- `+0` `uint32 action;`
- `+4` `uint32 buyer_id;`
- `+8` `uint32 approval;`

### BuyerItemSearch_Struct L3488

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 68 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3488-L3491)

- `+0` `uint32 action;`
- `+4` `char search_string[64];`

### BuyerItemSearchLinkRequest_Struct L3528

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 16 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3528-L3533)

- `+0` `uint32 Action;` — 0x00000015
- `+4` `uint32 ItemID;`
- `+8` `uint32 Unknown008;`
- `+12` `uint32 Unknown012;`

### BuyerItemSearchResultEntry_Struct L3493

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3493-L3509)

- `char item_name[64];`
- `uint32 item_id;`
- `uint32 item_icon;`
- `uint32 unknown_072;`
