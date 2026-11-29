[Protocol home](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Protocol) · [Opcode index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcode-Index) · [Layout index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layout-Index) · [Serialized formats](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Wire-Formats)

## Shared packet types · RaceClassAllocation to SetTitleReply_Struct

Fields are shown in declaration order. Unknown fields retain their source names.

### RaceClassAllocation L6638

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L6638-L6642)

- `unsigned int Index;`
- `unsigned int BaseStats[7];`
- `unsigned int DefaultPointAllocation[7];`

### RaceClassCombos L6644

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L6644-L6651)

- `unsigned int ExpansionRequired;`
- `unsigned int Race;`
- `unsigned int Class;`
- `unsigned int Deity;`
- `unsigned int AllocationIndex;`
- `unsigned int Zone;`

### RaidAdd_Struct L4935

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 136 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4935-L4943)

- `+0` `uint32 action;`
- `+4` `char player_name[64];` — should both be the player's name
- `+68` `char leader_name[64];`
- `+132` `uint8 _class;`
- `+133` `uint8 level;`
- `+134` `uint8 has_group;`
- `+135` `uint8 unknown135;` — seems to be 0x42 or 0

### RaidAddMember_Struct L4908

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 148 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4908-L4914)

Referenced by: [OP_RaidUpdate](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Groups-Adventures#op_raidupdate)

- `+0` `RaidGeneral_Struct raidGen;` — param = (group num-1); 0xFFFFFFFF = no group
- `+140` `uint8 _class;`
- `+141` `uint8 level;`
- `+142` `uint8 isGroupLeader;`
- `+143` `uint8 flags[5];` — no idea if these are needed...

### RaidCreate_Struct L4945

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 72 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4945-L4949)

Referenced by: [OP_RaidJoin](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Groups-Adventures#op_raidjoin)

- `+0` `uint32 action;`
- `+4` `char leader_name[64];`
- `+68` `uint32 leader_id;`

### RaidDetails_Struct L4963

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4963-L4970)

- `uint32 action;` — =6,20
- `char leader_name[64];`
- `uint32 unknown68[4];`
- `LeadershipAA_Struct abilities;` — ranks in backwards byte order
- `uint8 unknown128[142];`
- `uint32 leader_id;`

### RaidGeneral_Struct L4900

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 140 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4900-L4906)

Referenced by: [OP_RaidInvite](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Groups-Adventures#op_raidinvite), [OP_RaidUpdate](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Groups-Adventures#op_raidupdate)

- `+0` `uint32 action;`
- `+4` `char player_name[64];` — should both be the player's name
- `+68` `uint32 unknown1;`
- `+72` `char leader_name[64];`
- `+136` `uint32 parameter;`

### RaidLeadershipAA_Struct L833

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L833-L855)

Referenced by: [OP_RaidUpdate](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Groups-Adventures#op_raidupdate)

- [RaidLeadershipAA_Struct anonymous union at L834](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-13#raidleadershipaa_struct-anonymous-union-at-l834-l834)

### RaidLeadershipAA_Struct anonymous union at L834 L834

Union · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L834-L854)

- [Anonymous struct at L835](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-02#anonymous-struct-at-l835-l835)
- `uint32 ranks[MAX_RAID_LEADERSHIP_AA_ARRAY];`

### RaidLeadershipUpdate_Struct L4926

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4926-L4933)

Referenced by: [OP_RaidUpdate](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Groups-Adventures#op_raidupdate)

- `uint32 action;`
- `char player_name[64];`
- `char leader_name[64];`
- `GroupLeadershipAA_Struct group;` — unneeded
- `RaidLeadershipAA_Struct raid;`
- `char Unknown260[128];` — unverified

### RaidMemberInfo_Struct L4951

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4951-L4961)

- `uint8 group_number;`
- `char member_name[1];` — dyanmic length, null terminated '\0'
- `uint8 unknown00;`
- `uint8 _class;`
- `uint8 level;`
- `uint8 is_raid_leader;`
- `uint8 is_group_leader;`
- `uint8 main_tank;` — not sure
- `uint8 unknown06[5];` — prolly more flags

### RaidMembers_Struct L4972

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4972-L4977)

- `RaidDetails_Struct details;`
- `uint32 member_count;` — including leader
- `RaidMemberInfo_Struct members[1];`
- `RaidMemberInfo_Struct empty;` — seem to have an extra member with a 0 length name on the end

### RaidMOTD_Struct L4921

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 1164 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4921-L4924)

