[Protocol home](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Protocol) · [Opcode index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcode-Index) · [Layout index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layout-Index) · [Serialized formats](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Wire-Formats)

## Shared packet types · SharedTaskAccept_Struct to TaskActivityComplete_Struct

Fields are shown in declaration order. Unknown fields retain their source names.

### SharedTaskAccept_Struct L4548

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 20 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4548-L4554)

- `+0` `int32_t unknown00;`
- `+4` `int32_t unknown04;`
- `+8` `uint32_t npc_entity_id;` — npc task giver entity id (sent in selection window)
- `+12` `uint32_t task_id;`
- `+16` `float reward_multiplier;` — added after titanium (sent in selection window)

### SharedTaskAddPlayer_Struct L4516

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 72 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4516-L4520)

- `+0` `int32 field1;`
- `+4` `int32 field2;`
- `+8` `char player_name[64];`

### SharedTaskInvite_Struct L4534

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 136 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4534-L4539)

- `+0` `int32_t unknown00;` — probably the unique character id sent in some packets
- `+4` `int32_t invite_id;` — invite id sent back in response
- `+8` `char task_name[64];`
- `+72` `char inviter_name[64];`

### SharedTaskInviteResponse_Struct L4541

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4541-L4546)

- `+0` `int32_t unknown00;`
- `+4` `int32_t invite_id;` — same id sent in the invite, probably for server verification
- `+8` `int8_t accepted;` — 0: declined 1: accepted
- `+9` `int8_t padding[3];` — padding garbage probably

### SharedTaskMakeLeader_Struct L4522

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 72 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4522-L4526)

- `+0` `int32 field1;`
- `+4` `int32 field2;`
- `+8` `char player_name[64];`

### SharedTaskMemberList_Struct L4496

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4496-L4508)

- `uint32 gopher_id;`
- `uint32 unknown04;`
- `uint32 member_count;` — 1 less than the number of members
- `char member_name[1];` — null terminated string
- `uint32 monster_mission;` — class chosen
- `uint8 task_leader;` — boolean flag

### SharedTaskQuit_Struct L4510

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4510-L4514)

- `+0` `int32 field1;`
- `+4` `int32 field2;`
- `+8` `int32 field3;`

### SharedTaskRemovePlayer_Struct L4528

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 72 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4528-L4532)

- `+0` `int32 field1;`
- `+4` `int32 field2;`
- `+8` `char player_name[64];`

### Shielding_Struct L2878

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 4 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2878-L2880)

- `+0` `uint32 target_id;`

### SimpleMessage_Struct L3851

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3851-L3855)

- `+0` `uint32 string_id;`
- `+4` `uint32 color;`
- `+8` `uint32 unknown8;` — 1 means from world server

### SkillUpdate_Struct L2482

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2482-L2486)

Referenced by: [OP_SkillUpdate](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General#op_skillupdate)

- `+0` `uint32 skillId;`
- `+4` `uint32 value;`

### Spawn_Struct L223

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L223-L342)

