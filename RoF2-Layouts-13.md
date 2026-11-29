[Protocol home](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Protocol) · [Opcode index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcode-Index) · [Layout index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layout-Index) · [Serialized formats](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Wire-Formats)

## RoF2 patch layouts · SelectTributeReply_Struct to Stun_Struct

Fields are shown in declaration order. Unknown fields retain their source names.

### SelectTributeReply_Struct L3901

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3901-L3905)

- `uint32 client_id;` — echoed from request.
- `uint32 tribute_id;`
- `char desc[0];`

### SelectTributeReq_Struct L3895

Struct · Source-defined layout · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3895-L3899)

- `+0` `uint32 client_id;` — ? maybe action ID?
- `+4` `uint32 tribute_id;`
- `+8` `uint32 unknown8;` — seen E3 00 00 00

### SendAA_Struct L4589

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4589-L4627)

Referenced by: [OP_SendAATable](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Zone-Entry#op_sendaatable)

- `uint32 id;`
- `uint8 unknown004;` — uint32 unknown004; set to 1.
- `int32 hotkey_sid;`
- `int32 hotkey_sid2;`
- `uint32 title_sid;`
- `uint32 desc_sid;`
- `uint32 class_type;`
- `uint32 cost;`
- `uint32 seq;`
- `uint32 current_level;` — 1s, MQ2 calls this AARankRequired
- `uint32 prereq_skill_count;` — mutliple prereqs at least 1, even no prereqs
- `uint32 prereq_skill;` — is &lt; 0, abs() is category #
- `uint32 prereq_minpoints_count;` — mutliple prereqs at least 1, even no prereqs
- `uint32 prereq_minpoints;` — min points in the prereq
- `uint32 type;`
- `int32 spellid;`
- `uint32 unknown057;` — Introduced during HoT - Seen 1 - Maybe account status or enable/disable AA?
- `uint32 spell_type;`
- `uint32 spell_refresh;`
- `uint16 classes;`
- `uint16 berserker;` — seems to be 1 if its a berserker ability
- `uint32 max_level;`
- `uint32 last_id;`
- `uint32 next_id;`
- `uint32 cost2;`
- `uint8 unknown93;`
- `uint8 grant_only;` — VetAAs, progression, etc
- `uint8 unknown95;` — 1 for skill cap increase AAs, Mystical Attuning, and RNG attack inc, doesn't seem to matter though
- `uint32 expendable_charges;` — max charges of the AA
- `uint32 aa_expansion;`
- `uint32 special_category;`
- `uint8 shroud;`
- `uint8 unknown109;`
- `uint8 reset_on_death;` — timer is reset on death
- `uint8 unknown111;`
- `uint32 total_abilities;`
- `AA_Ability abilities[0];`

### SendExpZonein_Struct L1692

Struct · Source-defined layout · 152 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L1692-L1704)

- `+0` `uint16 spawn_id;` — ID of the spawn
- `+2` `uint16 type;` — Values associated with the type
- `+4` `uint32 parameter;` — Type of data sent
- `+8` `uint32 exp;` — Current experience ratio from 0 to 330
- `+12` `uint32 expAA;`
- `+16` `uint8 unknown0016[4];`
- `+20` `char name[64];`
- `+84` `char last_name[64];`
- `+148` `uint32 unknown132;`

### ServerSideFilters_Struct L3381

Struct · Source-defined layout · 4 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3381-L3386)

- `+0` `uint8 clientattackfilters;` — 0) No, 1) All (players) but self, 2) All (players) but group
- `+1` `uint8 npcattackfilters;` — 0) No, 1) Ignore NPC misses (all), 2) Ignore NPC Misses + Attacks (all but self), 3) Ignores NPC Misses + Attacks (all but group)
- `+2` `uint8 clientcastfilters;` — 0) No, 1) Ignore PC Casts (all), 2) Ignore PC Casts (not directed towards self)
- `+3` `uint8 npccastfilters;` — 0) No, 1) Ignore NPC Casts (all), 2) Ignore NPC Casts (not directed towards self)

### ServerZoneEntry_Struct L559

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L559-L562)

- `struct NewSpawn_Struct player;`

### SetDataRate_Struct L2834

Struct · Source-defined layout · 4 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2834-L2836)

- `+0` `float newdatarate;`

### SetRunMode_Struct L3108

Struct · Source-defined layout · 4 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3108-L3111)

- `+0` `uint8 mode;` — 01=run 00=walk
- `+1` `uint8 unknown[3];`

### SetServerFilter_Struct L2839

Struct · Source-defined layout · 140 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2839-L2841)

Referenced by: [OP_SetServerFilter](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Zone-Entry#op_setserverfilter)

- `+0` `uint32 filters[35];` — see enum eqFilterType [31]

### SetServerFilterAck_Struct L2844

Struct · Source-defined layout · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2844-L2846)

- `+0` `uint8 blank[8];`

### SetTitle_Struct L4101

Struct · Source-defined layout · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4101-L4104)