Referenced by: [OP_RaidInvite](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Groups-Adventures#op_raidinvite), [OP_RaidUpdate](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Groups-Adventures#op_raidupdate)

- `+0` `RaidGeneral_Struct general;`
- `+140` `char motd[1024];`

### RaidNote_Struct L4916

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 204 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4916-L4919)

Referenced by: [OP_RaidInvite](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Groups-Adventures#op_raidinvite), [OP_RaidUpdate](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Groups-Adventures#op_raidupdate)

- `+0` `RaidGeneral_Struct general;`
- `+140` `char note[64];`

### RandomReply_Struct L2057

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 76 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2057-L2063)

Referenced by: [OP_RandomReply](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General#op_randomreply)

- `+0` `uint32 low;`
- `+4` `uint32 high;`
- `+8` `uint32 result;`
- `+12` `char name[64];`

### RandomReq_Struct L2051

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2051-L2054)

- `+0` `uint32 low;`
- `+4` `uint32 high;`

### RecipeAutoCombine_Struct L4347

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 20 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4347-L4355)

Referenced by: [OP_RecipeAutoCombine](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce#op_recipeautocombine)

- `+0` `uint32 object_type;`
- `+4` `uint32 some_id;`
- `+8` `uint32 unknown1;` — echoed in reply
- `+12` `uint32 recipe_id;`
- `+16` `uint32 reply_code;` — 93 64 e1 00 (junk) in request

### RecipeReply_Struct L4336

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 84 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4336-L4344)

- `+0` `uint32 object_type;`
- `+4` `uint32 some_id;` — same as in favorites
- `+8` `uint32 component_count;`
- `+12` `uint32 recipe_id;`
- `+16` `uint32 trivial;`
- `+20` `char recipe_name[64];`

### RecipesSearch_Struct L4324

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 80 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4324-L4333)

- `+0` `uint32 object_type;` — same as in favorites
- `+4` `uint32 some_id;` — same as in favorites
- `+8` `uint32 mintrivial;`
- `+12` `uint32 maxtrivial;`
- `+16` `char query[56];`
- `+72` `uint32 unknown4;` — is set to 00 03 00 00
- `+76` `uint32 unknown5;` — is set to 4C DD 12 00

### RemoveNimbusEffect_Struct L597

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L597-L602)

- `+0` `uint32 spawnid;` — Spawn ID
- `+4` `int32 nimbus_effect;` — Nimbus Effect Number

### RequestClientZoneChange_Struct L1307

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 24 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L1307-L1315)

Referenced by: [OP_RequestClientZoneChange](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Zone-Entry#op_requestclientzonechange)

- `+0` `uint16 zone_id;`
- `+2` `uint16 instance_id;`
- `+4` `float y;`
- `+8` `float x;`
- `+12` `float z;`
- `+16` `float heading;`
- `+20` `uint32 type;` — unknown... values

### RespawnOptions_Struct L5263

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5263-L5272)

- `uint32 bind_number;` — Number of this bind in the iteration
- `uint32 bind_zone_id;` — ID of the zone for this bind point or resurect point
- `float x;` — X loc for this bind point
- `float y;` — Y loc for this bind point
- `float z;` — Z loc for this bind point
- `float heading;` — Heading for this bind point
- `char bind_zone_name[1];` — Or "Bind Location" or "Resurrect"
- `uint8 validity;` — 0 = valid choice, 1 = not a valid choice at this time (resurrection)

### RespawnWindow_Struct L5274

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5274-L5281)

- `uint32 unknown000;` — Seen 0
- `uint32 time_remaining;` — Total time before respawn in milliseconds
- `uint32 unknown008;` — Seen 0
- `uint32 total_binds;` — Total Bind Point Options? - Seen 2
- `RespawnOptions_Struct bind_points;`

### Resurrect_Struct L2986

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 228 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2986-L3001)

Referenced by: [OP_RezzAnswer](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General-Later#op_rezzanswer), [OP_RezzRequest](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General-Later#op_rezzrequest)

- `+0` `uint32 unknown000;`
- `+4` `uint16 zone_id;`
- `+6` `uint16 instance_id;`
- `+8` `float y;`
- `+12` `float x;`
- `+16` `float z;`
- `+20` `uint32 unknown020;`
- `+24` `char your_name[64];`
- `+88` `uint32 unknown088;`
- `+92` `char rezzer_name[64];`
- `+156` `int32 spellid;`
- `+160` `char corpse_name[64];`
- `+224` `uint32 action;`

### Sacrifice_Struct L3025

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3025-L3029)

- `+0` `uint32 CasterID;`
- `+4` `uint32 TargetID;`
- `+8` `uint32 Confirm;`

