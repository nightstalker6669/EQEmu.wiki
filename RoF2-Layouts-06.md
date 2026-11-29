[Protocol home](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Protocol) · [Opcode index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcode-Index) · [Layout index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layout-Index) · [Serialized formats](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Wire-Formats)

## RoF2 patch layouts · EvolveXPWindowReceive_Struct to GMTrainee_Struct

Fields are shown in declaration order. Unknown fields retain their source names.

### EvolveXPWindowReceive_Struct L5512

Struct · Source-defined layout · 24 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L5512-L5517)

- `+0` `uint32 action;`
- `+4` `uint32 unknown_004;`
- `+8` `uint64 item1_unique_id;`
- `+16` `uint64 item2_unique_id;`

### EvolveXPWindowSendDetails_Struct L5519

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L5519-L5528)

- `uint32 action;`
- `uint64 item1_unique_id;`
- `uint64 item2_unique_id;`
- `uint32 compatibility;`
- `uint32 max_transfer_level;`
- `uint8 item1_present;`
- `uint8 item2_present;`
- `char serialize_data[];`

### EvolvingItem_Struct L4777

Struct · Source-defined layout · 25 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4777-L4784)

- `+0` `uint32 final_item_id;`
- `+4` `int32 evolve_level;`
- `+8` `double progress;`
- `+16` `uint8 activated;`
- `+17` `int32 evolve_max_level;`
- `+21` `uint8 unknown005[4];`

### ExpansionInfo_Struct L4720

Struct · Source-defined layout · 68 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4720-L4723)

Referenced by: [OP_ExpansionInfo](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-World#op_expansioninfo)

- `+0` `char Unknown000[64];`
- `+64` `uint32 Expansions;`

### ExpeditionCommand_Struct L5181

Struct · Source-defined layout · 72 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L5181-L5186)

Referenced by: [OP_DzAddPlayer](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Expeditions-Mercenaries#op_dzaddplayer), [OP_DzMakeLeader](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Expeditions-Mercenaries#op_dzmakeleader), [OP_DzRemovePlayer](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Expeditions-Mercenaries#op_dzremoveplayer)

- `+0` `uint32 unknown000;`
- `+4` `uint32 unknown004;`
- `+8` `char name[64];`

### ExpeditionCommandSwap_Struct L5188

Struct · Source-defined layout · 136 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L5188-L5194)

Referenced by: [OP_DzSwapPlayer](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Expeditions-Mercenaries#op_dzswapplayer)

- `+0` `uint32 unknown000;`
- `+4` `uint32 unknown004;`
- `+8` `char add_player_name[64];` — swap to (player must confirm)
- `+72` `char rem_player_name[64];` — swap from

### ExpeditionExpireWarning L5196

Struct · Source-defined layout · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L5196-L5201)

Referenced by: [OP_DzExpeditionEndsWarning](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Expeditions-Mercenaries#op_dzexpeditionendswarning)

- `+0` `uint32 client_id;`
- `+4` `uint32 unknown004;`
- `+8` `uint32 minutes_remaining;`

### ExpeditionInvite_Struct L5101

Struct · Source-defined layout · 272 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L5101-L5112)

Referenced by: [OP_DzExpeditionInvite](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Expeditions-Mercenaries#op_dzexpeditioninvite)

- `+0` `uint32 client_id;` — unique character id
- `+4` `uint32 unknown004;`
- `+8` `char inviter_name[64];`
- `+72` `char expedition_name[128];`
- `+200` `uint8 swapping;` — 0: adding 1: swapping
- `+201` `char swap_name[64];` — if swapping, swap name being removed
- `+265` `uint8 padding[3];`
- `+268` `uint16 dz_zone_id;` — dz_id zone/instance pair, sent back in reply
- `+270` `uint16 dz_instance_id;`

### ExpeditionInviteResponse_Struct L5114

Struct · Source-defined layout · 80 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L5114-L5125)

Referenced by: [OP_DzExpeditionInviteResponse](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Expeditions-Mercenaries#op_dzexpeditioninviteresponse)

- `+0` `uint32 unknown000;`
- `+4` `uint32 unknown004;`
- `+8` `uint16 dz_zone_id;` — dz_id pair sent in invite
- `+10` `uint16 dz_instance_id;`
- `+12` `uint8 accepted;` — 0: declined 1: accepted
- `+13` `uint8 swapping;` — 0: adding 1: swapping (sent in invite)
- `+14` `char swap_name[64];` — swap name sent in invite
- `+78` `uint8 unknown078;` — padding garbage?
- `+79` `uint8 unknown079;` — padding garbage?

### ExpeditionLockoutTimerEntry_Struct L5159

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L5159-L5165)

- `char expedition_name[1];` — variable length, null terminated, max 0x80 (128)
- `uint32 seconds_remaining;`
- `int32 event_type;` — seen -1 (0xffffffff) for replay timers and 1 for event timers
- `char event_name[1];` — variable length, null terminated, max 0x100 (256)

### ExpeditionLockoutTimers_Struct L5167

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L5167-L5172)

- `uint32 client_id;`
- `uint32 count;`
- `ExpeditionLockoutTimerEntry_Struct timers[0];`

### ExpUpdate_Struct L1744

Struct · Source-defined layout · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L1744-L1748)

- `+0` `uint32 exp;` — Current experience ratio from 0 to 330
- `+4` `uint32 aaxp;` — @BP ??

