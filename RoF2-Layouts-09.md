[Protocol home](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Protocol) · [Opcode index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcode-Index) · [Layout index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layout-Index) · [Serialized formats](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Wire-Formats)

## RoF2 patch layouts · ItemProperties_Struct to Membership_Struct

Fields are shown in declaration order. Unknown fields retain their source names.

### ItemProperties_Struct L1806

Struct · Source-defined layout · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L1806-L1812)

- `+0` `uint8 unknown01[4];`
- `+4` `uint8 charges;`
- `+5` `uint8 unknown02[3];`

### ItemProperties_Struct_Old L1797

Struct · Source-defined layout · 16 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L1797-L1803)

- `+0` `uint8 unknown01[2];`
- `+2` `uint8 charges;`
- `+3` `uint8 unknown02[13];`

### ItemQuaternaryBodyStruct L4998

Struct · Source-defined layout · 171 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4998-L5060)

- `+0` `uint32 scriptfileid;`
- `+4` `uint8 quest_item;`
- `+5` `uint32 Power;` — Enables "Power" percentage field used by Power Sources
- `+9` `uint32 Purity;`
- `+13` `uint8 unknown16;`
- `+14` `uint32 BackstabDmg;`
- `+18` `uint32 DSMitigation;`
- `+22` `int32 HeroicStr;`
- `+26` `int32 HeroicInt;`
- `+30` `int32 HeroicWis;`
- `+34` `int32 HeroicAgi;`
- `+38` `int32 HeroicDex;`
- `+42` `int32 HeroicSta;`
- `+46` `int32 HeroicCha;`
- `+50` `int32 HeroicMR;`
- `+54` `int32 HeroicFR;`
- `+58` `int32 HeroicCR;`
- `+62` `int32 HeroicDR;`
- `+66` `int32 HeroicPR;`
- `+70` `int32 HeroicSVCorrup;`
- `+74` `int32 HealAmt;`
- `+78` `int32 SpellDmg;`
- `+82` `int32 Clairvoyance;`
- `+86` `int32 SubType;`
- `+90` `uint8 evolve_string;` — Some String, but being evolution related is just a guess
- `+91` `uint8 unknown19;`
- `+92` `uint16 unknown20;`
- `+94` `uint8 unknown21;`
- `+95` `uint8 Heirloom;` — Heirloom Flag
- `+96` `uint8 Placeable;` — Placeable Flag
- `+97` `uint8 unknown22b;`
- `+98` `uint8 unknown22c;`
- `+99` `uint8 unknown22d;`
- `+100` `uint32 unknown23;`
- `+104` `uint32 unknown24;`
- `+108` `uint32 unknown25;`
- `+112` `float unknown26;`
- `+116` `float unknown27;`
- `+120` `uint32 unknown_RoF_6;` — 0 New to March 21 2012 client
- `+124` `uint32 unknown28;` — 0xffffffff
- `+128` `uint16 unknown29;`
- `+130` `uint32 unknown30;` — 0xffffffff
- `+134` `uint16 unknown31;`
- `+136` `uint32 unknown32;`
- `+140` `float unknown33;`
- `+144` `uint32 unknown34;`
- `+148` `uint32 unknown35;`
- `+152` `uint32 unknown36;`
- `+156` `uint32 unknown37;`
- `+160` `uint8 NoZone;` — No Zone Flag - Item will disappear upon zoning?
- `+161` `uint8 unknown_RoF_7b;` — Maybe Uint32 ?
- `+162` `uint8 unknown_RoF_7c;`
- `+163` `uint8 unknown_RoF_7d;`
- `+164` `uint8 unknown_RoF_8a;`
- `+165` `uint8 NoGround;` — No Ground Flag - Item cannot be dropped on the ground?
- `+166` `uint8 unknown_RoF_8c;`
- `+167` `uint8 unknown_RoF_8d;`
- `+168` `uint8 unknown37a;` — New to RoF2 - Probably variable length string
- `+169` `uint8 unknown38;`
- `+170` `uint8 unknown39;`

### ItemSecondaryBodyStruct L4893

Struct · Source-defined layout · 74 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4893-L4917)

- `+0` `uint32 augtype;`
- `+4` `int32 augrestrict2;` — New to December 10th 2012 client - Hidden Aug Restriction
- `+8` `uint32 augrestrict;`
- `+12` `AugSlotStruct augslots[6];`
- `+48` `uint32 ldonpoint_type;`
- `+52` `uint32 ldontheme;`
- `+56` `uint32 ldonprice;`
- `+60` `uint32 ldonsellbackrate;`
- `+64` `uint32 ldonsold;`
- `+68` `uint8 bagtype;`
- `+69` `uint8 bagslots;`
- `+70` `uint8 bagsize;`
- `+71` `uint8 wreduction;`
- `+72` `uint8 book;`
- `+73` `uint8 booktype;`

