[Protocol home](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Protocol) · [Opcode index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcode-Index) · [Layout index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layout-Index) · [Serialized formats](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Wire-Formats)

## RoF2 patch layouts · MobRename_Struct to PotionBelt_Struct

Fields are shown in declaration order. Unknown fields retain their source names.

### MobRename_Struct L4063

Struct · Source-defined layout · 200 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4063-L4070)

- `+0` `char old_name[64];`
- `+64` `char old_name_again[64];` — not sure what the difference is
- `+128` `char new_name[64];`
- `+192` `uint32 unknown192;` — set to 0
- `+196` `uint32 unknown196;` — set to 1

### moneyOnCorpseStruct L2046

Struct · Source-defined layout · 20 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2046-L2056)

- `+0` `uint8 response;` — 0 = someone else is, 1 = OK, 2 = not at this time
- `+1` `uint8 unknown1;` — = 0x5a
- `+2` `uint8 unknown2;` — = 0x40
- `+3` `uint8 unknown3;`
- `+4` `uint32 platinum;` — Platinum Pieces
- `+8` `uint32 gold;` — Gold Pieces
- `+12` `uint32 silver;` — Silver Pieces
- `+16` `uint32 copper;` — Copper Pieces

### MoneyUpdate_Struct L3668

Struct · Source-defined layout · 16 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3668-L3673)

- `+0` `int32 platinum;`
- `+4` `int32 gold;`
- `+8` `int32 silver;`
- `+12` `int32 copper;`

### MoveCoin_Struct L1864

Struct · Source-defined layout · 20 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L1864-L1871)

- `+0` `int32 from_slot;`
- `+4` `int32 to_slot;`
- `+8` `int32 cointype1;`
- `+12` `int32 cointype2;`
- `+16` `int32 amount;`

### MoveDoor_Struct L3070

Struct · Source-defined layout · 2 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3070-L3073)

- `+0` `uint8 doorid;`
- `+1` `uint8 action;`

### MoveItem_Struct L1822

Struct · Source-defined layout · 28 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L1822-L1828)

Referenced by: [OP_MoveItem](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General#op_moveitem)

- `+0` `InventorySlot_Struct from_slot;`
- `+12` `InventorySlot_Struct to_slot;`
- `+24` `uint32 number_in_stack;`

### MultiMoveItem_Struct L1838

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L1838-L1842)

- `uint32 count;`
- `MultiMoveItemSub_Struct moves[0];`

### MultiMoveItemSub_Struct L1830

Struct · Source-defined layout · 36 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L1830-L1836)

- `+0` `InventorySlot_Struct from_slot;`
- `+12` `InventorySlot_Struct to_slot;`
- `+24` `uint32 number_in_stack;`
- `+28` `uint8 unknown[8];`

### NameApproval L82

Struct · Source-defined layout · 76 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L82-L88)

- `+0` `char name[64];`
- `+64` `uint32 race;`
- `+68` `uint32 class_;`
- `+72` `uint32 deity;`

### NameGeneration_Struct L858

Struct · Source-defined layout · 72 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L858-L864)

- `+0` `uint32 race;`
- `+4` `uint32 gender;`
- `+8` `char name[64];`

### NewBazaarInspect_Struct L3344

Struct · Source-defined layout · 88 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3344-L3352)

Referenced by: [OP_BazaarSearch](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce#op_bazaarsearch)

- `+0` `BazaarWindowStart_Struct Beginning;`
- `+4` `char Name[64];`
- `+68` `uint32 Unknown068;`
- `+72` `int32 SerialNumber;`
- `+76` `uint32 Unknown076;`
- `+80` `uint32 SellerID;`
- `+84` `uint32 Unknown084;`

### NewCombine_Struct L3953

Struct · Source-defined layout · 24 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3953-L3958)