### FaceChange_Struct L2673

Struct · Source-defined layout · 24 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2673-L2687)

Referenced by: [OP_FaceChange](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General#op_facechange)

- `+0` `uint8 haircolor;`
- `+1` `uint8 beardcolor;`
- `+2` `uint8 eyecolor1;`
- `+3` `uint8 eyecolor2;`
- `+4` `uint8 hairstyle;`
- `+5` `uint8 beard;`
- `+6` `uint8 face;`
- `+7` `uint8 unused_padding;`
- `+8` `uint32 drakkin_heritage;`
- `+12` `uint32 drakkin_tattoo;`
- `+16` `uint32 drakkin_details;`
- `+20` `uint32 entity_id;`

### FindPerson_Point L4040

Struct · Source-defined layout · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4040-L4044)

- `+0` `float y;`
- `+4` `float x;`
- `+8` `float z;`

### FindPersonRequest_Struct L4046

Struct · Source-defined layout · 40 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4046-L4055)

Referenced by: [OP_FindPersonRequest](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General-Later#op_findpersonrequest)

- `+0` `uint32 unknown00;`
- `+4` `uint32 npc_id;`
- `+8` `uint32 unknown08;`
- `+12` `uint32 unknown12;`
- `+16` `FindPerson_Point client_pos;`
- `+28` `uint32 unknown28;`
- `+32` `uint32 unknown32;`
- `+36` `uint32 unknown36;`

### FindPersonResult_Struct L4058

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4058-L4061)

- `FindPerson_Point dest;`
- `FindPerson_Point path[0];` — last element must be the same as dest

### FormattedMessage_Struct L3690

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3690-L3696)

- `uint32 unknown0;`
- `uint32 string_id;`
- `uint32 type;`
- `char message[0];`

### GetItems_Struct L3604

Struct · Source-defined layout · 800 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3604-L3606)

- `+0` `uint32 items[200];`

### GiveItem_Struct L2198

Struct · Source-defined layout · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2198-L2203)

- `+0` `uint16 to_entity;`
- `+2` `int16 to_equipSlot;`
- `+4` `uint16 from_entity;`
- `+6` `int16 from_equipSlot;`

### GMDelCorpse_Struct L2884

Struct · Source-defined layout · 129 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2884-L2888)

- `+0` `char corpsename[64];`
- `+64` `char gmname[64];`
- `+128` `uint8 unknown;`

### GMEmoteZone_Struct L2904

Struct · Source-defined layout · 512 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2904-L2906)

- `+0` `char text[512];`

### GMGoto_Struct L2132

Struct · Source-defined layout · 152 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2132-L2143)

- `+0` `char charname[64];`
- `+64` `char gmname[64];`
- `+128` `uint32 success;`
- `+132` `uint32 zoneID;`
- `+136` `int32 y;`
- `+140` `int32 x;`
- `+144` `int32 z;`
- `+148` `uint32 unknown2;` — E0 E0 56 00

### GMKick_Struct L2890

Struct · Source-defined layout · 129 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2890-L2894)

- `+0` `char name[64];`
- `+64` `char gmname[64];`
- `+128` `uint8 unknown;`

### GMKill_Struct L2897

Struct · Source-defined layout · 129 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2897-L2901)

- `+0` `char name[64];`
- `+64` `char gmname[64];`
- `+128` `uint8 unknown;`

### GMLastName_Struct L2145

Struct · Source-defined layout · 232 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2145-L2152)

Referenced by: [OP_GMLastName](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Achievements-Guild-GM#op_gmlastname)

- `+0` `char name[64];`
- `+64` `char gmname[64];`
- `+128` `char lastname[64];`
- `+192` `uint16 unknown[4];` — 0x00, 0x00, 0x01, 0x00 = Update the clients
- `+200` `uint32 unknown200[8];`

### GMName_Struct L2876

Struct · Source-defined layout · 196 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2876-L2882)

- `+0` `char oldname[64];`
- `+64` `char gmname[64];`
- `+128` `char newname[64];`
- `+192` `uint8 badname;`
- `+193` `uint8 unknown[3];`

### GMSkillChange_Struct L827

Struct · Source-defined layout · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L827-L835)

- `+0` `uint16 npcid;`
- `+2` `uint8 unknown1[2];` — something like PC_ID, but not really. stays the same thru the session though
- `+4` `uint16 skillbank;` — 0 if normal skills, 1 if languages
- `+6` `uint8 unknown2[2];`
- `+8` `uint16 skill_id;`
- `+10` `uint8 unknown3[2];`

### GMSummon_Struct L2121

Struct · Source-defined layout · 152 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2121-L2130)

- `+0` `char charname[64];`
- `+64` `char gmname[64];`
- `+128` `uint32 success;`
- `+132` `uint32 zoneID;`
- `+136` `int32 y;`
- `+140` `int32 x;`
- `+144` `int32 z;`
- `+148` `uint32 unknown2;` — E0 E0 56 00

### GMToggle_Struct L4564

Struct · Source-defined layout · 68 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4564-L4567)

- `+0` `uint8 unknown0[64];`
- `+64` `uint32 toggle;`

### GMTrainee_Struct L811

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L811-L818)

- `uint32 npcid;`
- `uint32 playerid;`
- `uint32 skills[PACKET_SKILL_ARRAY_SIZE];`
- `uint8 unknown408[40];`