### ItemSerializationHeader L4754

Struct · Source-defined layout · 77 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4754-L4775)

- `+0` `char unknown000[17];` — New for HoT. Looks like a string.
- `+17` `uint32 stacksize;`
- `+21` `uint32 unknown004;`
- `+25` `uint8 slot_type;` — 0 = normal, 1 = bank, 2 = shared bank, 9 = merchant, 20 = ?
- `+26` `uint16 main_slot;`
- `+28` `uint16 sub_slot;`
- `+30` `uint16 aug_slot;` — 0xffff
- `+32` `uint32 price;`
- `+36` `uint32 merchant_slot;` — 1 if not a merchant item
- `+40` `uint32 scaled_value;`
- `+44` `uint32 instance_id;` — unique instance id if not merchant item, else is merchant slot
- `+48` `uint32 parcel_item_id;`
- `+52` `uint32 last_cast_time;` — Unix Time from PP of last cast for this recast type if recast delay &gt; 0
- `+56` `uint32 charges;` — Total Charges an item has (-1 for unlimited)
- `+60` `uint32 inst_nodrop;` — 1 if the item is no drop (attuned items)
- `+64` `uint32 unknown044;`
- `+68` `uint32 unknown048;`
- `+72` `uint32 unknown052;`
- `+76` `uint8 isEvolving;`

### ItemSerializationHeaderFinish L4786

Struct · Source-defined layout · 26 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4786-L4796)

- `+0` `uint32 ornamentIcon;`
- `+4` `int32 unknowna1;` — 0xffffffff
- `+8` `uint32 ornamentHeroModel;`
- `+12` `int32 unknown063;`
- `+16` `uint8 Copied;` — Copied Flag - Possibly for items copied during server transfer?
- `+17` `uint32 unknowna4;` — Per-instance RealEstateID; 0xffffffff when unbound (reader 0x555703).
- `+21` `int32 unknowna5;`
- `+25` `uint8 ItemClass;` — 0, 1, or 2

### ItemTertiaryBodyStruct L4919

Struct · Source-defined layout · 76 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4919-L4951)

- `+0` `int32 loregroup;`
- `+4` `uint8 artifact;`
- `+5` `uint8 summonedflag;`
- `+6` `uint32 favor;`
- `+10` `uint8 fvnodrop;`
- `+11` `int32 dotshield;`
- `+15` `int32 atk;`
- `+19` `int32 haste;`
- `+23` `int32 damage_shield;`
- `+27` `uint32 guildfavor;`
- `+31` `uint32 augdistil;`
- `+35` `int32 unknown3;` — 0xffffffff
- `+39` `uint32 unknown4;`
- `+43` `uint8 no_pet;`
- `+44` `uint8 unknown5;`
- `+45` `uint8 potion_belt_enabled;`
- `+46` `uint32 potion_belt_slots;`
- `+50` `uint32 stacksize;`
- `+54` `uint8 no_transfer;`
- `+55` `uint16 expendablearrow;`
- `+57` `uint32 unknown8;`
- `+61` `uint32 unknown9;`
- `+65` `uint32 unknown10;`
- `+69` `uint32 unknown11;`
- `+73` `uint8 unknown12;`
- `+74` `uint8 unknown13;`
- `+75` `uint8 unknown14;`

### ItemVerifyReply_Struct L4738

Struct · Source-defined layout · 20 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4738-L4744)

Referenced by: [OP_ItemVerifyReply](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce#op_itemverifyreply)

- `+0` `InventorySlot_Struct inventory_slot;`
- `+12` `uint32 spell;` — Spell ID to cast if different than item effect
- `+16` `uint32 target;` — Target Entity ID

### ItemVerifyRequest_Struct L4731

Struct · Source-defined layout · 16 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4731-L4736)

Referenced by: [OP_ItemVerifyRequest](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce#op_itemverifyrequest)

- `+0` `InventorySlot_Struct inventory_slot;`
- `+12` `uint32 target;` — Target Entity ID

### ItemViewRequest_Struct L3395

Struct · Source-defined layout · 52 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3395-L3404)