Referenced by: [OP_ZoneSpawns](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Zone-Entry#op_zonespawns)

- `uint8 unknown0000;`
- `uint8 gm;` — 0=no, 1=gm
- `uint8 unknown0003;`
- `uint8 aaitle;` — 0=none, 1=general, 2=archtype, 3=class
- `uint8 unknown0004;`
- `uint8 anon;` — 0=normal, 1=anon, 2=roleplay
- `uint8 face;` — Face id for players
- `char name[64];` — Player's Name
- `uint16 deity;` — Player's Deity
- `uint16 unknown0073;`
- `float size;` — Model size
- `uint32 unknown0079;`
- `uint8 NPC;` — 0=player,1=npc,2=pc corpse,3=npc corpse,a
- `uint8 invis;` — Invis (0=not, 1=invis)
- `uint8 haircolor;` — Hair color
- `uint8 curHp;` — Current hp %%% wrong
- `uint8 max_hp;` — (name prolly wrong)takes on the value 100 for players, 100 or 110 for NPCs and 120 for PC corpses...
- `uint8 findable;` — 0=can't be found, 1=can be found
- `uint8 unknown0089[5];`
- `signed deltaHeading:10;` — change in heading
- `signed x:19;` — x coord
- `signed padding0054:3;` — ***Placeholder
- `signed y:19;` — y coord
- `signed animation:10;` — animation
- `signed padding0058:3;` — ***Placeholder
- `signed z:19;` — z coord
- `signed deltaY:13;` — change in y
- `signed deltaX:13;` — change in x
- `unsigned heading:12;` — heading
- `signed padding0066:7;` — ***Placeholder
- `signed deltaZ:13;` — change in z
- `signed padding0070:19;` — ***Placeholder
- `uint8 eyecolor1;` — Player's left eye color
- `uint8 unknown0115[11];` — Was [24]
- `uint8 StandState;` — stand state for SoF+ 0x64 for normal animation
- `uint32 drakkin_heritage;` — Added for SoF
- `uint32 drakkin_tattoo;` — Added for SoF
- `uint32 drakkin_details;` — Added for SoF
- `uint8 showhelm;` — 0=no, 1=yes
- `uint8 unknown0140[4];`
- `uint8 is_npc;` — 0=no, 1=yes
- `uint8 hairstyle;` — Hair style
- `uint8 beard;` — Beard style (not totally, sure but maybe!)
- `uint8 unknown0147[4];`
- `uint8 level;` — Spawn Level
- `uint32 PlayerState;` — Controls animation stuff
- `uint8 beardcolor;` — Beard color
- `char suffix[32];` — Player's suffix (of Veeshan, etc.)
- `uint32 petOwnerId;` — If this is a pet, the spawn id of owner
- `uint8 guildrank;` — 0=normal, 1=officer, 2=leader
- `uint8 unknown0194[3];`
- `EQ::TextureProfile equipment;`
- `float runspeed;` — Speed when running
- `uint8 afk;` — 0=no, 1=afk
- `uint32 guildID;` — Current guild
- `char title[32];` — Title
- `uint8 unknown0274;` — non-zero prefixes name with '!'
- `uint8 set_to_0xFF[8];` — ***Placeholder (all ff)
- `uint8 helm;` — Helm texture
- `uint32 race;` — Spawn race
- `uint32 unknown0288;`
- `char lastName[32];` — Player's Lastname
- `float walkspeed;` — Speed when walking
- `uint8 unknown0328;`
- `uint8 is_pet;` — 0=no, 1=yes
- `uint8 light;` — Spawn's lightsource %%% wrong
- `uint8 class_;` — Player's class
- `uint8 eyecolor2;` — Left eye color
- `uint8 flymode;`
- `uint8 gender;` — Gender (0=male, 1=female)
- `uint8 bodytype;` — Bodytype
- `uint8 unknown0336[3];`
- [Spawn_Struct anonymous union at L297](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-14#spawn_struct-anonymous-union-at-l297-l297)
- `uint32 spawnId;` — Spawn Id
- `float bounding_radius;` — used in melee, overrides calc
- `uint8 IsMercenary;`
- `EQ::TintProfile equipment_tint;`
- `uint8 lfg;` — 0=off, 1=lfg on
- `bool DestructibleObject;` — Only used to flag as a destrible object
- `char DestructibleModel[64];` — Model of the Destructible Object - Required - Seen "DEST_TNT_G"
- `char DestructibleName2[64];` — Secondary name - Not Required - Seen "a_tent"
- `char DestructibleString[64];` — Unknown - Not Required - Seen "ZoneActor_01186"
- `uint32 DestructibleAppearance;` — Damage Appearance
- `uint32 DestructibleUnk1;`
- `uint32 DestructibleID1;`
- `uint32 DestructibleID2;`
- `uint32 DestructibleID3;`
- `uint32 DestructibleID4;`
- `uint32 DestructibleUnk2;`
- `uint32 DestructibleUnk3;`
- `uint32 DestructibleUnk4;`
- `uint32 DestructibleUnk5;`
- `uint32 DestructibleUnk6;`
- `uint32 DestructibleUnk7;`
- `uint8 DestructibleUnk8;`
- `uint32 DestructibleUnk9;`
- `bool targetable_with_hotkey;`
- `bool show_name;`
- `bool guild_show;`
- `bool trader;`
- `bool buyer;`
- `bool untargetable;`
- `uint32 npc_tint_id;`
- `char housing_item_guid[17];`
- `uint32 housing_estate_id;`
- `uint32 housing_item_id;`
- `EqGuid CharacterGuid;`

### Spawn_Struct anonymous union at L297 L297

Union · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 1 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L297-L303)

- `uint8 equip_chest2;` — Second place in packet for chest texture (usually 0xFF in live packets)
- `uint8 mount_color;` — drogmor: 0=white, 1=black, 2=green, 3=red

### SpawnAppearance_Struct L536

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L536-L542)

