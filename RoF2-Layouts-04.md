[Protocol home](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Protocol) · [Opcode index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcode-Index) · [Layout index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layout-Index) · [Serialized formats](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Wire-Formats)

## RoF2 patch layouts · BuyerLineItemsSearch_Struct to Consent_Struct

Fields are shown in declaration order. Unknown fields retain their source names.

### BuyerLineItemsSearch_Struct L3220

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3220-L3231)

- `uint32 slot;`
- `uint8 enabled;`
- `uint32 item_id;`
- `char item_name[64];`
- `uint32 item_icon;`
- `uint32 item_quantity;`
- `uint8 item_toggle;`
- `uint32 item_cost;`
- `uint32 buyer_id;`
- `BuyerLineTradeItems_Struct trade_items[MAX_BUYER_COMPENSATION_ITEMS];`

### BuyerLineSearch_Struct L3233

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3233-L3237)

- `uint32 action;`
- `uint32 no_items;`
- `std::vector<BuyerLineItemsSearch_Struct> buy_line;`

### BuyerLineSellItem_Struct L3199

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3199-L3218)

- `uint32 action;`
- `uint32 purchase_method;` — 0 direct merchant, 1 via /barter window
- `uint32 unknown008;`
- `uint32 buyer_entity_id;`
- `uint32 seller_entity_id;`
- `char unknown[15];`
- `uint32 slot;`
- `uint8 enabled;`
- `uint32 item_id;`
- `char item_name[64];`
- `uint32 item_icon;`
- `uint32 item_quantity;`
- `uint8 item_toggle;`
- `uint32 item_cost;`
- `uint32 no_trade_items;`
- `BuyerLineTradeItems_Struct trade_items[10];`
- `char unknown2[13];`
- `uint32 seller_quantity;`

### BuyerRemoveItem_Struct L3192

Struct · Source-defined layout · 16 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3192-L3197)

Referenced by: [OP_Barter](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce#op_barter)

- `+0` `uint32 action;`
- `+4` `uint32 unknown004;`
- `+8` `uint32 slot_id;`
- `+12` `uint32 toggle;`

### BuyerStart_Struct L3239

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3239-L3253)

- `uint32 action;`
- `uint16 no_buyer_lines;`
- `uint32 slot;`
- `uint8 enabled;`
- `uint32 item_id;`
- `char item_name[1];` — vary length
- `uint32 item_icon;`
- `uint32 item_quantity;`
- `uint8 toggle;`
- `uint32 item_cost;`
- `uint32 no_trade_items;`
- `BuyerLineTradeItems_Struct trade_items[1];` — size is actually no_trade_items. If 0, then this is not in packet
- `char unknown[13];`

### BuyerWelcomeMessageUpdate_Struct L3178

Struct · Source-defined layout · 328 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3178-L3183)

Referenced by: [OP_Barter](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce#op_barter)

- `+0` `uint32 action;`
- `+4` `char unknown_004[64];`
- `+68` `uint32 unknown_068;`
- `+72` `char welcome_message[256];`

### CancelTask_Struct L4193

Struct · Source-defined layout · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4193-L4196)

- `+0` `uint32 SequenceNumber;`
- `+4` `uint32 unknown4;` — Only seen 0x00000002

### CancelTrade_Struct L2717

Struct · Source-defined layout · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2717-L2721)

Referenced by: [OP_CancelTrade](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce#op_canceltrade)

- `+0` `uint32 fromid;`
- `+4` `uint32 action;`

### CastSpell_Struct L728

Struct · Source-defined layout · 44 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L728-L739)

Referenced by: [OP_CastSpell](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General#op_castspell)

- `+0` `uint32 slot;`
- `+4` `int32 spell_id;`
- `+8` `InventorySlot_Struct inventory_slot;` — slot for clicky item, Seen unknown of 131 = normal cast
- `+20` `uint32 target_id;`
- `+24` `uint32 cs_unknown[2];`
- `+32` `float y_pos;`
- `+36` `float x_pos;`
- `+40` `float z_pos;`

### ChannelMessage_Struct L1353

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L1353-L1362)