Referenced by: [OP_ItemLinkClick](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General#op_itemlinkclick)

- `+0` `uint32 item_id;`
- `+4` `uint32 augments[6];`
- `+28` `uint32 link_hash;`
- `+32` `uint32 unknown028;` — seems to always be 4 on SoF client
- `+36` `char unknown032[12];` — probably includes loregroup &amp; evolving info. see Client::MakeItemLink() in zone/inventory.cpp:469
- `+48` `uint16 icon;`
- `+50` `char unknown046[2];`

### KickPlayers_Struct L5257

Struct · Source-defined layout · 72 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L5257-L5264)

- `+0` `char char_name[64];`
- `+64` `uint32 unknown064;` — always 0
- `+68` `uint8 kick_expedition;` — true if /kickplayers exp
- `+69` `uint8 kick_task;` — true if /kickplayers task
- `+70` `uint8 padding[2];`

### LeadershipAA_Struct L1045

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L1045-L1053)

- [LeadershipAA_Struct anonymous union at L1046](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-09#leadershipaa_struct-anonymous-union-at-l1046-l1046)

### LeadershipAA_Struct anonymous union at L1046 L1046

Union · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L1046-L1052)

- [Anonymous struct at L1047](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-02#anonymous-struct-at-l1047-l1047)
- `uint32 ranks[MAX_LEADERSHIP_AA_ARRAY];`

### LeadershipExpUpdate_Struct L4360

Struct · Source-defined layout · 28 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4360-L4366)

Referenced by: [OP_LeadershipExpUpdate](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General-Later#op_leadershipexpupdate)

- `+0` `double group_leadership_exp;`
- `+8` `uint32 group_leadership_points;`
- `+12` `uint32 Unknown12;`
- `+16` `double raid_leadership_exp;`
- `+24` `uint32 raid_leadership_points;`

### leadExpUpdateStruct L4380

Struct · Source-defined layout · 32 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4380-L4389)

- `+0` `uint32 unknown0000;` — All zeroes?
- `+4` `uint32 group_leadership_exp;` — Group leadership exp value
- `+8` `uint32 group_leadership_points;` — Unspent group points
- `+12` `uint32 unknown0012;` — Type?
- `+16` `uint32 unknown0016;` — All zeroes?
- `+20` `uint32 raid_leadership_exp;` — Raid leadership exp value
- `+24` `uint32 raid_leadership_points;` — Unspent raid points
- `+28` `uint32 unknown0028;`

### LevelAppearance_Struct L4007

Struct · Source-defined layout · 64 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4007-L4025)

- `+0` `uint32 spawn_id;`
- `+4` `uint32 parm1;`
- `+8` `uint32 value1a;`
- `+12` `uint32 value1b;`
- `+16` `uint32 parm2;`
- `+20` `uint32 value2a;`
- `+24` `uint32 value2b;`
- `+28` `uint32 parm3;`
- `+32` `uint32 value3a;`
- `+36` `uint32 value3b;`
- `+40` `uint32 parm4;`
- `+44` `uint32 value4a;`
- `+48` `uint32 value4b;`
- `+52` `uint32 parm5;`
- `+56` `uint32 value5a;`
- `+60` `uint32 value5b;`

### LevelUpdate_Struct L1732

Struct · Source-defined layout · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L1732-L1737)

- `+0` `uint32 level;` — New level
- `+4` `uint32 level_old;` — Old level
- `+8` `uint32 exp;` — Current Experience

### LFG_Appearance_Struct L2226

Struct · Source-defined layout · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2226-L2232)

- `+0` `uint32 spawn_id;` — ID of the client
- `+4` `uint8 lfg;` — 1=LFG, 0=Not LFG
- `+5` `char unknown0005[3];`

### LFG_Struct L2665

Struct · Source-defined layout · 80 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2665-L2671)

- `+0` `uint32 unknown000;`
- `+4` `uint32 value;` — 0x00 = off 0x01 = on
- `+8` `uint32 unknown008;`
- `+12` `uint32 unknown012;`
- `+16` `char name[64];`

### LoadSpellSet_Struct L4695

Struct · Source-defined layout · 16 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4695-L4698)

Referenced by: [OP_LoadSpellSet](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General-Later#op_loadspellset)

- `+0` `uint8 spell[12];` — 0xFFFFFFFF if no action, slot number if to unmem starting at 0
- `+12` `uint32 unknown;` — Seen 12 - Maybe a gem count?

### LoginInfo_Struct L38

Struct · Source-defined layout · 464 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L38-L44)

- `+0` `char login_info[64];`
- `+64` `uint8 unknown064[124];`
- `+188` `uint8 zoning;` — 01 if zoning, 00 if not
- `+189` `uint8 unknown189[275];`