### Save_Struct L5065

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 192 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5065-L5067)

Referenced by: [OP_Save](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General-Later#op_save)

- `+0` `uint8 unknown00[192];`

### SayLinkBodyFrame_Struct L6404

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L6404-L6419)

- `char ActionID[1];`
- `char ItemID[5];`
- `char Augment1[5];`
- `char Augment2[5];`
- `char Augment3[5];`
- `char Augment4[5];`
- `char Augment5[5];`
- `char Augment6[5];`
- `char IsEvolving[1];`
- `char EvolveGroup[4];`
- `char EvolveLevel[2];`
- `char OrnamentIcon[5];`
- `char Hash[8];`

### SelectTributeReply_Struct L4254

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4254-L4258)

- `uint32 client_id;` — echoed from request.
- `uint32 tribute_id;`
- `char description[0];`

### SelectTributeReq_Struct L4116

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4116-L4120)

- `+0` `uint32 client_id;` — ? maybe action ID?
- `+4` `uint32 tribute_id;`
- `+8` `uint32 unknown8;` — seen E3 00 00 00

### SendAA_Struct L5144

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5144-L5186)

- `char name[128];`
- `int16 cost_inc;`
- `uint32 sof_current_level;`
- `uint32 sof_next_id;`
- `uint8 level_inc;`
- `uint32 id;`
- `uint32 unknown004;`
- `uint32 hotkey_sid;`
- `uint32 hotkey_sid2;`
- `uint32 title_sid;`
- `uint32 desc_sid;`
- `uint32 class_type;`
- `uint32 cost;`
- `uint32 seq;`
- `uint32 current_level;` — 1s, MQ2 calls this AARankRequired
- `uint32 prereq_skill;` — is &lt; 0, abs() is category #
- `uint32 prereq_minpoints;` — min points in the prereq
- `uint32 type;`
- `int32 spellid;`
- `uint32 spell_type;`
- `uint32 spell_refresh;`
- `uint16 classes;`
- `uint16 berserker;` — seems to be 1 if its a berserker ability
- `uint32 max_level;`
- `uint32 last_id;`
- `uint32 next_id;`
- `uint32 cost2;`
- `uint32 unknown80[2];`
- `uint32 aa_expansion;`
- `uint32 special_category;`
- `uint32 sof_type;`
- `uint32 sof_cost_inc;`
- `uint32 sof_max_level;`
- `uint32 sof_next_skill;`
- `uint32 clientver;`
- `uint32 account_time_required;`
- `uint32 total_abilities;`
- `AA_Ability abilities[0];`

### ServerSideFilters_Struct L3535

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 4 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3535-L3540)

- `+0` `uint8 clientattackfilters;` — 0) No, 1) All (players) but self, 2) All (players) but group
- `+1` `uint8 npcattackfilters;` — 0) No, 1) Ignore NPC misses (all), 2) Ignore NPC Misses + Attacks (all but self), 3) Ignores NPC Misses + Attacks (all but group)
- `+2` `uint8 clientcastfilters;` — 0) No, 1) Ignore PC Casts (all), 2) Ignore PC Casts (not directed towards self)
- `+3` `uint8 npccastfilters;` — 0) No, 1) Ignore NPC Casts (all), 2) Ignore NPC Casts (not directed towards self)

### ServerZoneEntry_Struct L369

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L369-L372)

Referenced by: [OP_ZoneEntry](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Zone-Entry#op_zoneentry)

- `struct NewSpawn_Struct player;`

### SetDataRate_Struct L2728

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 4 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2728-L2730)

- `+0` `float newdatarate;`

### SetRunMode_Struct L3031

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 4 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3031-L3034)

- `+0` `uint8 mode;`
- `+1` `uint8 unknown[3];`

### SetServerFilter_Struct L2733

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 116 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2733-L2735)

Referenced by: [OP_SetServerFilter](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Zone-Entry#op_setserverfilter)

- `+0` `uint32 filters[29];` — see enum eqFilterType

### SetServerFilterAck_Struct L2738

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2738-L2740)

- `+0` `uint8 blank[8];`

### SetTitle_Struct L4485

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4485-L4488)

- `+0` `uint32 is_suffix;` — guessed: 0 = prefix, 1 = suffix
- `+4` `uint32 title_id;`

### SetTitleReply_Struct L4490

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 40 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4490-L4494)

- `+0` `uint32 is_suffix;` — guessed: 0 = prefix, 1 = suffix
- `+4` `char title[32];`
- `+36` `uint32 entity_id;`