Referenced by: [OP_TradeSkillCombine](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce#op_tradeskillcombine)

- `+0` `InventorySlot_Struct container_slot;`
- `+12` `InventorySlot_Struct guildtribute_slot;` — Slot type is 8? (MapGuildTribute = 8)

### NewSpawn_Struct L534

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L534-L537)

- `struct Spawn_Struct spawn;` — Spawn Information

### NewZone_Struct L566

Struct · Source-defined layout · 948 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L566-L662)

Referenced by: [OP_NewZone](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Zone-Entry#op_newzone)

- `+0` `char char_name[64];` — Character Name
- `+64` `char zone_short_name[128];` — Zone Short Name
- `+192` `char zone_long_name[128];` — Zone Long Name
- `+320` `char zone_desc[5][30];` — mostly just empty strings
- `+470` `uint8 ztype;` — Zone type (usually FF) FogOnOff
- `+471` `uint8 fog_red[4];` — Zone fog (red) ARGBCOLOR
- `+475` `uint8 fog_green[4];` — Zone fog (green) ARGBCOLOR
- `+479` `uint8 fog_blue[4];` — Zone fog (blue) ARGBCOLO
- `+483` `uint8 unknown323;` — padding?
- `+484` `float fog_minclip[4];` — MQ2 has this starting at this offset, must be padding above
- `+500` `float fog_maxclip[4];`
- `+516` `float gravity;`
- `+520` `uint8 time_type;` — OutDoor flag 0 = IndoorDungeon, 1 = OUtdoor, 2 = OutdoorCity, 3 = DungeonCity, 4 = IndoorCity, 5 = OutdoorDungeon
- `+521` `uint8 rain_chance[4];`
- `+525` `uint8 rain_duration[4];`
- `+529` `uint8 snow_chance[4];`
- `+533` `uint8 snow_duration[4];`
- `+537` `uint8 unknown537[32];` — this is removed on live, specialdates and specialcodes probably macro'd out
- `+569` `uint8 ZoneTimeZone;` — MQ2 "in hours from worldserver, can be negative"
- `+570` `uint8 sky;` — Sky Type
- `+571` `uint8 unknown571;` — Padding I think
- `+572` `uint32 WaterMidi;` — Unknown - Seen 4 in Guild Lobby
- `+576` `uint32 DayMidi;` — Unknown - Seen 2 in Guild Lobby
- `+580` `uint32 NightMidi;` — Unknown - Seen 0 in Guild Lobby
- `+584` `float zone_exp_multiplier;` — Experience Multiplier
- `+588` `float safe_y;` — Zone Safe Y
- `+592` `float safe_x;` — Zone Safe X
- `+596` `float safe_z;` — Zone Safe Z
- `+600` `float min_z;` — This isn't safe heading like live -- could be default heading rather than succor heading
- `+604` `float max_z;` — Ceiling
- `+608` `float underworld;` — Underworld, min z (Not Sure?) Floor
- `+612` `float minclip;` — Minimum View Distance
- `+616` `float maxclip;` — Maximum View DIstance
- `+620` `uint32 ForageLow;` — Forage loot table ID?
- `+624` `uint32 ForageMedium;` — Forage loot table ID?
- `+628` `uint32 ForageHigh;` — Forage loot table ID?
- `+632` `uint32 FishingLow;` — Fishing loot table ID?
- `+636` `uint32 FishingMedium;` — Fishing loot table ID?
- `+640` `uint32 FishingHigh;` — Fishing loot table ID?
- `+644` `uint32 sky_lock;` — MQ2 skyrelated
- `+648` `uint32 graveyard_timer;` — minutes until corpse pop to graveyard
- `+652` `uint32 scriptIDHour;` — These are IDs of scripts
- `+656` `uint32 scriptIDMinute;` — These are IDs of scripts
- `+660` `uint32 scriptIDTick;` — These are IDs of scripts
- `+664` `uint32 scriptIDOnPlayerDeath;` — These are IDs of scripts
- `+668` `uint32 scriptIDOnNPCDeath;` — These are IDs of scripts
- `+672` `uint32 scriptIDPlayerEnteringZone;` — These are IDs of scripts
- `+676` `uint32 scriptIDOnZonePop;` — These are IDs of scripts
- `+680` `uint32 scriptIDNPCLoot;` — These are IDs of scripts
- `+684` `uint32 scriptIDAdventureFailed;` — These are IDs of scripts
- `+688` `uint32 CanExploreTasks;`
- `+692` `uint32 UnknownFlag;` — not sure, neither is MQ2!
- `+696` `uint32 scriptIDOnFishing;` — THese are IDs of scripts
- `+700` `uint32 scriptIDOnForage;` — THese are IDs of scripts
- `+704` `char zone_short_name2[32];` — zone file name? excludes instance number which can be in previous version.
- `+736` `char WeatherString[32];`
- `+768` `char SkyString2[32];`
- `+800` `int32 SkyRelated2;` — seen -1 -- maybe some default sky time?
- `+804` `char WeatherString2[32];`
- `+836` `float WeatherChangeTime;` — not sure :P
- `+840` `uint32 Climate;`
- `+844` `int32 NPCAggroMaxDist;` — seen 600
- `+848` `int32 FilterID;` — seen 2008 -- maybe zone guide related?
- `+852` `uint16 zone_id;` — this might just be instance ID got 1736 for time
- `+854` `uint16 zone_instance;`
- `+856` `uint32 scriptNPCReceivedanItem;`
- `+860` `uint32 bCheck;` — padded bool
- `+864` `uint32 scriptIDSomething;`
- `+868` `uint32 underworld_teleport_index;` — &gt; 0 teleports w/ zone point index, invalid succors, -1 affects some collisions
- `+872` `uint32 scriptIDSomething3;`
- `+876` `uint32 suspend_buffs;` — padded bool
- `+880` `uint32 lava_damage;` — lava_damage value
- `+884` `uint32 min_lava_damage;` — min cap after resist calcs
- `+888` `uint8 bDisallowManaStone;` — can't use manastone in this zone
- `+889` `uint8 bNoBind;` — can't bind even if outdoor says we can!
- `+890` `uint8 bNoAttack;` — non-attack zone
- `+891` `uint8 bNoCallOfHero;` — coth line disabled
- `+892` `uint8 bNoFlux;` — gflux no worky
- `+893` `uint8 bNoFear;` — fear spells no worky
- `+894` `uint8 fall_damage;` — 0 = Fall Damage on, 1 = Fall Damage off MQ2 calls bNoEncumber
- `+895` `uint8 unknown895;` — padding
- `+896` `uint32 fast_regen_hp;` — percentage I think?
- `+900` `uint32 fast_regen_mana;` — percentage I think?
- `+904` `uint32 fast_regen_endurance;` — percentage I think?
- `+908` `uint32 can_place_campsite;` — 0 = no, 1 = can place, 2 = place and goto
- `+912` `uint32 can_place_guild_banner;`
- `+916` `float fog_density;` — Most zones have this set to 0.33 Blightfire had 0.16
- `+920` `uint32 b_adjust_gamma;` — padded bool
- `+924` `uint32 time_string_id;` — Seen 0
- `+928` `uint32 b_no_mercenaries;` — padded bool
- `+932` `int32 fishing_related;` — Seen -1 idk
- `+936` `int32 forage_related;` — Seen -1 idk
- `+940` `uint32 b_no_levitate;` — padded bool
- `+944` `float blooming;` — Seen 1.0 in PoK, and 0.25 in Guild Lobby

### NoMercenaryHired_Struct L5365

Struct · Source-defined layout · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L5365-L5370)

