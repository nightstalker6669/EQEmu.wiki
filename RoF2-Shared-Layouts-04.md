[Protocol home](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Protocol) · [Opcode index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcode-Index) · [Layout index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layout-Index) · [Serialized formats](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Wire-Formats)

## Shared packet types · BuyerItemSearchResults_Struct to ClientZoneEntry_Struct

Fields are shown in declaration order. Unknown fields retain their source names.

### BuyerItemSearchResults_Struct L3511

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3511-L3525)

Referenced by: [OP_Barter](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce#op_barter)

- `uint32 action;`
- `uint32 result_count;`
- `std::vector<BuyerItemSearchResultEntry_Struct> results;`

### BuyerLineItems_Struct L3299

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3299-L3325)

Referenced by: [OP_BuyerItems](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce#op_buyeritems)

- `uint32 slot;`
- `uint8 enabled;`
- `uint32 item_id;`
- `std::string item_name;`
- `uint32 item_icon;`
- `uint32 item_quantity;`
- `uint8 item_toggle;`
- `uint32 item_cost;`
- `std::vector<BuyerLineTradeItems_Struct> trade_items;`

### BuyerLineItemsSearch_Struct L3398

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3398-L3434)

- `uint32 slot;`
- `uint8 enabled;`
- `uint32 item_id;`
- `char item_name[64];`
- `uint32 item_icon;`
- `uint32 item_quantity;`
- `uint8 item_toggle;`
- `uint32 item_cost;`
- `uint32 buyer_id;`
- `uint32 buyer_entity_id;`
- `uint32 buyer_zone_id;`
- `uint32 buyer_zone_instance_id;`
- `std::string buyer_name;`
- `std::vector<BuyerLineTradeItems_Struct> trade_items;`

### BuyerLineSearch_Struct L3436

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3436-L3454)

Referenced by: [OP_BuyerItems](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce#op_buyeritems)

- `uint32 action;`
- `uint32 no_items;`
- `std::string search_string;`
- `uint32 transaction_id;`
- `std::vector<BuyerLineItemsSearch_Struct> buy_line;`

### BuyerLineSellItem_Struct L3346

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3346-L3396)

Referenced by: [OP_BuyerItems](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce#op_buyeritems)

- `uint32 action;`
- `uint32 sub_action;`
- `uint32 error_code;`
- `uint32 purchase_method;` — 0 direct merchant, 1 via /barter window
- `uint32 buyer_entity_id;`
- `uint32 buyer_id;`
- `std::string buyer_name;`
- `uint32 seller_entity_id;`
- `std::string seller_name;`
- `uint32 slot;`
- `uint8 enabled;`
- `uint32 item_id;`
- `char item_name[64];`
- `uint32 item_icon;`
- `uint32 item_quantity;`
- `uint8 item_toggle;`
- `uint32 item_cost;`
- `uint32 no_trade_items;`
- `std::vector<BuyerLineTradeItems_Struct> trade_items;`
- `uint32 seller_quantity;`
- `uint32 zone_id;`

### BuyerLineTradeItems_Struct L3276

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3276-L3297)

Referenced by: [OP_BuyerItems](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce#op_buyeritems)

- `uint32 item_id;`
- `uint32 item_quantity;`
- `uint32 item_icon;`
- `std::string item_name;`

### BuyerMessaging_Struct L3229

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 248 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3229-L3246)

- `+0` `uint32 action;`
- `+4` `uint32 sub_action;`
- `+8` `uint32 zone_id;`
- `+12` `uint32 buyer_id;`
- `+16` `uint32 buyer_entity_id;`
- `+20` `char buyer_name[64];`
- `+84` `uint32 buy_item_id;`
- `+88` `uint32 buy_item_qty;`
- `+92` `uint64 buy_item_cost;`
- `+100` `uint32 buy_item_icon;`
- `+104` `uint32 seller_entity_id;`
- `+108` `char seller_name[64];`
- `+172` `char item_name[64];`
- `+236` `uint32 slot;`
- `+240` `uint32 seller_quantity;`
- `+244` `uint32 purchase_method;` — 0 direct merchant, 1 via /barter window

### BuyerRemoveBuyerFromBarterWindow_Struct L3256

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3256-L3259)

- `+0` `uint32 action;`
- `+4` `uint32 buyer_id;`

### BuyerRemoveItem_Struct L3212

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3212-L3215)

Referenced by: [OP_Barter](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce#op_barter)

- `+0` `uint32 action;`
- `+4` `uint32 buy_slot_id;`

### BuyerRemoveItemFromMerchantWindow_Struct L3217

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 16 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3217-L3222)

Referenced by: [OP_BuyerItems](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce#op_buyeritems)

- `+0` `uint32 action;`
- `+4` `uint32 unknown_004;`
- `+8` `uint32 buy_slot_id;`
- `+12` `uint32 unknown_012;`

### BuyerSetAppearance_Struct L3456

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 76 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3456-L3461)

