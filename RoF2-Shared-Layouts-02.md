[Protocol home](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Protocol) · [Opcode index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcode-Index) · [Layout index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layout-Index) · [Serialized formats](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Wire-Formats)

## Shared packet types · Anonymous enum at L2494 to BazaarInspect_Struct

Fields are shown in declaration order. Unknown fields retain their source names.

### Anonymous enum at L2494 L2494

Enum · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2494-L2502)

- `groupActJoin = 0`
- `groupActLeave = 1`
- `groupActDisband = 6`
- `groupActUpdate = 7`
- `groupActMakeLeader = 8`
- `groupActInviteInitial = 9`
- `groupActAAUpdate = 10`

### Anonymous enum at L3052 L3052

Enum · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3052-L3066)

- `BazaarTrader_StartTraderMode = 1`
- `BazaarTrader_EndTraderMode = 2`
- `BazaarTrader_UpdatePrice = 3`
- `BazaarTrader_EndTransaction = 4`
- `BazaarSearchResults = 7`
- `BazaarWelcome = 9`
- `BazaarBuyItem = 10`
- `BazaarTrader_ShowItems = 11`
- `BazaarSearchDone = 12`
- `BazaarTrader_CustomerBrowsing = 13`
- `BazaarInspectItem = 18`
- `BazaarSearchDone2 = 19`
- `BazaarTrader_StartTraderMode2 = 22`

### Anonymous enum at L3068 L3068

Enum · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3068-L3073)

- `BazaarPriceChange_Fail = 0`
- `BazaarPriceChange_UpdatePrice = 1`
- `BazaarPriceChange_RemoveItem = 2`
- `BazaarPriceChange_AddItem = 3`

### Anonymous enum at L3588 L3588

Enum · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3588-L3595)

- `PickPocketFailed = 0`
- `PickPocketPlatinum = 1`
- `PickPocketGold = 2`
- `PickPocketSilver = 3`
- `PickPocketCopper = 4`
- `PickPocketItem = 5`

### Anonymous enum at L4807 L4807

Enum · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4807)

- `VoiceMacroTell = 1`
- `VoiceMacroGroup = 2`
- `VoiceMacroRaid = 3`

### Anonymous enum at L4855 L4855

Enum · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4855-L4860)

- `GroupLeadershipAbility_MarkNPC = 0`
- `RaidLeadershipAbility_MarkNPC = 16`
- `RaidLeadershipAbility_MainAssist = 19`

### Anonymous enum at L4997 L4997

Enum · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4997-L5002)

- `bandolierCreate = 0`
- `bandolierRemove`
- `bandolierSet`

### Anonymous enum at L5058 L5058

Enum · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5058)

- `LDoNMerchant = 1`
- `DiscordMerchant = 2`
- `NorrathsKeepersMerchant = 4`
- `DarkReignMerchant = 5`

### Anonymous enum at L5405 L5405

Enum · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5405)

- `PVPSortByKills = 0`
- `PVPSortByPoints`
- `PVPSortByInfamy`

### Anonymous enum at L762 L762

Enum · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L762-L768)

- `bandolierPrimary = 0`
- `bandolierSecondary`
- `bandolierRange`
- `bandolierAmmo`

### Anonymous struct at L811 L811

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 64 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L811-L828)

- `+0` `uint32 groupAAMarkNPC;`
- `+4` `uint32 groupAANPCHealth;`
- `+8` `uint32 groupAADelegateMainAssist;`
- `+12` `uint32 groupAADelegateMarkNPC;`
- `+16` `uint32 groupAA4;`
- `+20` `uint32 groupAA5;`
- `+24` `uint32 groupAAInspectBuffs;`
- `+28` `uint32 groupAA7;`
- `+32` `uint32 groupAASpellAwareness;`
- `+36` `uint32 groupAAOffenseEnhancement;`
- `+40` `uint32 groupAAManaEnhancement;`
- `+44` `uint32 groupAAHealthEnhancement;`
- `+48` `uint32 groupAAHealthRegeneration;`
- `+52` `uint32 groupAAFindPathToPC;`
- `+56` `uint32 groupAAHealthOfTargetsTarget;`
- `+60` `uint32 groupAA15;`

### Anonymous struct at L835 L835

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 64 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L835-L852)

- `+0` `uint32 raidAAMarkNPC;`
- `+4` `uint32 raidAANPCHealth;`
- `+8` `uint32 raidAADelegateMainAssist;`
- `+12` `uint32 raidAADelegateMarkNPC;`
- `+16` `uint32 raidAA4;`
- `+20` `uint32 raidAA5;`
- `+24` `uint32 raidAA6;`
- `+28` `uint32 raidAASpellAwareness;`
- `+32` `uint32 raidAAOffenseEnhancement;`
- `+36` `uint32 raidAAManaEnhancement;`
- `+40` `uint32 raidAAHealthEnhancement;`
- `+44` `uint32 raidAAHealthRegeneration;`
- `+48` `uint32 raidAAFindPathToPC;`
- `+52` `uint32 raidAAHealthOfTargetsTarget;`
- `+56` `uint32 raidAA14;`
- `+60` `uint32 raidAA15;`