- `+0` `int32 MercStatus;` — Seen -1 with no merc hired
- `+4` `uint32 MercCount;` — Seen 0 with no merc hired
- `+8` `uint32 MercID;` — Seen 1 when no merc is hired - ID unique to each type of mercenary

### Object_Struct L2946

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2946-L2961)

- `uint32 object_count;` — Iteration count in the object list
- `char object_name[1];` — Name of object, usually something like IT63_ACTORDEF
- `uint16 zone_id;` — Redudant, but: Zone the object appears in
- `uint16 zone_instance;`
- `uint32 drop_id;` — Unique object id for zone
- `uint32 unknown024;` — 53 9e f9 7e - same for all objects in the zone?
- `float heading;` — heading
- `float x_tilt;` — Tilt entire object on X axis
- `float y_tilt;` — Tilt entire object on Y axis
- `float size;` — Size - default 1
- `float z;` — z coord
- `float x;` — x coord
- `float y;` — y coord
- `int32 object_type;` — Type of object, not directly translated to OP_OpenObject

### OnLevelMessage_Struct L2154

Struct · Source-defined layout · 4310 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2154-L2172)

Referenced by: [OP_OnLevelMessage](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General-Later#op_onlevelmessage)

- `+0` `uint32 Title_Count;`
- `+4` `char Title[128];`
- `+132` `uint32 Text_Count;`
- `+136` `char Text[4096];`
- `+4232` `uint32 ButtonName0_Count;`
- `+4236` `char ButtonName0[25];` — If Buttons = 1, these two are the text for the left and right buttons respectively
- `+4261` `uint32 ButtonName1_Count;`
- `+4265` `char ButtonName1[25];`
- `+4290` `uint8 Buttons;`
- `+4291` `uint8 SoundControls;` — Something to do with audio controls
- `+4292` `uint32 Duration;`
- `+4296` `uint32 PopupID;` — If none zero, a response packet with 00 00 00 00 &lt;PopupID&gt; is returned on clicking the left button
- `+4300` `uint32 NegativeID;` — If none zero, a response packet with 01 00 00 00 &lt;NegativeID&gt; is returned on clicking the right button
- `+4304` `uint32 Unknown4288;`
- `+4308` `uint8 Unknown4276;`
- `+4309` `uint8 Unknown4277;`

### Parcel_Struct L5489

Struct · Source-defined layout · 224 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L5489-L5500)

