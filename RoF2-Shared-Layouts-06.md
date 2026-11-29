[Protocol home](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Protocol) · [Opcode index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcode-Index) · [Layout index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layout-Index) · [Serialized formats](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Wire-Formats)

## Shared packet types · EnduranceUpdate_Struct to GMName_Struct

Fields are shown in declaration order. Unknown fields retain their source names.

### EnduranceUpdate_Struct L1487

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 10 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L1487-L1493)

Referenced by: [OP_EnduranceUpdate](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Expeditions-Mercenaries#op_enduranceupdate)

- `+0` `uint32 cur_end;`
- `+4` `uint32 max_end;`
- `+8` `uint16 spawn_id;`

### EnterWorld_Struct L65

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 72 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L65-L69)

- `+0` `char name[64];`
- `+64` `uint32 tutorial;` — 01 on "Enter Tutorial", 00 if not
- `+68` `uint32 return_home;` — 01 on "Return Home", 00 if not

### EntityId_Struct L91

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 4 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L91-L95)

Referenced by: [OP_Assist](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General#op_assist), [OP_DeleteSpawn](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General#op_deletespawn)

- `+0` `uint32 entity_id;`

### EnvDamage2_Struct L3038

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 31 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3038-L3047)

Referenced by: [OP_EnvDamage](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General#op_envdamage)

- `+0` `uint32 id;`
- `+4` `uint16 unknown4;`
- `+6` `uint32 damage;`
- `+10` `uint8 unknown10[12];`
- `+22` `uint8 dmgtype;` — FA = Lava, FB = Drowning, FC = Falling, FD = Trap
- `+23` `uint8 unknown2[4];`
- `+27` `uint16 constant;` — Always FFFF
- `+29` `uint16 unknown29;`

### EParticlePoint L4358

Enum · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4358-L4369)

- `eDefault`
- `eChest`
- `eHead`
- `eLeftHand`
- `eRigthHand`
- `eLeftFoot`
- `eRightFood`
- `eLeftEye`
- `eRightEye`
- `eMouth`

### EqGuid L50

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L50-L55)

- `+0` `uint32_t Id;`
- `+4` `uint16_t WorldId;`
- `+6` `uint16_t Reserved;`

### EvolveGetNextItem L6630

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 24 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L6630-L6635)

- `+0` `uint32 new_item_id;`
- `+4` `uint64 new_current_amount;`
- `+12` `uint64 from_current_amount;`
- `+20` `uint32 max_transfer_level;`

### EvolveItemMessaging L6588

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L6588-L6591)

Referenced by: [OP_EvolveItem](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Legacy-Login#op_evolveitem)

- `uint32 action;`
- `char serialized_data[];`

### EvolveItemToggle L6573

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 24 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L6573-L6579)

- `+0` `uint32 action;`
- `+4` `uint32 unknown_004;`
- `+8` `uint64 unique_id;`
- `+16` `uint32 percentage;`
- `+20` `uint32 activated;`

### EvolveTransfer L6621

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 24 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L6621-L6628)

- `+0` `uint32 item_from_id;`
- `+4` `uint32 item_from_current_amount;`
- `+8` `uint32 item_to_id;`
- `+12` `uint32 item_to_current_amount;`
- `+16` `uint32 compatibility;`
- `+20` `uint32 max_transfer_level;`

### EvolveXPWindowReceive L6581

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 24 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L6581-L6586)

- `+0` `uint32 action;`
- `+4` `uint32 unknown_004;`
- `+8` `uint64 item1_unique_id;`
- `+16` `uint64 item2_unique_id;`

### EvolveXPWindowSend L6593

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L6593-L6619)

Referenced by: [OP_EvolveItem](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Legacy-Login#op_evolveitem)

- `uint32 action;`
- `uint64 item1_unique_id;`
- `uint64 item2_unique_id;`
- `uint32 compatibility;`
- `uint32 max_transfer_level;`
- `uint8 item1_present;`
- `uint8 item2_present;`
- `std::string serialize_item_1;`
- `std::string serialize_item_2;`

### ExpansionInfo_Struct L71

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 4 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L71-L73)

Referenced by: [OP_ExpansionInfo](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-World#op_expansioninfo)

- `+0` `uint32 Expansions;`

### ExpeditionCommand_Struct L5769

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 72 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5769-L5774)

