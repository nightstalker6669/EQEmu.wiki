[Protocol home](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Protocol) · [Opcode index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcode-Index) · [Layout index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layout-Index) · [Serialized formats](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Wire-Formats)

## RoF2 patch layouts · MemorizeSpell_Struct to MobHealth_Struct

Fields are shown in declaration order. Unknown fields retain their source names.

### MemorizeSpell_Struct L669

Struct · Source-defined layout · 16 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L669-L674)

- `+0` `uint32 slot;` — Spot in the spell book/memorized slot
- `+4` `int32 spell_id;` — Spell id (200 or c8 is minor healing, etc)
- `+8` `uint32 scribing;` — 1 if memorizing a spell, set to 0 if scribing to book, 2 if un-memming
- `+12` `uint32 reduction;` — lowers reuse

### MercenaryAssign_Struct L5374

Struct · Source-defined layout · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L5374-L5379)

- `+0` `uint32 MercEntityID;` — Timer consumer567ca0 reads ONLY low byte as presence; RoF2 server emits0/1.
- `+4` `uint32 MercUnk01;`
- `+8` `uint32 MercUnk02;`

### MercenaryAssist_Struct L5277

Struct · Source-defined layout · 1 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L5277)

Referenced by: [OP_MercenaryAssist](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Fellowship-Shrouds#op_mercenaryassist)

- `+0` `uint8 Marker;`

### MercenaryAutoAssist_Struct L5276

Struct · Source-defined layout · 1 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L5276)

Referenced by: [OP_MercenaryAutoAssist](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Fellowship-Shrouds#op_mercenaryautoassist)

- `+0` `uint8 Enabled;`

### MercenaryCommand_Struct L5393

Struct · Source-defined layout · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L5393-L5397)

- `+0` `uint32 MercCommand;` — Seen 0 (zone in with no merc or suspended), 1 (dismiss merc), 5 (normal state), 36 (zone in with merc)
- `+4` `int32 Option;` — Seen -1 (zone in with no merc), 0 (setting to passive stance), 1 (normal or setting to balanced stance)

### MercenaryCostUpdate_Struct L5431

Struct · Source-defined layout · 16 B ([asserted sizeof](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L5448)) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L5431-L5436)

- `+0` `uint32 PurchaseGold;`
- `+4` `uint32 PurchaseAlternate;`
- `+8` `uint32 UpkeepGold;`
- `+12` `uint32 UpkeepAlternate;`

### MercenaryCurrencyMessage_Struct L5437

Struct · Source-defined layout · 9 B ([asserted sizeof](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L5449)) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L5437-L5442)

Referenced by: [OP_MercenaryCurrencyMessage](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Fellowship-Shrouds#op_mercenarycurrencymessage)

- `uint8 Plural;`
- `uint8 Unknown001[3];` — Not consumed by the matching handler; emit zero.
- `uint32 CurrencyID;` — 0 falls back to the current mercenary currency ID.
- `char Prefix[1];` — Variable NUL-terminated prefix; client appends currency name.

### MercenaryData_Struct L5331

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L5331-L5352)

- `uint32 MercID;` — ID unique to each type of mercenary (probably a DB id) - (if 1, do not send MercenaryData_Struct - No merc hired)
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
- `uint32 MerchantSlot;` — Native command/state, echoed as MercenaryCommand.MercCommand; NOT a roster slot.
- `uint32 MercUnk02;` — Native selected stance INDEX, echoed as command Option.
- `uint32 StanceCount;` — Iterations of MercenaryStance_Struct - Normally 2 to 4 seen
- `int32 MercUnk03;` — Unknown (always 0 at merchant) - Seen on active merc: 93 a4 03 77, b8 ed 2f 26, 88 d5 8b c3, and 93 a4 ad 77
- `uint8 MercUnk04;` — Seen 1
- `char MercName[1];` — Null Terminated Mercenary Name (00 at merchants)
- `MercenaryStance_Struct Stances[1];` — Count Varies, but hard set to 2 for now - From dbstr_us.txt - 1^24^Passive^0, 2^24^Balanced^0, etc (1 to 9 as of April 2012)
- `uint32 MercUnk05;` — Canonical carrier for total available slots: ONE trailing word after ALL native rows.

