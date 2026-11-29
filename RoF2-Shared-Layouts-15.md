[Protocol home](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Protocol) · [Opcode index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcode-Index) · [Layout index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layout-Index) · [Serialized formats](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Wire-Formats)

## Shared packet types · TaskActivityData1_Struct to TradeRequest_Struct

Fields are shown in declaration order. Unknown fields retain their source names.

### TaskActivityData1_Struct L4745

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 20 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4745-L4751)

- `+0` `uint32 GoalCount;`
- `+4` `uint32 unknown1;` — 0xffffffff
- `+8` `uint32 unknown2;` — 0xffffffff
- `+12` `uint32 ZoneID;` — seen 0x36
- `+16` `uint32 unknown3;`

### TaskActivityHeader_Struct L4734

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 32 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4734-L4743)

- `+0` `uint32 TaskSequenceNumber;`
- `+4` `uint32 unknown2;` — Seen 0x00000002
- `+8` `uint32 TaskID;`
- `+12` `uint32 ActivityID;`
- `+16` `uint32 unknown3;`
- `+20` `uint32 ActivityType;`
- `+24` `uint32 Optional;`
- `+28` `uint32 unknown5;`

### TaskActivityShort_Struct L4759

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 28 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4759-L4767)

- `+0` `uint32 TaskSequenceNumber;`
- `+4` `uint32 unknown2;` — Seen 0x00000002
- `+8` `uint32 TaskID;`
- `+12` `uint32 ActivityID;`
- `+16` `uint32 unknown3;`
- `+20` `uint32 ActivityType;` — 0xffffffff for the short packet
- `+24` `uint32 unknown4;`

### TaskActivityTrailer_Struct L4753

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4753-L4756)

- `+0` `uint32 DoneCount;`
- `+4` `uint32 unknown1;` — Seen 1

### TaskComplete_Struct L4780

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Inactive example · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4780-L4783)

- `uint32 unknown00;` — 0x00000000
- `uint32 unknown04;` — 0x00000002

### TaskDescription_Struct L4559

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Inactive example · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4559-L4575)

- `uint32 activity_count;` — not right.
- `uint32 taskid;`
- `uint8 unk;`
- `uint32 id3;`
- `uint32 unknown13;`
- `char name[1];` — variable length, 0 terminated
- `uint32 unknown18;`
- `uint32 unknown22;`
- `char desc[1];` — variable length, 0 terminated
- `uint32 reward_count;` — not sure
- `uint32 unknown31;`
- `uint32 unknown35;`
- `uint16 unknown39;`
- `char reward_link[1];` — variable length, 0 terminated
- `uint32 unknown43;` — maybe crystal count?

### TaskDescriptionData1_Struct L4715

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4715-L4719)

Referenced by: [OP_TaskDescription](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Tasks-Social#op_taskdescription)

- `+0` `uint32 Duration;`
- `+4` `uint32 dur_code;` — if Duration == 0
- `+8` `uint32 StartTime;`

### TaskDescriptionData2_Struct L4721

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 13 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4721-L4726)

Referenced by: [OP_TaskDescription](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Tasks-Social#op_taskdescription)

- `+0` `uint8 has_rewards;`
- `+1` `uint32 coin_reward;`
- `+5` `uint32 xp_reward;`
- `+9` `uint32 faction_reward;`

### TaskDescriptionHeader_Struct L4707

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 17 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4707-L4713)

Referenced by: [OP_TaskDescription](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Tasks-Social#op_taskdescription)

- `+0` `uint32 SequenceNumber;` — The order the tasks appear in the journal. 0 for first task, 1 for second, etc.
- `+4` `uint32 TaskID;`
- `+8` `uint8 open_window;`
- `+9` `uint32 task_type;`
- `+13` `uint32 reward_type;` — if this != 4 says Ebon Crystals else Radiant Crystals

### TaskDescriptionTrailer_Struct L4728

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 5 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4728-L4732)