Referenced by: [OP_ShopSendParcel](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce#op_shopsendparcel)

- `+0` `uint32 npc_id;`
- `+4` `TypelessInventorySlot_Struct inventory_slot;`
- `+12` `uint32 quantity;`
- `+16` `uint32 money_flag;`
- `+20` `char send_to[64];`
- `+84` `char note[128];`
- `+212` `uint32 unknown_212;`
- `+216` `uint32 unknown_216;`
- `+220` `uint32 unknown_220;`

### PetCommand_Struct L1329

Struct · Source-defined layout · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L1329-L1333)

Referenced by: [OP_PetCommands](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General#op_petcommands)

- `+0` `uint32 command;`
- `+4` `uint32 target;`
- `+8` `uint32 unknown08;`

### Petition_Struct L2749

Struct · Source-defined layout · 2220 B ([asserted sizeof](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2774)) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2749-L2769)

Referenced by: [OP_PetitionCheckIn](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Legacy-Login#op_petitioncheckin), [OP_PetitionCheckout](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Legacy-Login#op_petitioncheckout)

- `+0` `uint32 petnumber;`
- `+4` `uint32 urgency;`
- `+8` `char accountid[32];`
- `+40` `char lastgm[32];`
- `+72` `uint32 zone;`
- `+76` `char charname[64];`
- `+140` `uint32 charlevel;`
- `+144` `uint32 charclass;`
- `+148` `uint32 charrace;`
- `+152` `uint32 unknown;`
- `+156` `uint32 checkouts;`
- `+160` `uint32 unavail;`
- `+164` `uint32 senttime;`
- `+168` `uint32 unknown2;`
- `+172` `char petitiontext[1024];`
- `+1196` `char gmtext[1024];`

### PetitionDelete_Struct L2743

Struct · Source-defined layout · 4 B ([asserted sizeof](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2747)) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2743-L2745)