### MercenaryDataUpdate_Struct L5357

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L5357-L5361)

- `int32 MercStatus;` — Selected zero-based parsed roster index; -1 means no selected row.
- `uint32 MercCount;` — Seen 1 with 1 merc hired and 0 with no merc hired
- `MercenaryData_Struct MercData[0];` — Data for individual mercenaries in the Merchant List

### MercenaryDead_Struct L5421

Struct · Source-defined layout · 4 B ([asserted sizeof](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L5446)) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L5421-L5423)

- `+0` `uint32 RestoreDeadline;` — Native consumer sets lifecycle state0 (Revive).

### MercenaryListEntry_Struct L5294

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L5294-L5313)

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
- `uint32 MerchantSlot;` — Native command/state, echoed as MercenaryCommand.MercCommand; NOT a roster slot.
- `uint32 MercUnk02;` — Native selected stance INDEX, echoed as command Option.
- `uint32 StanceCount;` — Iterations of MercenaryStance_Struct - Normally 2 to 4 seen
- `int32 MercUnk03;` — Unknown (always 0 at merchant) - Seen on active merc: 93 a4 03 77, b8 ed 2f 26, 88 d5 8b c3, and 93 a4 ad 77
- `uint8 MercUnk04;` — Seen 1
- `char MercName[1];` — Null Terminated Mercenary Name (00 at merchants)
- `MercenaryStance_Struct Stances[1];` — Count Varies - From dbstr_us.txt - 1^24^Passive^0, 2^24^Balanced^0, etc

### MercenaryMerchantList_Struct L5316

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L5316-L5321)

- `uint32 MercTypeCount;` — Number of Merc Types to follow
- `uint32 MercTypes[1];` — Count varies, but hard set to 3 max for now - From dbstr_us.txt - Apprentice (330000100), Journeyman (330000200), Master (330000300)
- `uint32 MercCount;` — Number of MercenaryInfo_Struct to follow
- `MercenaryListEntry_Struct Mercs[0];` — Data for individual mercenaries in the Merchant List

### MercenaryMerchantRequest_Struct L5412

Struct · Source-defined layout · 16 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L5412-L5418)

- `+0` `uint32 MercID;` — Seen 399 and 400 for merc ID
- `+4` `uint32 MercUnk01;` — RoF2 initial stance index in the advertised list
- `+8` `uint32 MercMerchantID;` — Entity ID for Mercenary Merchant
- `+12` `uint32 MercUnk02;` — Seen 65302016 (00 6e e4 03) - (probably actually individual uint8 fields), but seen as DWORD in Seeds client.

### MercenaryMerchantResponse_Struct L5453

Struct · Source-defined layout · 4 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L5453-L5456)

- `+0` `uint32 ResponseType;`

### MercenaryMerchantShopRequest_Struct L5325

Struct · Source-defined layout · 4 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L5325-L5328)

- `+0` `uint32 MercMerchantID;` — Entity ID of the Mercenary Merchant

### MercenaryStance_Struct L5289

Struct · Source-defined layout · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L5289-L5292)

- `+0` `uint32 StanceIndex;` — Index of this stance (sometimes reverse reverse order - 3, 2, 1, 0 for 4 stances etc)
- `+4` `uint32 Stance;` — From dbstr_us.txt - 1^24^Passive^0, 2^24^Balanced^0, etc

### MercenaryStatus_Struct L5383

Struct · Source-defined layout · 20 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L5383-L5390)

- `+0` `uint32 MercEntityID;` — Timer consumer567ca0 reads ONLY low byte as presence; RoF2 server emits0/1.
- `+4` `uint32 UpdateInterval;` — Seen 900000 - Matches from 0x6537 packet (15 minutes in ms?)
- `+8` `uint32 MercUnk01;` — Seen 180000 - 3 minutes in milleseconds? Maybe next update interval?
- `+12` `uint32 MercState;` — Seen 5 (normal) or 1 (suspended)
- `+16` `uint32 SuspendedTime;` — Seen 0 (not suspended) or c9 c2 64 4f (suspended on Sat Mar 17 11:58:49 2012) - Unix Timestamp