Referenced by: [OP_TaskDescription](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Tasks-Social#op_taskdescription)

- `+0` `uint32 Points;`
- `+4` `uint8 has_reward_selection;` — uses newer reward selection window, not in all clients

### TaskHistory_Struct L4641

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Inactive example · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4641-L4644)

- `uint32 completed_count;`
- `TaskHistoryEntry_Struct entries[0];`

### TaskHistoryEntry_Struct L4636

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Inactive example · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4636-L4640)

- `uint32 task_id;`
- `char name[1];`
- `uint32 completed_time;`

### TaskHistoryReplyData1_Struct L4795

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 4 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4795-L4797)

- `+0` `uint32 ActivityType;`

### TaskHistoryReplyData2_Struct L4799

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 20 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4799-L4805)

- `+0` `uint32 GoalCount;`
- `+4` `uint32 unknown04;` — 0xffffffff
- `+8` `uint32 unknown08;` — 0xffffffff
- `+12` `uint32 ZoneID;`
- `+16` `uint32 unknown16;`

### TaskHistoryReplyHeader_Struct L4790

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4790-L4793)

- `+0` `uint32 TaskID;`
- `+4` `uint32 ActivityCount;`

### TaskHistoryRequest_Struct L4786

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 4 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4786-L4788)

- `+0` `uint32 TaskIndex;` — This is the sequence the task was sent in the Completed Tasks packet.

### TaskSelectorActivities_Struct L4619

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Inactive example · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4619-L4634)

- `uint32 ActivityNumber;` — Seen 0 to 4
- `uint32 ActivityType;` — Guessed - 1 = Give? 2 = Kill? 3 = Loot? 5 = Speak?
- `uint32 Unknown14;` — Seen 0
- `char Text1;` — Seen 0
- `uint32 Text2Len;` — Size of the following string
- `char Text2;` — If the previous field is 0, this field is not send (item name?)
- `uint32 GoalCount;` — Seen 1
- `uint32 NumString1Len;` — Seen 2
- `char NumString1;` — Seen "-1"
- `uint32 NumString2Len;` — Seen 2
- `char NumString2;` — Seen "-1"
- `char ZoneIDString;` — Seen "188" tutoriala
- `char Text3[1];` — Null Terminated
- `char NumString3;` — Null Terminated - Seen "1546"

### TaskSelectorData_Struct L4607

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Inactive example · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4607-L4617)

- `uint32 TaskID;` — Seen 208
- `float Unknown5;` — Seen 1.0
- `uint32 Unknown6;` — Seen 0
- `uint32 Unknown7;` — Seen 0
- `char TaskName[1];` — Null Terminated
- `char TaskDescription[1];` — Null Terminated
- `uint8 Unknown10;` — Possibly another Null Terminated String? Seen 0
- `uint32 ActivityCount;` — Seen 5
- `TaskSelectorActivities_Struct Activities[1];`

### TaskSelectorWindowHeader_Struct L4600

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Inactive example · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4600-L4605)

- `uint32 TaskCount;` — Guessed - Seen 1
- `uint32 Unknown2;` — Seen 2
- `uint32 TaskGiver;` — Guessed - Seen 1517
- `TaskSelectorData_Struct Tasks[1];`

### TempMerchantList L4410

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 20 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4410-L4416)

- `+0` `uint32 npcid;`
- `+4` `uint32 slot;`
- `+8` `uint32 item;`
- `+12` `uint32 charges;` — charges/quantity
- `+16` `uint32 origslot;`

### TimeOfDay_Struct L2146

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2146-L2152)

Referenced by: [OP_TimeOfDay](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Zone-Entry#op_timeofday)

- `+0` `uint8 hour;`
- `+1` `uint8 minute;`
- `+2` `uint8 day;`
- `+3` `uint8 month;`
- `+4` `uint32 year;`

### TitleEntry_Struct L4461

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4461-L4465)