- `+0` `uint32 is_suffix;` — guessed: 0 = prefix, 1 = suffix
- `+4` `uint32 title_id;`

### SetTitleReply_Struct L4106

Struct · Source-defined layout · 40 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4106-L4110)

- `+0` `uint32 is_suffix;` — guessed: 0 = prefix, 1 = suffix
- `+4` `char title[32];`
- `+36` `uint32 entity_id;`

### Shielding_Struct L2978

Struct · Source-defined layout · 4 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2978-L2980)

- `+0` `uint32 target_id;`

### SimpleMessage_Struct L3697

Struct · Source-defined layout · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3697-L3701)

- `+0` `uint32 string_id;`
- `+4` `uint32 color;`
- `+8` `uint32 unknown8;`

### SkillUpdate_Struct L2549

Struct · Source-defined layout · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2549-L2557)

Referenced by: [OP_SkillUpdate](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General#op_skillupdate)

- `+0` `uint32 skillId;`
- `+4` `uint32 value;`
- `+8` `uint8 unknown08;` — Seen 1
- `+9` `uint8 unknown09;` — Seen 80
- `+10` `uint8 unknown10;` — Seen 136
- `+11` `uint8 unknown11;` — Seen 54

### Spawn_Struct L427

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L427-L513)

- `char name[1];` — name[64];
- `uint32 spawnId;`
- `uint8 level;`
- `float bounding_radius;` — used in melee, overrides calc
- `uint8 NPC;` — 0=player,1=npc,2=pc corpse,3=npc corpse
- `Spawn_Struct_Bitfields Bitfields;`
- `uint8 otherData;` — &amp; 4 - has title, &amp; 8 - has suffix, &amp; 1 - it's a chest or untargetable
- `float unknown3;` — seen -1
- `float unknown4;`
- `float size;`
- `uint8 face;`
- `float walkspeed;`
- `float runspeed;`
- `uint32 race;`
- `uint8 showname;` — for body types - was charProperties
- `uint32 bodytype;`
- `uint8 curHp;`
- `uint8 haircolor;`
- `uint8 beardcolor;`
- `uint8 eyecolor1;`
- `uint8 eyecolor2;`
- `uint8 hairstyle;`
- `uint8 beard;`
- `uint32 drakkin_heritage;`
- `uint32 drakkin_tattoo;`
- `uint32 drakkin_details;`
- `uint8 statue;` — was holding
- `uint32 deity;`
- `uint32 guildID;`
- `uint32 guildrank;` — 0=member, 1=officer, 2=leader, -1=not guilded
- `uint8 class_;`
- `uint8 pvp;` — 0 = normal name color, 2 = PVP name color
- `uint8 StandState;` — stand state - 0x64 for normal animation
- `uint8 light;`
- `uint8 flymode;`
- `uint8 equip_chest2;`
- `uint8 unknown9;`
- `uint8 unknown10;`
- `uint8 helm;`
- `char lastName[1];`
- `uint32 aatitle;` — 0=none, 1=general, 2=archtype, 3=class was AARank
- `uint8 unknown12;`
- `uint32 petOwnerId;`
- `uint8 unknown13;`
- `uint32 PlayerState;` — Stance 64 = normal 4 = aggressive 40 = stun/mezzed
- `uint32 unknown15;`
- `uint32 unknown16;`
- `uint32 unknown17;`
- `uint32 unknown18;`
- `uint32 unknown19;`
- `Spawn_Struct_Position Position;`
- `TintProfile equipment_tint;`
- [Spawn_Struct anonymous union at L491](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-13#spawn_struct-anonymous-union-at-l491-l491)
- `char unknown20[8];` — 2 ints, first unknown, 2nd SplineID
- `uint8 IsMercenary;` — If NPC == 1 and this == 1, then the NPC name is Orange.
- `char unknown21[55];`

### Spawn_Struct anonymous union at L491 L491

Union · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L491-L506)

- [Anonymous struct at L493](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-02#anonymous-struct-at-l493-l493) as `equip`
- `Texture_Struct equipment[9];`

### Spawn_Struct_Bitfields L337

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L337-L378)

Referenced by: [OP_ZoneSpawns](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Zone-Entry#op_zonespawns)

- `unsigned gender:2;` — Gender (0=male, 1=female, 2=monster)
- `unsigned ispet:1;` — Guessed based on observing live spawns
- `unsigned afk:1;` — 0=no, 1=afk
- `unsigned anon:2;` — 0=normal, 1=anon, 2=roleplay
- `unsigned gm:1;`
- `unsigned sneak:1;`
- `unsigned lfg:1;`
- `unsigned betabuffed:1;`
- `unsigned invis:12;` — there are 3000 different (non-GM) invis levels
- `unsigned linkdead:1;` — 1 Toggles LD on or off after name. Correct for RoF2
- `unsigned showhelm:1;`
- `unsigned unknown24:1;` — Prefixes name with !
- `unsigned trader:1;`
- `unsigned animationonpop:1;`
- `unsigned targetable:1;`
- `unsigned targetable_with_hotkey:1;`
- `unsigned showname:1;`
- `unsigned idleanimationsoff:1;` — what we called statue?
- `unsigned untargetable:1;` — bClickThrough

### Spawn_Struct_Position L404

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L404-L425)