### Anonymous struct at L859 L859

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L859-L862)

- `GroupLeadershipAA_Struct group;`
- `RaidLeadershipAA_Struct raid;`

### ApplyPoison_Struct L5297

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5297-L5300)

Referenced by: [OP_ApplyPoison](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General-Later#op_applypoison)

- `+0` `uint32 inventorySlot;`
- `+4` `uint32 success;`

### ApproveWorld_Struct L3636

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 544 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3636-L3640)

Referenced by: [OP_ApproveWorld](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-World#op_approveworld)

- `+0` `uint8 unknown544[544];`

### ApproveZone_Struct L4078

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 72 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4078-L4082)

- `+0` `char name[64];`
- `+64` `uint32 zoneid;`
- `+68` `uint32 approve;`

### Arrow_Struct L5027

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 136 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5027-L5051)

Referenced by: [OP_SomeItemPacketMaybe](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General-Later#op_someitempacketmaybe)

- `+0` `uint32 type;` — unsure on name, seems to be 0x1, dosent matter
- `+4` `uint8 unknown004[12];`
- `+16` `float src_y;`
- `+20` `float src_x;`
- `+24` `float src_z;`
- `+28` `uint8 unknown028[12];`
- `+40` `float velocity;` — 4 is normal, 20 is quite fast
- `+44` `float launch_angle;` — 0-450ish, not sure the units, 140ish is straight
- `+48` `float tilt;` — on the order of 125
- `+52` `uint8 unknown052[8];`
- `+60` `float arc;`
- `+64` `uint8 unknown064[12];`
- `+76` `uint32 source_id;`
- `+80` `uint32 target_id;` — entity ID
- `+84` `uint32 item_id;` — 1 to about 150ish
- `+88` `uint32 unknown088;` — seen 125, dosent seem to change anything..
- `+92` `uint32 unknown092;` — seen 16, dosent seem to change anything
- `+96` `uint8 unknown096[2];`
- `+98` `uint8 skill;`
- `+99` `uint8 item_type;`
- `+100` `uint8 unknown100;`
- `+101` `char model_name[16];`
- `+117` `uint8 unknown117[19];`

### AugmentInfo_Struct L5364

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 72 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5364-L5370)

Referenced by: [OP_AugmentInfo](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General-Later#op_augmentinfo)

- `+0` `uint32 itemid;` — id of the solvent needed
- `+4` `uint32 window;` — window to display the information in
- `+8` `char augment_info[64];` — the reply has the text here

### AugmentItem_Struct L2688

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 24 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2688-L2696)

Referenced by: [OP_AugmentItem](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General-Later#op_augmentitem)

- `+0` `uint32 container_index;`
- `+4` `int32 container_slot;`
- `+8` `uint32 augment_index;`
- `+12` `int32 augment_slot;`
- `+16` `uint32 dest_inst_id;` — The unique serial number for the item instance that is being augmented
- `+20` `int32 augment_action;` — Guessed - 0 = augment, 1 = remove with distiller, 3 = delete aug

### AuraCreate_Struct L6387

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 80 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L6387-L6394)

- `+0` `uint32 action;` — 0 = add, 1 = delete, 2 = reset
- `+4` `uint32 type;` — unsure -- normal auras show 1 clicky (ex. Circle of Power) show 0
- `+8` `char aura_name[64];`
- `+72` `uint32 entity_id;`
- `+76` `uint32 icon;`

### AuraDestory_Struct L6397

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L6397-L6401)

- `+0` `uint32 action;` — 0 = add, 1 = delete, 2 = reset
- `+4` `uint32 entity_id;`

### AvailableTaskData1_Struct L4691

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4691-L4695)

- `+0` `uint32 TaskID;`
- `+4` `uint32 TimeLimit;`
- `+8` `uint32 unknown2;`

### AvailableTaskData2_Struct L4697

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4697-L4699)

- `uint32 unknown1,unknown2,unknown3,unknown4;`

### AvailableTaskHeader_Struct L4685

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4685-L4689)

- `+0` `uint32 TaskCount;`
- `+4` `uint32 unknown1;`
- `+8` `uint32 TaskGiver;`

### AvailableTaskTrailer_Struct L4701

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4701-L4705)

- `uint32 ItemCount;`
- `uint32 unknown1, unknown2;`
- `uint32 StartZone;`

### AvaliableTask_Struct L4661

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Inactive example · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4661-L4678)

- `uint32 task_index;` — no idea, seen 0x1
- `uint32 task_master_id;` — entity ID
- `uint32 task_id;`
- `uint32 unknown012;`
- `uint32 activity_count;` — not sure, seen 2
- `char desc[1];` — variable length, 0 terminated
- `uint32 reward_platinum;` — not sure on these
- `uint32 reward_gold;`
- `uint32 reward_silver;`
- `uint32 reward_copper;`
- `char some_name[1];` — variable length, 0 terminated
- `uint8 unknown1;`
- `uint32 unknown2;` — 0xFFFFFFFF
- `uint32 unknown3;` — 0xFFFFFFFF
- `uint32 unknown4;` — seen 0x16
- `uint8 unknown5;`