### LogServer_Struct L3434

Struct · Source-defined layout · 560 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3434-L3460)

Referenced by: [OP_LogServer](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-World#op_logserver)

- `+0` `uint32 unknown000;`
- `+4` `uint8 enable_pvp;`
- `+5` `uint8 unknown005;`
- `+6` `uint8 unknown006;`
- `+7` `uint8 unknown007;`
- `+8` `uint8 enable_FV;`
- `+9` `uint8 unknown009;`
- `+10` `uint8 unknown010;`
- `+11` `uint8 unknown011;`
- `+12` `uint32 unknown012;` — htonl(1) on live
- `+16` `uint32 unknown016;` — htonl(1) on live
- `+20` `uint8 unknown020[12];`
- `+32` `uint32 unknown032;`
- `+36` `char worldshortname[32];`
- `+68` `uint8 unknown068[181];`
- `+249` `uint8 unknown249[27];`
- `+276` `float unknown276[7];`
- `+304` `uint8 unknown304[256];`

### LootingItem_Struct L2058

Struct · Source-defined layout · 20 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2058-L2066)

Referenced by: [OP_LootItem](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce#op_lootitem)

- `+0` `uint32 lootee;`
- `+4` `uint32 looter;`
- `+8` `uint16 slot_id;`
- `+10` `uint16 unknown10;` — slot_id is probably uint32
- `+12` `int32 auto_loot;`
- `+16` `uint32 unknown16;`

### Make_Pet_Struct L3811

Struct · Source-defined layout · 19 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3811-L3821)

- `+0` `uint8 level;`
- `+1` `uint8 class_;`
- `+2` `uint16 race;`
- `+4` `uint8 texture;`
- `+5` `uint8 pettype;`
- `+6` `float size;`
- `+10` `uint8 type;`
- `+11` `uint32 min_dmg;`
- `+15` `uint32 max_dmg;`

### ManaChange_Struct L704

Struct · Source-defined layout · 20 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L704-L712)

- `+0` `uint32 new_mana;` — New Mana AMount
- `+4` `uint32 stamina;`
- `+8` `int32 spell_id;`
- `+12` `uint8 keepcasting;` — won't stop the cast. Change mana while casting?
- `+13` `uint8 padding[3];` — client doesn't read it, garbage data seems like
- `+16` `int32 slot;`

### MaxCharacters_Struct L5266

Struct · Source-defined layout · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L5266-L5271)

- `+0` `uint32 max_chars;` — Seen 4 on Silver Account (4 chars max)
- `+4` `uint32 unknown004;` — Seen 0
- `+8` `uint32 unknown008;` — Seen 0

### Membership_Details_Struct L297

Struct · Source-defined layout · 1124 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L297-L309)

Referenced by: [OP_SendMembershipDetails](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-World#op_sendmembershipdetails)

- `+0` `uint32 membership_setting_count;` — Seen 66
- `+4` `Membership_Setting_Struct settings[72];` — 864 Bytes
- `+868` `uint32 race_entry_count;` — Seen 15
- `+872` `Membership_Entry_Struct membership_races[15];` — 120 Bytes
- `+992` `uint32 class_entry_count;` — Seen 15
- `+996` `Membership_Entry_Struct membership_classes[15];` — 120 Bytes
- `+1116` `uint32 exit_url_length;` — Length of the exit_url string (0 for none)
- `+1120` `uint32 exit_url_length2;` — Length of the exit_url2 string (0 for none)

### Membership_Entry_Struct L282

Struct · Source-defined layout · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L282-L287)

- `+0` `uint32 purchase_id;` — Seen 1, then increments 90287 to 90300
- `+4` `uint32 bitwise_entry;` — Seen 16 to 65536 - Skips 4096

### Membership_Setting_Struct L289

Struct · Source-defined layout · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L289-L295)

- `+0` `uint32 setting_index;` — 0, 1, or 2
- `+4` `uint32 setting_id;` — 0 to 21
- `+8` `int32 setting_value;` — All can be 0, 1, or -1

### Membership_Struct L311

Struct · Source-defined layout · 116 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L311-L319)

Referenced by: [OP_SendMembership](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-World#op_sendmembership)

- `+0` `uint32 membership;` — Seen 2 on Gold Account
- `+4` `uint32 races;` — Seen ff ff 01 00
- `+8` `uint32 classes;` — Seen ff ff 01 01
- `+12` `uint32 entrysize;` — Seen 22
- `+16` `int32 entries[25];` — Most -1, 1, and 0 for Gold Status