- `char targetname[64];` — Tell recipient
- `char sender[64];` — The senders name (len might be wrong)
- `uint32 language;` — Language
- `uint32 chan_num;` — Channel
- `uint32 cm_unknown4[2];` — ***Placeholder
- `uint32 skill_in_language;` — The players skill in this language? might be wrong
- `char message[0];` — Variable length message

### CharacterSelect_Struct L276

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L276-L280)

Referenced by: [OP_SendCharInfo](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-World#op_sendcharinfo)

- `uint32 CharCount;` — number of chars in this packet
- `CharacterSelectEntry_Struct Entries[0];`

### CharacterSelectEntry_Struct L237

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L237-L270)

Referenced by: [OP_SendCharInfo](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-World#op_sendcharinfo)

- `char Name[1];` — Name null terminated
- `uint8 Class;`
- `uint32 Race;`
- `uint8 Level;`
- `uint8 ShroudClass;`
- `uint32 ShroudRace;`
- `uint16 Zone;`
- `uint16 Instance;`
- `uint8 Gender;`
- `uint8 Face;`
- `CharSelectEquip Equip[9];`
- `uint8 Unknown15;` — Seen FF
- `uint8 Unknown19;` — Seen FF
- `uint32 DrakkinTattoo;`
- `uint32 DrakkinDetails;`
- `uint32 Deity;`
- `uint32 PrimaryIDFile;`
- `uint32 SecondaryIDFile;`
- `uint8 HairColor;`
- `uint8 BeardColor;`
- `uint8 EyeColor1;`
- `uint8 EyeColor2;`
- `uint8 HairStyle;`
- `uint8 Beard;`
- `uint8 GoHome;` — Seen 0 for new char and 1 for existing
- `uint8 Tutorial;` — Seen 1 for new char or 0 for existing
- `uint32 DrakkinHeritage;`
- `uint8 Unknown1;` — Seen 0
- `uint8 Enabled;` — Swapped position with 'GoHome' 02/23/2015
- `uint32 LastLogin;`
- `uint8 Unknown2;` — Seen 0

### CharCreate_Struct L870

Struct · Source-defined layout · 96 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L870-L897)

Referenced by: [OP_CharacterCreate](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-World#op_charactercreate)

- `+0` `uint32 gender;`
- `+4` `uint32 race;`
- `+8` `uint32 class_;`
- `+12` `uint32 deity;`
- `+16` `uint32 start_zone;`
- `+20` `uint32 haircolor;`
- `+24` `uint32 beard;`
- `+28` `uint32 beardcolor;`
- `+32` `uint32 hairstyle;`
- `+36` `uint32 face;`
- `+40` `uint32 eyecolor1;`
- `+44` `uint32 eyecolor2;`
- `+48` `uint32 drakkin_heritage;`
- `+52` `uint32 drakkin_tattoo;`
- `+56` `uint32 drakkin_details;`
- `+60` `uint32 STR;`
- `+64` `uint32 STA;`
- `+68` `uint32 AGI;`
- `+72` `uint32 DEX;`
- `+76` `uint32 WIS;`
- `+80` `uint32 INT;`
- `+84` `uint32 CHA;`
- `+88` `uint32 tutorial;`
- `+92` `uint32 unknown0092;`

### CharCreate_Struct_Temp L904

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L904-L906)

No field declarations recorded here. See source for methods or an empty declaration.

### Charm_Struct L681

Struct · Source-defined layout · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L681-L686)

- `+0` `uint32 owner_id;`
- `+4` `uint32 pet_id;`
- `+8` `uint32 command;` — 1: make pet, 0: release pet

### CharSelectEquip L235

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L235)

No field declarations recorded here. See source for methods or an empty declaration.

### Checksum_Struct L5484

Struct · Source-defined layout · 2056 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L5484-L5487)

- `+0` `uint64_t checksum;`
- `+8` `uint8_t data[2048];`

### ClickDoor_Struct L3057

Struct · Source-defined layout · 16 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3057-L3068)

- `+0` `uint8 doorid;`
- `+1` `uint8 unknown001;` — This may be some type of action setting
- `+2` `uint8 unknown002;` — This is sometimes set after a lever is closed
- `+3` `uint8 unknown003;` — Seen 0
- `+4` `uint8 picklockskill;`
- `+5` `uint8 unknown005[3];`
- `+8` `uint32 item_id;`
- `+12` `uint16 player_id;`
- `+14` `uint8 unknown014[2];`