### MercenarySwitchRequest_Struct L5278

Struct · Source-defined layout · 4 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L5278)

Referenced by: [OP_MercenarySwitch](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Expeditions-Mercenaries#op_mercenaryswitch)

- `+0` `uint32 RosterIndex;`

### MercenarySwitchResponse_Struct L5279

Struct · Source-defined layout · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L5279)

Referenced by: [OP_MercenarySwitch](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Expeditions-Mercenaries#op_mercenaryswitch)

- `+0` `uint32 Unknown0;`
- `+4` `uint32 Delay;`
- `+8` `uint32 Result;`

### MercenaryTimerUpdate_Struct L5443

Struct · Source-defined layout · 4 B ([asserted sizeof](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L5450)) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L5443-L5445)

- `+0` `uint32 RemainingMilliseconds;`

### MercenaryTransfer_Struct L5280

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L5280-L5282)

- `uint32 SenderEntityID, RecipientEntityID, GoldCost, AlternateCost, AlternateType, AlternateMode, Result;`

### MercenaryUnshroud_Struct L5283

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L5283-L5286)

- `uint32 GoldCost, AlternateCost, PreviousLevel, NewLevel, Choice;`
- `char Message[100];`

### MercenaryUpkeep_Struct L5428

Struct · Source-defined layout · 1 B ([asserted sizeof](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L5447)) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L5428-L5430)

- `+0` `uint8 PaidWithAlternateCurrency;` — 0: charged gold; nonzero: charged alternate.

### Merchant_DelItem_Struct L2304

Struct · Source-defined layout · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2304-L2308)

- `+0` `uint32 npcid;` — Merchant NPC's entity id
- `+4` `uint32 playerid;` — Player's entity id
- `+8` `uint32 itemslot;`

### Merchant_Purchase_Struct L2296

Struct · Source-defined layout · 20 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2296-L2302)

Referenced by: [OP_ShopPlayerSell](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce#op_shopplayersell)

- `+0` `uint32 npcid;` — Merchant NPC's entity id
- `+4` `TypelessInventorySlot_Struct inventory_slot;`
- `+12` `uint32 quantity;`
- `+16` `uint32 price;`

### Merchant_Sell_Struct L2284

Struct · Source-defined layout · 32 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2284-L2294)

Referenced by: [OP_ShopPlayerBuy](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce#op_shopplayerbuy)

- `+0` `uint32 npcid;` — Merchant NPC's entity id
- `+4` `uint32 playerid;` — Player's entity id
- `+8` `uint32 itemslot;` — Merchant Slot / Item Instance ID
- `+12` `uint32 unknown12;`
- `+16` `uint32 quantity;` — Already sold
- `+20` `uint32 unknown20;`
- `+24` `uint32 price;`
- `+28` `uint32 unknown28;` — Normally 0, but seen 84 c5 63 00 as well

### MerchantClick_Struct L2252

Struct · Source-defined layout · 24 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2252-L2261)

- `+0` `uint32 npc_id;` — Merchant NPC's entity id
- `+4` `uint32 player_id;`
- `+8` `uint32 command;` — 1=open, 0=cancel/close
- `+12` `float rate;` — cost multiplier, dosent work anymore
- `+16` `int32 tab_display;` — bitmask b000 none, b001 Purchase/Sell, b010 Recover, b100 Parcels
- `+20` `int32 unknown02;` — Seen 2592000 from Server or -1 from Client

### MerchantList L4026

Struct · Source-defined layout · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4026-L4030)

- `+0` `uint32 id;`
- `+4` `uint32 slot;`
- `+8` `uint32 item;`

### MobHealth L3478

Struct · Source-defined layout · 3 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3478-L3482)

- `+0` `uint8 hp;` — health percent
- `+1` `uint16 id;` — mobs id

### MobHealth_Struct L4685

Struct · Source-defined layout · 3 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4685-L4688)

- `+0` `uint16 entity_id;`
- `+2` `uint8 hp;`
