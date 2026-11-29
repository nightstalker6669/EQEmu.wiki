[Protocol home](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Protocol) · [Opcode index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcode-Index) · [Layout index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layout-Index) · [Serialized formats](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Wire-Formats)

## Shared packet types · MercenaryDataUpdate_Struct to NewSpawn_Struct

Fields are shown in declaration order. Unknown fields retain their source names.

### MercenaryDataUpdate_Struct L6221

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L6221-L6225)

Referenced by: [OP_MercenaryDataUpdate](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Expeditions-Mercenaries#op_mercenarydataupdate)

- `int32 MercStatus;` — Seen 0 with merc and -1 with no merc hired
- `uint32 MercCount;` — Seen 1 with 1 merc hired and 0 with no merc hired
- `MercenaryData_Struct MercData[MAX_MERC];` — Data for individual mercenaries in the Merchant List

### MercenaryDead_Struct L6318

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 4 B ([asserted sizeof](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L6343)) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L6318-L6320)

- `+0` `uint32 RestoreDeadline;` — Native consumer sets lifecycle state0 (Revive).

### MercenaryList_Struct L6132

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L6132-L6150)

- `uint32 MercID;` — ID unique to each type of mercenary (probably a DB id)
- `uint32 MercType;` — From dbstr_us.txt - Apprentice (330000100), Journeyman (330000200), Master (330000300)
- `uint32 MercSubType;` — From dbstr_us.txt - 330020105^23^Race: Guktan&lt;br&gt;Type: Healer&lt;br&gt;Confidence: High&lt;br&gt;Proficiency: Apprentice, Tier V...
- `uint32 PurchaseCost;` — Purchase Cost (in gold)
- `uint32 UpkeepCost;` — Upkeep Cost (in gold)
- `uint32 Status;` — Required Account Status (Free = 0, Silver = 1, Gold = 2) at merchants - Seen 0 (suspended) or 1 (unsuspended) on hired mercs ?
- `uint32 AltCurrencyCost;` — Alternate Currency Purchase Cost? (all seen costs show N/A Bayle Mark) - Seen 0
- `uint32 AltCurrencyUpkeep;` — Alternate Currency Upkeep Cost? (all seen costs show 1 Bayle Mark) - Seen 1
- `uint32 AltCurrencyType;` — Alternate Currency Type? - 19^17^Bayle Mark^0 - Seen 19
- `uint8 MercUnk01;` — Unknown (always see 0)
- `int32 TimeLeft;` — Unknown (always see -1 at merchant) - Seen 900000 (15 minutes in ms for newly hired merc)
- `uint32 MerchantSlot;` — Merchant Slot? Increments, but not always by 1 - May be for Merc Window Options (Seen 5, 36, 1 for active mercs)?
- `uint32 MercUnk02;` — Unknown (normally see 1, but sometimes 2 or 0)
- `uint32 StanceCount;` — Iterations of MercenaryStance_Struct - Normally 2 to 4 seen
- `int32 MercUnk03;` — Unknown (always 0 at merchant) - Seen on active merc: 93 a4 03 77, b8 ed 2f 26, 88 d5 8b c3, and 93 a4 ad 77
- `uint8 MercUnk04;` — Seen 1
- `char MercName[1];` — Null Terminated Mercenary Name (00 at merchants)

### MercenaryListEntry_Struct L6154

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L6154-L6173)