Referenced by: [OP_SpawnAppearance](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Zone-Entry#op_spawnappearance)

- `+0` `uint16 spawn_id;` — ID of the spawn
- `+2` `uint16 type;` — Values associated with the type
- `+4` `uint32 parameter;` — Type of data sent

### SpawnHPUpdate_Struct L1471

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 10 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L1471-L1477)

Referenced by: [OP_HPUpdate](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Zone-Entry#op_hpupdate)

- `+0` `uint32 cur_hp;` — Id of spawn to update
- `+4` `int32 max_hp;` — Maximum hp of spawn
- `+8` `int16 spawn_id;` — Current hp of spawn

### SpawnHPUpdate_Struct2 L1495

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 3 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L1495-L1500)

- `+0` `int16 spawn_id;`
- `+2` `uint8 hp;` — HP Percentage

### SpawnPositionUpdate_Struct L1458

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L1458-L1464)

- `uint16 spawn_id;`
- `uint64 y_pos:19, z_pos:19, x_pos:19, padding002:7;`
- `unsigned heading:12;`
- `signed padding010:4;`

### spawnShroudOther L5290

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5290-L5295)

- `uint32 spawnId;` — Spawn Id of the shrouded player
- `Spawn_Struct spawn;` — Updated spawn struct for the player

### spawnShroudSelf L5338

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Inactive example · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L5338-L5346)

- `uint32 spawnId;` — Spawn Id of you
- `Spawn_Struct spawn;` — Updated spawnStruct for you
- `playerProfileStruct profile;` — Character profile for shrouded char
- `uint8 items;` — Items on the player

### SpecialMesg_Struct L1231

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L1231-L1239)

- `char header[3];` — 04 04 00 &lt;-- for #emote style msg
- `uint32 msg_type;` — Color of text (see MT_*** below)
- `uint32 target_spawn_id;` — Who is it being said to?
- `char sayer[1];` — Who is the source of the info
- `uint8 unknown12[12];`
- `char message[1];` — What is being said?

### SpecialMesgHeader_Struct L1241

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 11 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L1241-L1253)

- `+0` `char SpeakMode;` — 2 shouts, 4 %1 %2, 3 %2, 5 tells group, 0 copy, default says
- `+1` `char JournalMode;` — 1 and 2 go to journal
- `+2` `char language;`
- `+3` `uint32 msg_type;` — Color of text (see MT_*** below)
- `+7` `uint32 target_spawn_id;` — Who is it being said to?

### SpellBuff_Struct L546

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 36 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L546-L562)

- `+0` `uint8 effect_type;` — 0 = no buff, 2 = buff, 4 = inverse affects of buff
- `+1` `uint8 level;`
- `+2` `uint8 bard_modifier;`
- `+3` `uint8 unknown003;`
- `+4` `int32 spellid;`
- `+8` `int32 duration;`
- `+12` `uint32 counters;` — single book keeping value (counters, rune/vie)
- `+16` `uint32 player_id;` — caster ID, pretty sure just zone ID
- `+20` `uint32 num_hits;`
- `+24` `float y;` — referenced by SPA 441
- `+28` `float x;` — unsure if all buffs get them
- `+32` `float z;` — as valid data

### SpellBuffPacket_Struct L564

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 48 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L564-L570)

Referenced by: [OP_BuffDefinition](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General#op_buffdefinition)

- `+0` `uint32 entityid;`
- `+4` `SpellBuff_Struct buff;`
- `+40` `uint32 slotid;`
- `+44` `uint32 bufffade;`

### SpellEffect_Struct L514

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 28 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L514-L526)