### ClickEffectStruct L4953

Struct · Source-defined layout · 30 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4953-L4966)

- `+0` `int32 effect;`
- `+4` `uint8 level2;`
- `+5` `uint32 type;`
- `+9` `uint8 level;`
- `+10` `int32 max_charges;`
- `+14` `int32 cast_time;`
- `+18` `uint32 recast;`
- `+22` `int32 recast_type;`
- `+26` `uint32 clickunk5;`

### ClickObject_Struct L2972

Struct · Source-defined layout · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2972-L2976)

- `+0` `uint32 drop_id;` — Appears to use the Object Count field now
- `+4` `uint32 player_id;`

### ClickObjectAction_Struct L2987

Struct · Source-defined layout · 92 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2987-L2999)

Referenced by: [OP_ClickObjectAction](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce#op_clickobjectaction)

- `+0` `uint32 drop_id;` — Appears to use the object_count field now
- `+4` `int32 unknown04;` — Seen -1
- `+8` `int32 unknown08;` — Seen -1
- `+12` `uint32 type;` — See object.h, "Object Types"
- `+16` `uint32 unknown16;`
- `+20` `uint32 icon;` — Icon to display for tradeskill containers
- `+24` `uint32 unknown24;`
- `+28` `char object_name[64];` — Object name to display

### ClickTrader_Struct L3597

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3597-L3602)

Referenced by: [OP_Trader](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Items-Commerce#op_trader)

- `uint32 action;`
- `TraderItemSerial_Struct items[200];`
- `uint32 item_cost[200];`

### ClientError_Struct L3468

Struct · Source-defined layout · 32320 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3468-L3476)

- `+0` `char type;`
- `+1` `char unknown0001[69];`
- `+70` `char character_name[64];`
- `+134` `char unknown134[192];`
- `+326` `char message[31994];`

### ClientTarget_Struct L1316

Struct · Source-defined layout · 4 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L1316-L1318)

- `+0` `uint32 new_target;` — Target ID

### ClientZoneEntry_Struct L545

Struct · Source-defined layout · 76 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L545-L550)

Referenced by: [OP_ZoneEntry](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Zone-Entry#op_zoneentry)

- `+0` `uint32 unknown00;` — ***Placeholder
- `+4` `char char_name[64];` — Player firstname [32]
- `+68` `uint32 unknown68;`
- `+72` `uint32 unknown72;`

### CloseContainer_Struct L3005

Struct · Source-defined layout · 60 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L3005-L3010)

- `+0` `uint32 player_id;` — Entity Id of player who clicked object
- `+4` `uint32 drop_id;` — Zone-specified unique object identifier
- `+8` `uint32 open;` — 1=opening, 0=closing
- `+12` `uint32 unknown12[12];`

### ColoredText_Struct L4569

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4569-L4573)

- `uint32 color;`
- `char msg[1];` — was 1
- `uint8 paddingXXX[3];` — always 0's

### CombatAbility_Struct L2175

Struct · Source-defined layout · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2175-L2179)

- `+0` `uint32 m_target;` — the ID of the target mob
- `+4` `uint32 m_atk;`
- `+8` `uint32 m_skill;`

### CombatDamage_Struct L1511

Struct · Source-defined layout · 30 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L1511-L1524)

Referenced by: [OP_Damage](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-General#op_damage)

- `+0` `uint16 target;`
- `+2` `uint16 source;`
- `+4` `uint8 type;` — slashing, etc. 231 (0xE7) for spells
- `+5` `int32 spellid;`
- `+9` `int32 damage;`
- `+13` `float force;` — cd cc cc 3d
- `+17` `float hit_heading;` — see above notes in Action_Struct
- `+21` `float hit_pitch;`
- `+25` `uint8 secondary;` — 0 for primary hand, 1 for secondary
- `+26` `uint32 special;` — 2 = Rampage, 1 = Wild Rampage

### Consent_Struct L4547

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4547-L4549)

- `char name[1];` — always at least a null - was 1