### Bandolier_Struct L779

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L779-L783)

- `char Name[32];`
- `BandolierItem_Struct Items[EQ::profile::BANDOLIER_ITEM_COUNT];`

### BandolierCreate_Struct L5004

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 40 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5004-L5011)

- `+0` `uint32 Action;` — 0 for create
- `+4` `uint8 Number;`
- `+5` `char Name[32];`
- `+37` `uint16 Unknown37;` — seen 0x93FD
- `+39` `uint8 Unknown39;`

### BandolierDelete_Struct L5013

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 40 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5013-L5018)

- `+0` `uint32 Action;`
- `+4` `uint8 Number;`
- `+5` `uint8 Unknown05[35];`

### BandolierItem_Struct L771

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 72 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L771-L776)

- `+0` `uint32 ID;`
- `+4` `uint32 Icon;`
- `+8` `char Name[64];`

### BandolierSet_Struct L5020

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 40 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5020-L5025)

- `+0` `uint32 Action;`
- `+4` `uint8 Number;`
- `+5` `uint8 Unknown05[35];`

### BankerChange_Struct L4826

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 32 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4826-L4835)

Referenced by: [OP_BankerChange](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General#op_bankerchange)

- `+0` `uint32 platinum;`
- `+4` `uint32 gold;`
- `+8` `uint32 silver;`
- `+12` `uint32 copper;`
- `+16` `uint32 platinum_bank;`
- `+20` `uint32 gold_bank;`
- `+24` `uint32 silver_bank;`
- `+28` `uint32 copper_bank;`

### BarterBuyerActions L3166

Enum · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3166-L3197)

- `Barter_BuyerSearch = 0`
- `Barter_SellerSearch = 1`
- `Barter_BuyerModeOn = 2`
- `Barter_BuyerModeOff = 3`
- `Barter_BuyerItemStart = 4`
- `Barter_BuyerItemUpdate = 5`
- `Barter_BuyerItemRemove = 6`
- `Barter_SellItem = 7`
- `Barter_SellerTransactionComplete = 8`
- `Barter_BuyerTransactionComplete = 9`
- `Barter_BuyerInspectBegin = 10`
- `Barter_BuyerInspectEnd = 11`
- `Barter_BuyerAppearance = 12`
- `Barter_BuyerInspectWindow = 13`
- `Barter_BarterItemInspect = 14`
- `Barter_SellerBrowsing = 15`
- `Barter_BuyerSearchResults = 16`
- `Barter_Welcome = 17`
- `Barter_WelcomeMessageUpdate = 19`
- `Barter_Greeting = 20`
- `Barter_BuyerItemInspect = 21`
- `Barter_OpenBarterWindow = 23`
- `Barter_AddToBarterWindow = 26`
- `Barter_RemoveFromBarterWindow = 27`
- `Barter_RemoveFromMerchantWindow = 50`
- `Barter_FailedTransaction = 51`
- `Barter_BuyerCouldNotBeFound = 52`
- `Barter_FailedBuyerChecks = 53`
- `Barter_SellerCouldNotBeFound = 54`
- `Barter_FailedSellerChecks = 55`

### BarterBuyerSubActions L3199

Enum · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3199-L3205)

- `Barter_Success = 0`
- `Barter_Failure = 1`
- `Barter_DataOutOfDate = 4`
- `Barter_SellerDoesNotHaveItem = 6`
- `Barter_SameZone = 8`

### BarterItemSearchLinkRequest_Struct L3463

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 24 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3463-L3470)

Referenced by: [OP_Barter](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce#op_barter)

- `+0` `uint32 action;`
- `+4` `uint32 searcher_id;`
- `+8` `uint32 unknown_008;`
- `+12` `uint32 unknown_012;`
- `+16` `uint32 item_id;`
- `+20` `uint32 unknown_020;`

### BarterSearchRequest_Struct L3478

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 83 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3478-L3486)

- `+0` `uint32 action;`
- `+4` `char search_string[64];`
- `+68` `uint32 transaction_id;`
- `+72` `uint32 unknown_072;`
- `+76` `uint32 buyer_id;`
- `+80` `uint8 search_scope;` — 0 All Buyers, 1 Local Buyers
- `+81` `uint16 zone_id;`

### BazaarDeliveryCost_Struct L3138

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 14 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3138-L3143)

Referenced by: [OP_BazaarSearch](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce#op_bazaarsearch)

- `+0` `uint32 action;`
- `+4` `uint16 voucher_delivery_cost;`
- `+6` `float parcel_deliver_cost;` — percentage of item cost
- `+10` `uint32 unknown_010;`

### BazaarInspect_Struct L3112

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 80 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3112-L3118)

Referenced by: [OP_TraderShop](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce#op_tradershop)

- `+0` `uint32 action;`
- `+4` `char player_name[64];`
- `+68` `uint32 serial_number;`
- `+72` `uint32 item_id;`
- `+76` `uint32 trader_id;`