Referenced by: [OP_DzAddPlayer](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Expeditions-Mercenaries#op_dzaddplayer), [OP_DzMakeLeader](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Expeditions-Mercenaries#op_dzmakeleader), [OP_DzRemovePlayer](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Expeditions-Mercenaries#op_dzremoveplayer)

- `+0` `uint32 unknown000;`
- `+4` `uint32 unknown004;`
- `+8` `char name[64];`

### ExpeditionCommandSwap_Struct L5776

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 136 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5776-L5782)

Referenced by: [OP_DzSwapPlayer](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Expeditions-Mercenaries#op_dzswapplayer)

- `+0` `uint32 unknown000;`
- `+4` `uint32 unknown004;`
- `+8` `char add_player_name[64];` — swap to (player must confirm)
- `+72` `char rem_player_name[64];` — swap from

### ExpeditionExpireWarning L5784

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 4 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5784-L5787)

Referenced by: [OP_DzExpeditionEndsWarning](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Expeditions-Mercenaries#op_dzexpeditionendswarning)

- `+0` `uint32 minutes_remaining;`

### ExpeditionInvite_Struct L5689

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 272 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5689-L5700)

Referenced by: [OP_DzExpeditionInvite](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Expeditions-Mercenaries#op_dzexpeditioninvite)

- `+0` `uint32 client_id;` — unique character id
- `+4` `uint32 unknown004;` — added after titanium
- `+8` `char inviter_name[64];`
- `+72` `char expedition_name[128];`
- `+200` `uint8 swapping;` — 0: adding 1: swapping
- `+201` `char swap_name[64];` — if swapping, swap name being removed
- `+265` `uint8 padding[3];`
- `+268` `uint16 dz_zone_id;` — dz_id zone/instance pair, sent back in reply
- `+270` `uint16 dz_instance_id;`

### ExpeditionInviteResponse_Struct L5702

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 80 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5702-L5713)

Referenced by: [OP_DzExpeditionInviteResponse](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Expeditions-Mercenaries#op_dzexpeditioninviteresponse)

- `+0` `uint32 unknown000;`
- `+4` `uint32 unknown004;` — added after titanium
- `+8` `uint16 dz_zone_id;` — dz_id pair sent in invite
- `+10` `uint16 dz_instance_id;`
- `+12` `uint8 accepted;` — 0: declined 1: accepted
- `+13` `uint8 swapping;` — 0: adding 1: swapping (sent in invite)
- `+14` `char swap_name[64];` — swap name sent in invite
- `+78` `uint8 unknown078;` — padding garbage?
- `+79` `uint8 unknown079;` — padding garbage?

### ExpeditionLockoutTimerEntry_Struct L5747

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 392 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5747-L5753)

- `+0` `char expedition_name[128];` — variable length, null terminated, max 0x80 (128)
- `+128` `uint32 seconds_remaining;`
- `+132` `int32 event_type;` — seen -1 (0xffffffff) for replay timers and 1 for event timers
- `+136` `char event_name[256];` — variable length, null terminated, max 0x100 (256)

### ExpeditionLockoutTimers_Struct L5755

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5755-L5760)

Referenced by: [OP_DzExpeditionLockoutTimers](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Expeditions-Mercenaries#op_dzexpeditionlockouttimers)

- `uint32 client_id;`
- `uint32 count;`
- `ExpeditionLockoutTimerEntry_Struct timers[0];`

### ExpUpdate_Struct L1549

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L1549-L1553)

- `+0` `uint32 exp;` — Current experience ratio from 0 to 330
- `+4` `uint32 aaxp;` — @BP ??

### FaceChange_Struct L2576

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 24 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2576-L2593)

Referenced by: [OP_FaceChange](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General#op_facechange)

- `+0` `uint8 haircolor;`
- `+1` `uint8 beardcolor;`
- `+2` `uint8 eyecolor1;` — the eyecolors always seem to be the same, maybe left and right eye?
- `+3` `uint8 eyecolor2;`
- `+4` `uint8 hairstyle;`
- `+5` `uint8 beard;`
- `+6` `uint8 face;`
- `+7` `uint8 unused_padding;`
- `+8` `uint32 drakkin_heritage;`
- `+12` `uint32 drakkin_tattoo;`
- `+16` `uint32 drakkin_details;`
- `+20` `uint32 entity_id;`

### FindableNPC_Struct L5635

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 112 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5635-L5647)