Referenced by: [OP_PetitionDelete](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Legacy-Login#op_petitiondelete)

- `+0` `uint32 petnumber;`

### PetitionUpdate_Struct L2723

Struct · Source-defined layout · 184 B ([asserted sizeof](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2735)) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2723-L2733)

Referenced by: [OP_PetitionUpdate](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Legacy-Login#op_petitionupdate)

- `+0` `uint32 petnumber;` — Petition Number
- `+4` `uint32 color;` — 0x00 = green, 0x01 = yellow, 0x02 = red
- `+8` `uint32 status;`
- `+12` `uint32 senttime;` — ROF2 uses a 32-bit wire timestamp, independent of host time_t.
- `+16` `char accountid[32];`
- `+48` `char gmsenttoo[64];`
- `+112` `int32 quetotal;`
- `+116` `char charname[64];`
- `+180` `uint32 sorttime;` — Client defaults this to senttime when zero.

### PickPocket_Struct L3409

Struct · Source-defined layout · 18 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3409-L3418)

- `+0` `uint32 to;`
- `+4` `uint32 from;`
- `+8` `uint16 myskill;`
- `+10` `uint8 type;` — -1 you are being picked, 0 failed , 1 = plat, 2 = gold, 3 = silver, 4 = copper, 5 = item
- `+11` `uint8 unknown1;` — 0 for response, unknown for input
- `+12` `uint32 coin;`
- `+16` `uint8 lastsix[2];`

### PlayerAA_Struct L4659

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4659-L4661)

- `AA_Array aa_list[MAX_PP_AA_ARRAY];`

### PlayerPositionUpdateClient_Struct L1653

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L1653-L1672)

- `uint16 sequence;` — increments one each packet - Verified
- `uint16 spawn_id;` — Player's spawn id
- `uint16 vehicle_id;` — Player's vehicle spawn id
- `uint8 unknown0004[4];` — ***Placeholder
- `float delta_x;` — Change in x
- `unsigned heading : 12;` — Directional heading
- `unsigned padding0040 : 20;` — ***Placeholder
- `float x_pos;` — x coord (2nd loc value)
- `float delta_z;` — Change in z
- `float z_pos;` — z coord (3rd loc value)
- `float y_pos;` — y coord (1st loc value)
- `unsigned animation : 10;` — ***Placeholder
- `unsigned padding0024 : 22;` — animation
- `float delta_y;` — Change in y
- `signed delta_heading : 10;` — change in heading
- `unsigned padding0041 : 22;` — ***Placeholder

### PlayerPositionUpdateServer_Struct L1625

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L1625-L1645)

- `uint16 spawn_id;`
- `uint16 vehicle_id;`
- `signed padding0004 : 12;`
- `signed y_pos : 19;` — y coord
- `unsigned padding : 1;`
- `signed delta_z : 13;` — change in z
- `signed delta_x : 13;` — change in x
- `signed padding0008 : 6;`
- `signed x_pos : 19;` — x coord
- `unsigned heading : 12;` — heading
- `signed padding0016 : 1;`
- `signed delta_heading : 10;` — change in heading
- `signed z_pos : 19;` — z coord
- `signed padding0020 : 3;`
- `signed animation : 10;` — animation
- `signed delta_y : 13;` — change in y
- `signed padding0024 : 9;`

### PlayerProfile_Struct L1070

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L1070-L1309)