- `uint32 title_id;`
- `char title[1];`
- `char suffix[1];`

### TitleList_Struct L4479

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4479-L4483)

- `uint32 title_count;`
- `TitleListEntry_Struct titles[0];` — list of title structs

### TitleListEntry_Struct L4473

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4473-L4477)

- `uint32 unknown0;` — title ID
- `char prefix[1];` — variable length, null terminated
- `char postfix[1];` — variable length, null terminated

### Titles_Struct L4467

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4467-L4470)

- `uint32 title_count;`
- `TitleEntry_Struct titles[0];`

### Track_Struct L3652

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 76 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3652-L3661)

Referenced by: [OP_Track](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General#op_track)

- `+0` `uint32 entityid;`
- `+4` `float distance;`
- `+8` `uint8 level;`
- `+9` `uint8 is_npc;`
- `+10` `char name[64];`
- `+74` `uint8 is_pet;`
- `+75` `uint8 is_merc;`

### Tracking_Struct L3663

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3663-L3665)

- `Track_Struct Entrys[0];`

### TrackTarget_Struct L3667

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 4 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3667-L3670)

- `+0` `uint32 EntityID;`

### TradeAccept_Struct L2607

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2607-L2611)

- `+0` `uint32 from_mob_id;`
- `+4` `uint32 unknown4;` — seems to be garbage

### TradeBusy_Struct L2626

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2626-L2634)

- `+0` `uint32 to_mob_id;`
- `+4` `uint32 from_mob_id;`
- `+8` `uint8 type;` — Seen 01
- `+9` `uint8 unknown09;` — Seen EF (239)
- `+10` `uint8 unknown10;` — Seen FF (255)
- `+11` `uint8 unknown11;` — Seen FF (255)

### TradeCoin_Struct L1709

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L1709-L1715)

- `+0` `uint32 trader;`
- `+4` `uint8 slot;`
- `+5` `uint16 unknown5;`
- `+7` `uint8 unknown7;`
- `+8` `uint32 amount;`

### TradeMoneyUpdate_Struct L1716

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L1716-L1720)

- `+0` `uint32 trader;`
- `+4` `uint32 type;`
- `+8` `uint32 amount;`

### Trader_ShowItems_Struct L3779

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 20 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3779-L3784)

Referenced by: [OP_Trader](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce#op_trader)

- `+0` `uint32 action;`
- `+4` `uint32 entity_id;`
- `+8` `uint32 Unknown08[3];`

### Trader_Struct L3744

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3744-L3749)

Referenced by: [OP_Trader](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce#op_trader)

- `uint32 action;`
- `uint32 unknown_004;`
- `uint64 items[EQ::invtype::BAZAAR_SIZE];`
- `uint32 item_cost[EQ::invtype::BAZAAR_SIZE];`

### TraderBuy_Struct L3786

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 284 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3786-L3804)

Referenced by: [OP_TraderBuy](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce#op_traderbuy), [OP_TraderShop](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce#op_tradershop)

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

### TraderClick_Struct L3837

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 16 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3837-L3843)

Referenced by: [OP_TraderShop](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce#op_tradershop)

- `+0` `uint32 Code;`
- `+4` `uint32 TraderID;`
- `+8` `uint32 Unknown008;`
- `+12` `uint32 Approval;`

### TraderDelItem_Struct L3830

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 16 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3830-L3835)

Referenced by: [OP_TraderDelItem](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce#op_traderdelitem)

- `+0` `uint32 unknown_000;`
- `+4` `uint32 trader_id;`
- `+8` `uint32 item_id;`
- `+12` `uint32 unknown_012;`

### TradeRequest_Struct L2601

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2601-L2605)

Referenced by: [OP_TradeRequestAck](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce#op_traderequestack)

- `+0` `uint32 to_mob_id;`
- `+4` `uint32 from_mob_id;`