Referenced by: [OP_MercenaryDataResponse](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Expeditions-Mercenaries#op_mercenarydataresponse)

- `uint32 MercID;` — ID unique to each type of mercenary (probably a DB id)
- `uint32 MercType;` — From dbstr_us.txt - Apprentice (330000100), Journeyman (330000200), Master (330000300)
- `uint32 MercSubType;` — From dbstr_us.txt - 330020105^23^Race: Guktan&lt;br&gt;Type: Healer&lt;br&gt;Confidence: High&lt;br&gt;Proficiency: Apprentice, Tier V...
- `uint32 PurchaseCost;` — Purchase Cost (in gold)
- `uint32 UpkeepCost;` — Upkeep Cost (in gold)
- `uint32 Status;` — Required Account Status (Free = 0, Silver = 1, Gold = 2) at merchants - Seen 0 (suspended) or 1 (unsuspended) on hired mercs ?
- `uint32 AltCurrencyCost;` — Alternate Currency Purchase Cost? (all seen costs show N/A Bayle Mark) - Seen 0
- `uint32 AltCurrencyUpkeep;` — Alternate Currency Upkeep Cost? (all seen costs show 1 Bayle Mark) - Seen 1
- `uint32 AltCurrencyType;` — Alternate Currency Type? - 19^17^Bayle Mark^0 - Seen 19
- `uint8 MercUnk01;` — Unknown (always see 0)
- `int32 TimeLeft;` — Unknown (always see -1 at merchant) - Seen 900000 (15 minutes in ms for newly hired merc)
- `uint32 MerchantSlot;` — Merchant Slot? Increments, but not always by 1 - May be for Merc Window Options (Seen 5, 36, 1 for active mercs)?
- `uint32 MercUnk02;` — Unknown (normally see 1, but sometimes 2 or 0)
- `uint32 StanceCount;` — Iterations of MercenaryStance_Struct - Normally 2 to 4 seen
- `int32 MercUnk03;` — Unknown (always 0 at merchant) - Seen on active merc: 93 a4 03 77, b8 ed 2f 26, 88 d5 8b c3, and 93 a4 ad 77
- `uint8 MercUnk04;` — Seen 1
- `char MercName[1];` — Null Terminated Mercenary Name (00 at merchants)
- `MercenaryStance_Struct Stances[MAX_MERC_STANCES];` — Count Varies, but hard set to 5 max for now - From dbstr_us.txt - 1^24^Passive^0, 2^24^Balanced^0, etc (1 to 9 as of April 2012)

### MercenaryMerchantList_Struct L6178

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L6178-L6183)

Referenced by: [OP_MercenaryDataResponse](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Expeditions-Mercenaries#op_mercenarydataresponse)

- `uint32 MercTypeCount;` — Number of Merc Types to follow
- `uint32 MercGrades[MAX_MERC_GRADES];` — Count varies, but hard set to 3 max for now - From dbstr_us.txt - Apprentice (330000100), Journeyman (330000200), Master (330000300)
- `uint32 MercCount;` — Number of MercenaryInfo_Struct to follow
- `MercenaryListEntry_Struct Mercs[MAX_MERC];` — Data for individual mercenaries in the Merchant List

### MercenaryMerchantRequest_Struct L6286

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 16 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L6286-L6292)

- `+0` `uint32 MercID;` — Seen 399 and 400 for merc ID
- `+4` `uint32 MercUnk01;` — RoF2 initial stance index in the advertised list
- `+8` `uint32 MercMerchantID;` — Entity ID for Mercenary Merchant
- `+12` `uint32 MercUnk02;` — Seen 65302016 (00 6e e4 03) - (probably actually individual uint8 fields), but seen as DWORD in Seeds client.

### MercenaryMerchantResponse_Struct L6350

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 4 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L6350-L6353)

- `+0` `uint32 ResponseType;`

### MercenaryMerchantShopRequest_Struct L6188

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 4 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L6188-L6191)

- `+0` `uint32 MercMerchantID;` — Entity ID of the Mercenary Merchant

### MercenaryStance_Struct L6087

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L6087-L6090)

- `+0` `uint32 StanceIndex;` — Index of this stance (sometimes reverse reverse order - 3, 2, 1, 0 for 4 stances etc)
- `+4` `uint32 Stance;` — From dbstr_us.txt - 1^24^Passive^0, 2^24^Balanced^0, etc (1 to 9 as of April 2012)

### MercenaryStatus_Struct L6247

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 20 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L6247-L6254)