- `uint32 checksum;`
- `uint32 checksum_size;` — Value = ( Packet Size - 9 )
- `uint8 checksum_byte;`
- `uint8 unknown_rof1[3];`
- `uint32 unknown_rof2;`
- `uint8 gender;` — Player Gender - 0 Male, 1 Female
- `uint32 race;` — Player race
- `uint8 class_;` — Player class
- `uint8 level;` — Level of player
- `uint8 level1;` — Level of player (again?)
- `uint32 bind_count;` — Seen 5
- `BindStruct binds[5];` — Bind points (primary is first) 5 fields = 100 bytes
- `uint32 deity;` — deity
- `uint32 unknown_rof3;` — Maybe Drakkin Heritage?
- `uint32 unknown4_count;` — Seen 10
- `uint32 unknown_rof4[10];` — Seen all 0s
- `uint32 equip_count;` — Seen 22
- [PlayerProfile_Struct anonymous union at L1089](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-11#playerprofile_struct-anonymous-union-at-l1089-l1089)
- `uint32 equip2_count;` — Seen 9
- `Texture_Struct equipment2[EQ::textures::materialCount];` — Appears to be Visible slots, but all 0s
- `uint32 tint_count;` — Seen 9
- `TintProfile item_tint;` — RR GG BB 00
- `uint32 tint_count2;` — Seen 9
- `TintProfile item_tint2;` — RR GG BB 00
- `uint8 haircolor;` — Player hair color
- `uint8 beardcolor;` — Player beard color
- `uint32 unknown_rof5;`
- `uint8 eyecolor1;` — Player left eye color
- `uint8 eyecolor2;` — Player right eye color
- `uint8 hairstyle;` — Player hair style
- `uint8 beard;` — Player beard type
- `uint8 face;` — Player face
- `uint32 drakkin_heritage;`
- `uint32 drakkin_tattoo;`
- `uint32 drakkin_details;`
- `uint8 unknown_rof6;`
- `int8 unknown_rof7;` — seen -1
- `uint8 unknown_rof8;`
- `uint8 unknown_rof9;`
- `uint8 unknown_rof10;` — Seen 1 or 0 (on a female?)
- `float height;` — Seen 7.0 (barb), 5.0 (woodelf), 5.5 (halfelf)
- `float unknown_rof11;` — Seen 3.0
- `float unknown_rof12;` — Seen 2.5
- `float unknown_rof13;` — Seen 5.5
- `uint32 primary;` — Seen 10528
- `uint32 secondary;` — Seen 10006
- `uint32 points;` — Unspent Practice points - RELOCATED???
- `uint32 mana;` — Current mana
- `uint32 cur_hp;` — Current HP without +HP equipment
- `uint32 STR;` — Strength - 6e 00 00 00 - 110
- `uint32 STA;` — Stamina - 73 00 00 00 - 115
- `uint32 CHA;` — Charisma - 37 00 00 00 - 55
- `uint32 DEX;` — Dexterity - 50 00 00 00 - 80
- `uint32 INT;` — Intelligence - 3c 00 00 00 - 60
- `uint32 AGI;` — Agility - 5f 00 00 00 - 95
- `uint32 WIS;` — Wisdom - 46 00 00 00 - 70
- `uint32 unknown_rof14[7];` — Probably base resists?
- `uint32 aa_count;` — Seen 300
- `AA_Array aa_array[MAX_PP_AA_ARRAY];` — [300] 3600 bytes - AAs 12 bytes each
- `uint32 skill_count;` — Seen 100
- `uint32 skills[MAX_PP_SKILL];` — [100] 400 bytes - List of skills
- `uint32 InnateSkills_count;` — Seen 25
- `uint32 InnateSkills[MAX_PP_INNATE_SKILL];` — Most are 255 or 0
- `uint32 discipline_count;` — Seen 200
- `Disciplines_Struct disciplines;` — [200] 800 bytes Known disciplines
- `uint32 timestamp_count;` — Seen 20
- `uint32 timestamps[20];` — Unknown Unix Timestamps - maybe recast related?
- `uint32 recast_count;` — Seen 20
- `uint32 recastTimers[MAX_RECAST_TYPES];` — [20] 80 bytes - Timers (UNIX Time of last use)
- `uint32 timestamp2_count;` — Seen 100
- `uint32 timestamps2[100];` — Unknown Unix Timestamps - maybe Skill related?
- `uint32 spell_book_count;` — Seen 720
- `uint32 spell_book[spells::SPELLBOOK_SIZE];` — List of the Spells in spellbook 720 = 90 pages [2880 bytes]
- `uint32 mem_spell_count;` — Seen 16
- `int32 mem_spells[spells::SPELL_GEM_COUNT];` — [16] List of spells memorized - First 12 are set or -1 and last 4 are 0s
- `uint32 unknown16_count;` — Seen 13
- `uint32 unknown_rof16[13];` — Possibly spell or buff related
- `uint8 unknown_rof17;` — Seen 0 or 8
- `uint32 buff_count;` — Seen 42
- `SpellBuff_Struct buffs[BUFF_COUNT];` — [42] 3360 bytes - Buffs currently on the player (42 Max) - (Each Size 80)
- `uint32 platinum;` — Platinum Pieces on player
- `uint32 gold;` — Gold Pieces on player
- `uint32 silver;` — Silver Pieces on player
- `uint32 copper;` — Copper Pieces on player
- `uint32 platinum_cursor;` — Platinum Pieces on cursor
- `uint32 gold_cursor;` — Gold Pieces on cursor
- `uint32 silver_cursor;` — Silver Pieces on cursor
- `uint32 copper_cursor;` — Copper Pieces on cursor
- `uint32 intoxication;` — Alcohol level (in ticks till sober?) - Position Guessed
- `uint32 toxicity;` — Potion Toxicity (15=too toxic, each potion adds 3) - Position Guessed
- `uint32 unknown_rof19;`
- `uint32 thirst_level;` — Drink (ticks till next drink) - Position Guessed
- `uint32 hunger_level;` — Food (ticks till next eat) - Position Guessed
- `uint32 aapoints_spent;` — Number of spent AA points
- `uint32 aapoint_count;` — Seen 5 - Unsure what this is exactly
- `uint32 aapoints_assigned;` — Number of Assigned AA points - Seen 206 (total of the 4 fields below)
- `uint32 aa_spent_general;` — Seen 63
- `uint32 aa_spent_archetype;` — Seen 40
- `uint32 aa_spent_class;` — Seen 103
- `uint32 aa_spent_special;` — Seen 0
- `uint32 aapoints;` — Unspent AA points - Seen 1
- `uint16 unknown_rof20;`
- `uint32 bandolier_count;` — Seen 20
- `Bandolier_Struct bandoliers[profile::BANDOLIERS_SIZE];` — [20] 740 bytes (Variable Name Sizes) - bandolier contents
- `uint32 potionbelt_count;` — Seen 5
- `PotionBelt_Struct potionbelt;` — [5] 45 bytes potion belt - (Variable Name Sizes)
- `int32 unknown_rof21;` — Seen -1
- `int32 hp_total;` — Guessed - Seen 20 on level 1 new mage
- `int32 endurance_total;` — Guessed - Seen 20 on level 1 new mage
- `int32 mana_total;` — Guessed - Only seen on casters so far - Matches above field if caster
- `uint32 unknown_rof22[12];` — Same for all seen PPs - 48 bytes:
- `uint32 unknown_rof23;` — Seen 5, 19, and 20 in examples
- `uint32 unknown_rof24[4];`
- `uint32 unknown_rof25[2];` — Seen random numbers from 0 to 2165037
- `uint32 unknown_rof26;` — Seen 106
- `uint32 name_str_len;` — Seen 64
- `char name[64];` — Name of player - 19960 for Live 1180 difference
- `uint32 last_name_str_len;` — Seen 32
- `char last_name[32];` — Last name of player
- `uint32 birthday;` — character birthday
- `uint32 account_startdate;` — Date the Account was started
- `uint32 lastlogin;` — character last save time
- `uint32 timePlayedMin;` — time character played
- `uint32 timeentitledonaccount;`
- `uint32 expansions;` — Bitmask for expansions ff 7f 00 00 - SoD
- `uint32 language_count;` — Seen 32
- `uint8 languages[MAX_PP_LANGUAGE];` — [32] 32 bytes - List of languages
- `uint16 zone_id;` — see zones.h
- `uint16 zoneInstance;` — Instance id
- `float y;` — Players y position (NOT positive about this switch)
- `float x;` — Players x position
- `float z;` — Players z position
- `float heading;` — Players heading
- `uint32 air_remaining;` — Air supply (seconds)
- `int32 unknown_rof28;` — Seen -1
- `uint8 unknown_rof29[10];`
- `uint32 unknown_rof30;` — Random large number or 0
- `uint32 unknown_rof31;`
- `uint32 unknown32_count;` — Seen 5
- `uint8 unknown_rof32[29];`
- `uint32 unknown33_count;` — Seen 32 for melee/hybrid and 21 for druid, 34 for mage
- `uint32 unknown_rof33[64];` — Struct contains 2 ints, so double 32 count (Variable Sized)
- `int32 unknown_rof34;` — Seen -1
- `int32 unknown_rof35;` — Seen -1
- `uint8 unknown_rof36[18];`
- `uint32 unknown37_count;` — Seen 5
- `int32 unknown_rof37[10];` — Alternates -1 and 0 - Struct contains 2 ints
- `uint32 unknown38_count;` — Seen 10
- `int32 unknown_rof38[20];` — Alternates -1 and 0 - Struct contains 2 ints
- `uint8 unknown_rof39[137];`
- `float unknown_rof40;` — Seen 1.0
- `uint32 unknown_rof41[9];`
- `uint32 unknown_rof42;` — Seen 0 or 1
- `uint32 unknown_string1_count;` — Seen 64
- `char unknown_string1[64];`
- `uint8 unknown_rof43[30];`
- `uint32 unknown_string2_count;` — Seen 64
- `char unknown_string2[64];`
- `uint32 unknown_string3_count;` — Seen 64
- `char unknown_string3[64];`
- `uint32 unknown_rof44;` — Seen 0 or 50
- `uint8 unknown_rof45[663];`
- `uint32 char_id;` — Guessed based on char creation date and values
- `uint8 unknown_rof46;` — Seen 0 or 1
- `uint32 unknown_rof47;` — Seen 6
- `uint32 unknown_rof48[13];` — Seen all 0s or some mix of ints and float?
- `uint32 unknown_rof49;` — Seen 64
- `uint8 unknown_rof50[256];` — Seen mostly 0s, but one example had a 2 in the middle
- `uint32 unknown_rof51;` — Seen 100 or 0
- `uint8 unknown_rof52[82];`
- `uint32 unknown_rof53;` — Seen 50
- `uint8 unknown_rof54[1325];` — Unknown Section
- `uint8 groupAutoconsent;` — 0=off, 1=on
- `uint8 raidAutoconsent;` — 0=off, 1=on
- `uint8 guildAutoconsent;` — 0=off, 1=on
- `uint8 unknown_rof55;` — Seen 1
- `uint32 level3;` — SoF looks at the level here to determine how many leadership AA you can bank.
- `uint32 showhelm;` — 0=no, 1=yes
- `uint32 RestTimer;`
- `uint8 unknown_rof56;`
- `uint32 unknown_rof57;` — Seen 49
- `uint8 unknown_rof58[1045];` — Seen all 0s

### PlayerProfile_Struct anonymous union at L1089 L1089

Union · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L1089-L1118)

- [Anonymous struct at L1091](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-02#anonymous-struct-at-l1091-l1091) as `equip`
- `Texture_Struct equipment[22];` — Total Slots

### PlayMP3_Struct L4072

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4072-L4074)

- `char filename[0];`

### PotionBelt_Struct L987

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L987-L990)

- `PotionBeltItem_Struct Items[profile::POTION_BELT_SIZE];`