- `+0` `uint32 EffectID;`
- `+4` `uint32 EntityID;`
- `+8` `uint32 EntityID2;` — EntityID again
- `+12` `uint32 Duration;` — In Milliseconds
- `+16` `uint32 FinishDelay;` — In Milliseconds - delay for final part of spell effect
- `+20` `uint32 Unknown020;` — Seen 3000
- `+24` `uint8 Unknown024;` — Seen 1 for SoD
- `+25` `uint8 Unknown025;` — Seen 1 for Live
- `+26` `uint16 Unknown026;` — Seen 1157 and 1177 - varies per char

### sPickPocket_Struct L3598

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 84 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3598-L3606)

- `+0` `uint32 to;`
- `+4` `uint32 from;`
- `+8` `uint32 myskill;`
- `+12` `uint32 type;`
- `+16` `uint32 coin;`
- `+20` `char itemname[64];`

### Split_Struct L4288

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 16 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4288-L4294)

- `+0` `uint32 platinum;`
- `+4` `uint32 gold;`
- `+8` `uint32 silver;`
- `+12` `uint32 copper;`

### Stamina_Struct L1528

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L1528-L1531)

Referenced by: [OP_Stamina](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Zone-Entry#op_stamina)

- `+0` `uint32 food;` — (low more hungry 127-0)
- `+4` `uint32 water;` — (low more thirsty 127-0)

### StartTribute_Struct L4097

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4097-L4101)

- `+0` `uint32 client_id;`
- `+4` `uint32 tribute_master_id;`
- `+8` `uint32 response;`

### Stun_Struct L2684

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 4 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2684-L2686)

Referenced by: [OP_Stun](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General-Later#op_stun)

- `+0` `uint32 duration;` — Duration of stun

### Surname_Struct L1725

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 100 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L1725-L1731)

- `+0` `char name[64];`
- `+64` `uint32 unknown0064;`
- `+68` `char lastname[32];`

### SuspendedMinion_Struct L881

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L881-L890)

- `int16 SpellID;`
- `uint32 HP;`
- `uint32 Mana;`
- `SpellBuff_Struct Buffs[BUFF_COUNT];`
- `EQ::TextureMaterialProfile Items;`
- `char Name[64];`

### SuspendMercenary_Struct L6266

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 1 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L6266-L6269)

- `+0` `uint8 SuspendMerc;` — Seen 30 (48) for suspending or unsuspending

### SuspendMercenaryResponse_Struct L6279

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 4 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L6279-L6282)

- `+0` `uint32 SuspendTime;` — Unix Timestamp - Seen a9 11 78 4f

### SwapSpell_Struct L485

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L485-L491)

- `+0` `uint32 from_slot;`
- `+4` `uint32 to_slot;`

### SwitchMercenary_Struct L6272

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 4 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L6272-L6275)

- `+0` `uint32 MercIndex;` — 0-based UI index into owned merc list

### TargetReject_Struct L1175

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L1175-L1177)

Referenced by: [OP_TargetReject](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Legacy-Login#op_targetreject)

- `+0` `uint8 unknown00[12];`

### TaskActivity_Struct L4578

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Inactive example · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4578-L4598)

- `uint32 activity_count;` — not right
- `uint32 id3;`
- `uint32 taskid;`
- `uint32 activity_id;`
- `uint32 unknown016;`
- `uint32 activity_type;`
- `uint32 unknown024;`
- `uint32 unknown28;`
- `char mob_name[1];` — variable length, 0 terminated
- `char item_name[1];` — variable length, 0 terminated
- `uint32 goal_count;`
- `uint32 unknown38;` — 0xFFFFFFFF
- `uint32 unknown42;` — 0xFFFFFFFF
- `uint32 unknown46;` — saw 0x151,0x156
- `uint32 unknown50;` — saw 0x404,0
- `char activity_name[1];` — variable length, 0 terminated... commonly empty
- `uint32 done_count;`
- `uint32 unknown59;` — =1 except on unknown and terminal activities?

### TaskActivityComplete_Struct L4769

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 24 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L4769-L4776)

- `+0` `uint32 TaskIndex;`
- `+4` `uint32 TaskType;` — task, shared task, quest
- `+8` `uint32 TaskID;` — must match
- `+12` `uint32 ActivityID;`
- `+16` `uint32 task_completed;` — Broadcasts "Task '%1' Completed" it not 0 and "Task '%1' Failed." if 0
- `+20` `uint32 stage_complete;` — Broadcasts "Task Stage Completed"