- `+0` `uint32 MercEntityID;` — Seen 0 (no merc spawned) or 615843841 and 22779137
- `+4` `uint32 UpdateInterval;` — Seen 900000 - Matches from 0x6537 packet (15 minutes in ms?)
- `+8` `uint32 MercUnk01;` — RoF2 initial stance index in the advertised list80000 - 3 minutes in milleseconds? Maybe next update interval?
- `+12` `uint32 MercState;` — Seen 5 (normal) or 1 (suspended)
- `+16` `uint32 SuspendedTime;` — Seen 0 (not suspended) or c9 c2 64 4f (suspended on Sat Mar 17 11:58:49 2012) - Unix Timestamp

### MercenaryTimerUpdate_Struct L6340

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 4 B ([asserted sizeof](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L6347)) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L6340-L6342)

- `+0` `uint32 RemainingMilliseconds;`

### MercenaryUpkeep_Struct L6325

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 1 B ([asserted sizeof](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L6344)) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L6325-L6327)

- `+0` `uint8 PaidWithAlternateCurrency;` — 0: charged gold; nonzero: charged alternate.

### Merchant_DelItem_Struct L2261

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 16 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2261-L2266)

Referenced by: [OP_ShopDelItem](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce#op_shopdelitem)

- `+0` `uint32 npcid;` — Merchant NPC's entity id
- `+4` `uint32 playerid;` — Player's entity id
- `+8` `uint32 itemslot;`
- `+12` `uint32 unknown012;`

### Merchant_Purchase_Struct L2255

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 16 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2255-L2260)

Referenced by: [OP_ShopPlayerSell](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce#op_shopplayersell)

- `+0` `uint32 npcid;` — Merchant NPC's entity id
- `+4` `uint32 itemslot;` — Player's entity id
- `+8` `uint32 quantity;`
- `+12` `uint32 price;`

### Merchant_Sell_Struct L2247

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 24 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2247-L2254)

Referenced by: [OP_ShopPlayerBuy](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce#op_shopplayerbuy)

- `+0` `uint32 npcid;` — Merchant NPC's entity id
- `+4` `uint32 playerid;` — Player's entity id
- `+8` `uint32 itemslot;`
- `+12` `uint32 unknown12;`
- `+16` `uint32 quantity;`
- `+20` `uint32 price;`

### MerchantActions L2166

Enum · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2166-L2169)

- `Close = 0`
- `Open = 1`

### MerchantClick_Struct L2155

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 24 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2155-L2164)

Referenced by: [OP_ShopRequest](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce#op_shoprequest)

- `+0` `uint32 npc_id;` — Merchant NPC's entity id
- `+4` `uint32 player_id;`
- `+8` `uint32 command;` — 1=open, 0=cancel/close
- `+12` `float rate;` — cost multiplier, dosent work anymore
- `+16` `int32 tab_display;` — bitmask b000 none, b001 Purchase/Sell, b010 Recover, b100 Parcels
- `+20` `int32 unknown020;` — Seen 2592000 from Server or -1 from Client

### MerchantList L4391

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4391-L4408)

- `uint32 id;`
- `uint32 slot;`
- `uint32 item;`
- `int16 faction_required;`
- `int8 level_required;`
- `uint8 min_status;`
- `uint8 max_status;`
- `uint16 alt_currency_cost;`
- `uint32 classes_required;`
- `uint8 probability;`
- `std::string bucket_name;`
- `std::string bucket_value;`
- `uint8 bucket_comparison;`
- `int16 language_required = -1;`
- `uint16 language_skill_required = 0;`

### MerchantWindowTabDisplay L1577

Enum · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L1577-L1586)

- `None = 0x00`
- `SellBuy = 0x01`
- `Recover = 0x02`
- `SellBuyRecover = 0x03`
- `Parcel = 0x04`
- `SellBuyParcel = 0x05`
- `RecoverParcel = 0x06`
- `SellBuyRecoverParcel = 0x07`

### MobEnduranceUpdate_Struct L1509

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 3 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L1509-L1514)

- `+0` `uint16 spawn_id;`
- `+2` `uint8 endurance;` — Endurance Percentage

### MobHealth L1517

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 3 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L1517-L1521)

- `+0` `uint8 hp;` — health percent
- `+1` `uint16 id;` — mobs id

### MobHealth_Struct L5232

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 3 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5232-L5235)