Referenced by: [OP_ZoneSpawns](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Zone-Entry#op_zonespawns)

- `signed angle:12;` — pitch of camera?
- `signed y:19;`
- `signed padding0001:1;`
- `signed deltaZ:13;` — change in z
- `signed deltaX:13;` — change in x
- `signed padding0008:6;`
- `signed x:19;`
- `signed heading:12;`
- `signed padding0016:1;`
- `signed deltaHeading:10;` — change in heading
- `signed z:19;`
- `signed padding0020:3;`
- `signed animation:10;` — SpeedRun
- `signed deltaY:13;`
- `signed padding0023:9;`

### SpawnAppearance_Struct L748

Struct · Source-defined layout · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L748-L754)

- `+0` `uint16 spawn_id;` — ID of the spawn
- `+2` `uint16 type;` — Values associated with the type
- `+4` `uint32 parameter;` — Type of data sent

### SpawnHPUpdate_Struct L1679

Struct · Source-defined layout · 10 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L1679-L1685)

Referenced by: [OP_EnduranceUpdate](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Expeditions-Mercenaries#op_enduranceupdate), [OP_HPUpdate](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Zone-Entry#op_hpupdate), [OP_ManaUpdate](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Expeditions-Mercenaries#op_manaupdate)

- `+0` `int16 spawn_id;`
- `+2` `uint32 cur_hp;`
- `+6` `int32 max_hp;`

### SpawnHPUpdate_Struct2 L1713

Struct · Source-defined layout · 3 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L1713-L1717)

- `+0` `int16 spawn_id;`
- `+2` `uint8 hp;`

### SpecialMesg_Struct L1378

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L1378-L1386)

- `char header[3];` — 04 04 00 &lt;-- for #emote style msg
- `uint32 msg_type;` — Color of text (see MT_*** below)
- `uint32 target_spawn_id;` — Who is it being said to?
- `char sayer[1];` — Who is the source of the info - Was 1
- `uint8 unknown12[12];`
- `char message[128];` — What is being said? - was 128

### SpellBuff_Struct L756

Struct · Source-defined layout · 88 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L756-L773)

- `+0` `uint8 effect_type;` — 0 = no buff, 2 = buff, 4 = inverse affects of buff
- `+1` `uint8 level;` — Seen 1 for no buff
- `+2` `uint8 unknown002;` — pretty sure padding now
- `+3` `uint8 unknown003;` — MQ2 used to call this "damage shield" -- don't see client referencing it, so maybe server side DS type tracking?
- `+4` `float bard_modifier;`
- `+8` `int32 spellid;`
- `+12` `uint32 duration;`
- `+16` `uint32 player_id;` — caster ID, pretty sure just zone ID
- `+20` `uint32 num_hits;`
- `+24` `float y;` — referenced by SPA 441
- `+28` `float x;` — unsure if all buffs get them
- `+32` `float z;` — as valid data
- `+36` `uint32 unknown036;`
- `+40` `int32 slot_data[12];` — book keeping stuff per slot (counters, rune/vie)

### SpellBuffPacket_Struct L775

Struct · Source-defined layout · 100 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L775-L781)

Referenced by: [OP_BuffDefinition](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General#op_buffdefinition)

- `+0` `uint32 entityid;` — Player id who cast the buff
- `+4` `SpellBuff_Struct buff;`
- `+92` `uint32 slotid;`
- `+96` `uint32 bufffade;`

### sPickPocket_Struct L3423

Struct · Source-defined layout · 84 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3423-L3431)

- `+0` `uint32 to;`
- `+4` `uint32 from;`
- `+8` `uint32 myskill;`
- `+12` `uint32 type;`
- `+16` `uint32 coin;`
- `+20` `char itemname[64];`

### Split_Struct L3937

Struct · Source-defined layout · 16 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3937-L3943)

- `+0` `uint32 platinum;`
- `+4` `uint32 gold;`
- `+8` `uint32 silver;`
- `+12` `uint32 copper;`

### Stamina_Struct L1723

Struct · Source-defined layout · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L1723-L1726)

- `+0` `uint32 food;` — (low more hungry 127-0)
- `+4` `uint32 water;` — (low more thirsty 127-0)

### StartTribute_Struct L3870

Struct · Source-defined layout · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3870-L3874)

- `+0` `uint32 client_id;`
- `+4` `uint32 tribute_master_id;`
- `+8` `uint32 response;`

### Stun_Struct L2790

Struct · Source-defined layout · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2790-L2797)

Referenced by: [OP_Stun](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General-Later#op_stun)

- `+0` `uint32 duration;` — Duration of stun
- `+4` `uint8 unknown004;` — seen 0
- `+5` `uint8 unknown005;` — seen 163
- `+6` `uint8 unknown006;` — seen 67
- `+7` `uint8 unknown007;` — seen 0