- `+0` `uint32 Action;` — 0 = Add, 1 = Remove
- `+4` `uint32 EntityID;`
- `+8` `char Name[64];`
- `+72` `char LastName[32];`
- `+104` `uint32 Race;`
- `+108` `uint8 Class;`
- `+109` `uint8 Unknown109;` — Observed 0x16
- `+110` `uint8 Unknown110;` — Observed 0x06
- `+111` `uint8 Unknown111;` — Observed 0x24

### FindPerson_Point L4430

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4430-L4434)

- `+0` `float y;`
- `+4` `float x;`
- `+8` `float z;`

### FindPersonRequest_Struct L4436

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 16 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4436-L4439)

Referenced by: [OP_FindPersonRequest](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General-Later#op_findpersonrequest)

- `+0` `uint32 npc_id;`
- `+4` `FindPerson_Point client_pos;`

### FindPersonResult_Struct L4442

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4442-L4445)

- `FindPerson_Point dest;`
- `FindPerson_Point path[0];` — last element must be the same as dest

### fling_struct L6373

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 28 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L6373-L6384)

- `+0` `uint32 collision;` — 0 collision is off, anything else it's on
- `+4` `int32 travel_time;` — ms -- UF we need to calc this, RoF+ -1 auto calcs
- `+8` `uint8 unk3;` — bool, set to 1 has something to do with z-axis or something weird things happen if the new Z is above or equal to yours
- `+9` `uint8 disable_fall_damage;` — 1 you take no fall damage, 0 you take fall damage
- `+10` `uint8 padding[2];`
- `+12` `float speed_z;`
- `+16` `float new_y;`
- `+20` `float new_x;`
- `+24` `float new_z;`

### FormattedMessage_Struct L3845

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3845-L3850)

Referenced by: [OP_FormattedMessage](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General#op_formattedmessage)

- `uint32 unknown0;` — 1 means from world server
- `uint32 string_id;`
- `uint32 type;`
- `char message[0];`

### GetItems_Struct L3758

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3758-L3762)

- `uint32 items[EQ::invtype::BAZAAR_SIZE];`
- `int32 serial_number[EQ::invtype::BAZAAR_SIZE];`
- `int32 charges[EQ::invtype::BAZAAR_SIZE];`

### GiveItem_Struct L2044

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2044-L2049)

- `+0` `uint16 to_entity;`
- `+2` `int16 to_equipSlot;`
- `+4` `uint16 from_entity;`
- `+6` `int16 from_equipSlot;`

### GMDelCorpse_Struct L2778

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 129 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2778-L2782)

- `+0` `char corpsename[64];`
- `+64` `char gmname[64];`
- `+128` `uint8 unknown;`

### GMEmoteZone_Struct L2798

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 512 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2798-L2800)

- `+0` `char text[512];`

### GMFind_Struct L1979

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 152 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L1979-L1988)

Referenced by: [OP_GMFind](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Achievements-Guild-GM#op_gmfind)

- `+0` `char charname[64];`
- `+64` `char gmname[64];`
- `+128` `uint32 success;`
- `+132` `uint32 zoneID;`
- `+136` `float x;`
- `+140` `float y;`
- `+144` `float z;`
- `+148` `uint32 unknown2;`

### GMGoto_Struct L1990

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 152 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L1990-L2001)

- `+0` `char charname[64];`
- `+64` `char gmname[64];`
- `+128` `uint32 success;`
- `+132` `uint32 zoneID;`
- `+136` `int32 y;`
- `+140` `int32 x;`
- `+144` `int32 z;`
- `+148` `uint32 unknown2;` — E0 E0 56 00

### GMKick_Struct L2784

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 129 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2784-L2788)

- `+0` `char name[64];`
- `+64` `char gmname[64];`
- `+128` `uint8 unknown;`

### GMKill_Struct L2791

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 129 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2791-L2795)

- `+0` `char name[64];`
- `+64` `char gmname[64];`
- `+128` `uint8 unknown;`

### GMLastName_Struct L2003

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 200 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2003-L2009)

Referenced by: [OP_GMLastName](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Achievements-Guild-GM#op_gmlastname)

- `+0` `char name[64];`
- `+64` `char gmname[64];`
- `+128` `char lastname[64];`
- `+192` `uint16 unknown[4];` — 0x00, 0x00

### GMName_Struct L2770

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 196 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2770-L2776)

- `+0` `char oldname[64];`
- `+64` `char gmname[64];`
- `+128` `char newname[64];`
- `+192` `uint8 badname;`
- `+193` `uint8 unknown[3];`