- `+0` `uint32 action;`
- `+4` `uint32 entity_id;`
- `+8` `uint32 status;` — 0 off 1 on
- `+12` `char buyer_name[64];`

### BuyerWelcomeMessageUpdate_Struct L3271

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 260 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3271-L3274)

Referenced by: [OP_Barter](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce#op_barter)

- `+0` `uint32 action;`
- `+4` `char welcome_message[256];`

### BuylineItemDetails_Struct L6548

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L6548-L6551)

- `+0` `uint64 item_cost;`
- `+8` `uint32 item_quantity;`

### Camera_Struct L2461

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2461-L2465)

- `+0` `uint32 duration;` — Duration in ms
- `+4` `float intensity;`

### CancelTask_Struct L4654

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4654-L4657)

- `+0` `uint32 SequenceNumber;`
- `+4` `uint32 type;` — Only seen 0x00000002

### CancelTrade_Struct L2620

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2620-L2624)

Referenced by: [OP_CancelTrade](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce#op_canceltrade)

- `+0` `uint32 fromid;`
- `+4` `uint32 action;`

### CashReward_Struct L2452

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 16 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2452-L2458)

- `+0` `uint32 copper;`
- `+4` `uint32 silver;`
- `+8` `uint32 gold;`
- `+12` `uint32 platinum;`

### CastSpell_Struct L501

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 36 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L501-L512)

Referenced by: [OP_CastSpell](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General#op_castspell)

- `+0` `uint32 slot;`
- `+4` `int32 spell_id;`
- `+8` `uint32 inventoryslot;` — slot for clicky item, 0xFFFF = normal cast
- `+12` `uint32 target_id;`
- `+16` `uint32 cs_unknown1;`
- `+20` `uint32 cs_unknown2;`
- `+24` `float y_pos;`
- `+28` `float x_pos;`
- `+32` `float z_pos;`

### ChangeNameResponse L5869

Enum · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5869-L5877)

- `Denied = 0`
- `Accepted = 1`
- `Timeout = -1`
- `ServerError = -2`
- `RateLimited = -3`
- `Ineligible = -4`
- `Pending = -5` — 5193: "You already have a name change pending. Please wait until it is fully processed before attempting another name change."

### ChangePetName_Struct L5885

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5885-L5889)

- `char new_pet_name[64];`
- `char pet_owner_name[64];`
- `int response_code;`

### ChangeSize_Struct L5860

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 16 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5860-L5867)

Referenced by: [OP_SpawnAppearance](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Zone-Entry#op_spawnappearance)

- `+0` `uint32 EntityID;`
- `+4` `float Size;`
- `+8` `uint32 Unknown08;` — Observed 0
- `+12` `float Unknown12;` — Observed 1.0f

### ChannelMessage_Struct L1206

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L1206-L1215)

Referenced by: [OP_ChannelMessage](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General#op_channelmessage)

- `char targetname[64];` — Tell recipient
- `char sender[64];` — The senders name (len might be wrong)
- `uint32 language;` — Language
- `uint32 chan_num;` — Channel
- `uint32 cm_unknown4[2];` — ***Placeholder
- `uint32 skill_in_language;` — The players skill in this language? might be wrong
- `char message[0];` — Variable length message

### CharacterSelect_Struct L190

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L190-L195)

Referenced by: [OP_SendCharInfo](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-World#op_sendcharinfo)

- `uint32 CharCount;` — number of chars in this packet
- `uint32 TotalChars;` — total number of chars allowed?
- `CharacterSelectEntry_Struct Entries[0];`

### CharacterSelectEntry_Struct L155

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L155-L188)

Referenced by: [OP_SendCharInfo](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-World#op_sendcharinfo)

- `char Name[64];`
- `uint8 Class;`
- `uint32 Race;`
- `uint8 Level;`
- `uint8 ShroudClass;`
- `uint32 ShroudRace;`
- `uint16 Zone;`
- `uint16 Instance;`
- `uint8 Gender;`
- `uint8 Face;`
- `CharSelectEquip Equip[EQ::textures::materialCount];`
- `uint8 Unknown15;` — Seen FF
- `uint8 Unknown19;` — Seen FF
- `uint32 DrakkinTattoo;`
- `uint32 DrakkinDetails;`
- `uint32 Deity;`
- `uint32 PrimaryIDFile;`
- `uint32 SecondaryIDFile;`
- `uint8 HairColor;`
- `uint8 BeardColor;`
- `uint8 EyeColor1;`
- `uint8 EyeColor2;`
- `uint8 HairStyle;`
- `uint8 Beard;`
- `uint8 GoHome;` — Seen 0 for new char and 1 for existing
- `uint8 Tutorial;` — Seen 1 for new char or 0 for existing
- `uint32 DrakkinHeritage;`
- `uint8 Unknown1;` — Seen 0
- `uint8 Enabled;` — Originally labeled as 'CharEnabled' - unknown purpose and setting
- `uint32 LastLogin;`
- `uint8 Unknown2;` — Seen 0

### CharCreate_Struct L683

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 92 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L683-L722)