- `+0` `uint16 entity_id;`
- `+2` `uint8 hp;`

### MobManaUpdate_Struct L1502

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 3 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L1502-L1507)

- `+0` `uint16 spawn_id;`
- `+2` `uint8 mana;` — Mana Percentage

### MobRename_Struct L4447

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 200 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4447-L4454)

- `+0` `char old_name[64];`
- `+64` `char old_name_again[64];` — not sure what the difference is
- `+128` `char new_name[64];`
- `+192` `uint32 unknown192;` — set to 0
- `+196` `uint32 unknown196;` — set to 1

### moneyOnCorpseStruct L1847

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 20 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L1847-L1857)

- `+0` `uint8 response;` — 0 = someone else is, 1 = OK, 2 = not at this time
- `+1` `uint8 unknown1;` — = 0x5a
- `+2` `uint8 unknown2;` — = 0x40
- `+3` `uint8 unknown3;`
- `+4` `uint32 platinum;` — Platinum Pieces
- `+8` `uint32 gold;` — Gold Pieces
- `+12` `uint32 silver;` — Silver Pieces
- `+16` `uint32 copper;` — Copper Pieces

### MoneyUpdate_Struct L3823

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 16 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3823-L3828)

- `+0` `int32 platinum;`
- `+4` `int32 gold;`
- `+8` `int32 silver;`
- `+12` `int32 copper;`

### MoveCoin_Struct L1701

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 20 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L1701-L1708)

- `+0` `int32 from_slot;`
- `+4` `int32 to_slot;`
- `+8` `uint32 cointype1;`
- `+12` `uint32 cointype2;`
- `+16` `int32 amount;`

### MoveDoor_Struct L2968

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 2 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2968-L2971)

- `+0` `uint8 doorid;`
- `+1` `uint8 action;`

### MoveItem_Struct L1636

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L1636-L1642)

Referenced by: [OP_MoveItem](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General#op_moveitem)

- `+0` `uint32 from_slot;`
- `+4` `uint32 to_slot;`
- `+8` `uint32 number_in_stack;`

### MovePotionToBelt_Struct L799

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L799-L804)

- `+0` `uint32 Action;`
- `+4` `uint32 SlotNumber;`
- `+8` `uint32 ItemID;`

### MultiMoveItem_Struct L1664

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L1664-L1668)

- `uint32 count;`
- `MultiMoveItemSub_Struct moves[0];`

### MultiMoveItemSub_Struct L1656

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 36 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L1656-L1662)

- `+0` `InventorySlot_Struct from_slot;`
- `+12` `InventorySlot_Struct to_slot;`
- `+24` `uint32 number_in_stack;`
- `+28` `uint8 unknown[8];`

### NameApproval L78

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 76 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L78-L84)

- `+0` `char name[64];`
- `+64` `uint32 race;`
- `+68` `uint32 class_;`
- `+72` `uint32 deity;`

### NameApproval_Struct L659

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 72 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L659-L663)

- `+0` `char name[64];`
- `+64` `uint32 race_id;`
- `+68` `uint32 class_id;`

### NameGeneration_Struct L670

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 72 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L670-L676)

- `+0` `uint32 race;`
- `+4` `uint32 gender;`
- `+8` `char name[64];`

### NewBazaarInspect_Struct L3120

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 88 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3120-L3128)

Referenced by: [OP_BazaarSearch](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce#op_bazaarsearch)

- `+0` `BazaarWindowStart_Struct Beginning;`
- `+4` `char Name[64];`
- `+68` `uint32 Unknown068;`
- `+72` `uint32 Unknown072;`
- `+76` `uint32 Unknown076;`
- `+80` `int32 SerialNumber;`
- `+84` `uint32 Unknown084;`

### NewCombine_Struct L4305

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 4 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4305-L4309)

Referenced by: [OP_TradeSkillCombine](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce#op_tradeskillcombine)

- `+0` `int16 container_slot;`
- `+2` `int16 guildtribute_slot;`

### NewSpawn_Struct L354

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L354-L357)

- `struct Spawn_Struct spawn;` — Spawn Information