Referenced by: [OP_CharacterCreate](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-World#op_charactercreate)

- `+0` `uint32 class_;`
- `+4` `uint32 haircolor;` — Might be hairstyle
- `+8` `uint32 beardcolor;` — Might be beard
- `+12` `uint32 beard;` — Might be beardcolor
- `+16` `uint32 gender;`
- `+20` `uint32 race;`
- `+24` `uint32 start_zone;`
- `+28` `uint32 hairstyle;` — Might be haircolor
- `+32` `uint32 deity;`
- `+36` `uint32 STR;`
- `+40` `uint32 STA;`
- `+44` `uint32 AGI;`
- `+48` `uint32 DEX;`
- `+52` `uint32 WIS;`
- `+56` `uint32 INT;`
- `+60` `uint32 CHA;`
- `+64` `uint32 face;` — Could be unknown0076
- `+68` `uint32 eyecolor1;` — its possiable we could have these switched
- `+72` `uint32 eyecolor2;` — since setting one sets the other we really can't check
- `+76` `uint32 drakkin_heritage;` — added for SoF
- `+80` `uint32 drakkin_tattoo;` — added for SoF
- `+84` `uint32 drakkin_details;` — added for SoF
- `+88` `uint32 tutorial;`

### Charm_Struct L452

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L452-L457)

- `+0` `uint32 owner_id;`
- `+4` `uint32 pet_id;`
- `+8` `uint32 command;` — 1: make pet, 0: release pet

### CharSelectEquip L152

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L152)

No field declarations recorded here. See source for methods or an empty declaration.

### Checksum_Struct L6421

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 2056 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L6421-L6424)

- `+0` `uint64 checksum;`
- `+8` `uint8 data[2048];`

### ClearObject_Struct L5372

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5372-L5376)

- `+0` `uint8 Clear;` — If this is not set to non-zero there is a random chance of a client crash.
- `+1` `uint8 Unknown001[7];`

### ClickDoor_Struct L2955

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 16 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2955-L2966)

- `+0` `uint8 doorid;`
- `+1` `uint8 unknown001;` — This may be some type of action setting
- `+2` `uint8 unknown002;` — This is sometimes set after a lever is closed
- `+3` `uint8 unknown003;` — Seen 0
- `+4` `uint8 picklockskill;`
- `+5` `uint8 unknown005[3];`
- `+8` `uint32 item_id;`
- `+12` `uint16 player_id;`
- `+14` `uint8 unknown014[2];`

### ClickObject_Struct L2872

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2872-L2876)

- `+0` `uint32 drop_id;`
- `+4` `uint32 player_id;`

### ClickObjectAction_Struct L2888

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 92 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2888-L2898)

Referenced by: [OP_ClickObjectAction](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce#op_clickobjectaction)

- `+0` `uint32 player_id;` — Entity Id of player who clicked object
- `+4` `uint32 drop_id;` — Zone-specified unique object identifier
- `+8` `uint32 open;` — 1=opening, 0=closing
- `+12` `uint32 type;` — See object.h, "Object Types"
- `+16` `uint32 unknown16;` — set to 0xA
- `+20` `uint32 icon;` — Icon to display for tradeskill containers
- `+24` `uint32 unknown24;`
- `+28` `char object_name[64];` — Object name to display

### ClickTrader_Struct L3751

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3751-L3756)

Referenced by: [OP_Trader](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce#op_trader)

- `uint32 action;`
- `uint32 unknown_004;`
- `int64 serial_number[EQ::invtype::BAZAAR_SIZE] {};`
- `uint32 item_cost[EQ::invtype::BAZAAR_SIZE] {};`

### ClientError_Struct L3642

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 32320 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3642-L3650)

- `+0` `char type;`
- `+1` `char unknown0001[69];`
- `+70` `char character_name[64];`
- `+134` `char unknown134[192];`
- `+326` `char message[31994];`

### ClientMarqueeMessage_Struct L6357

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L6357-L6371)

- `uint32 type;`
- `uint32 unk04;` — no idea, didn't notice a change when altering it.
- `uint32 priority;` — needs a better name but it does:
- `uint32 fade_in_time;` — The fade in time, in ms
- `uint32 fade_out_time;` — The fade out time, in ms
- `uint32 duration;` — in ms
- `char msg[1];` — message plus null terminator

### ClientTarget_Struct L1166

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 4 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L1166-L1168)

- `+0` `uint32 new_target;` — Target ID

### ClientTimeStamp_Struct L1673

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L1673-L1679)

- `+0` `uint32 from_slot;`
- `+4` `uint32 to_slot;`
- `+8` `uint32 number_in_stack;`

### ClientZoneEntry_Struct L359

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 68 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L359-L362)

Referenced by: [OP_ZoneEntry](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Zone-Entry#op_zoneentry)

- `+0` `uint32 unknown00;`
- `+4` `char char_name[64];` — Character Name
