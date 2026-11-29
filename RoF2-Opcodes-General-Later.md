[Protocol home](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Protocol) · [Opcode index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcode-Index) · [Layout index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layout-Index) · [Serialized formats](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Wire-Formats)

## More gameplay and system messages

99 source-order assignments. The full index supports Ctrl+F by opcode name or hexadecimal value.

### OP_RezzRequest

`0x3c21` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L294) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L514)

[S→C encode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L114) · [S→C encode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L3554) · Types referenced: [Resurrect_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-13#resurrect_struct-l2986) (shared), [Resurrect_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-12#resurrect_struct-l3088) (RoF2)

### OP_RezzAnswer

`0x701c` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L295) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L512)

[C→S decode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L202) · [C→S decode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L6270) · Types referenced: [Resurrect_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-12#resurrect_struct-l3088) (RoF2), [Resurrect_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-13#resurrect_struct-l2986) (shared) · [Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L454)

### OP_Shielding

`0x52e5` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L296) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L564)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L468)

### OP_RequestDuel

`0x3af1` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L297) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L504)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L450) · [Zone packet construction](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L6711) · Shared construction type [Duel_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-05#duel_struct-l97)

### OP_MobRename

`0x2c57` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L298) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L415)

Direction and payload layout are undetermined in this index.

### OP_AugmentItem

`0x661b` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L299) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L74)

[C→S decode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L152) · [C→S decode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L5216) · Types referenced: [AugmentItem_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-02#augmentitem_struct-l2799) (RoF2), [AugmentItem_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-02#augmentitem_struct-l2688) (shared) · [Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L222)

### OP_WeaponEquip1

`0x34a7` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L300) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L647)

Direction and payload layout are undetermined in this index.

### OP_PlayerStateAdd

`0x559a` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L301) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L460)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L427)

### OP_PlayerStateRemove

`0x2d25` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L302) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L461)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L428)

### OP_ApplyPoison

`0x31e6` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L303) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L67)

[S→C encode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L41) · [S→C encode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L509) · Types referenced: [ApplyPoison_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-02#applypoison_struct-l5297) (shared), [ApplyPoison_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-02#applypoison_struct-l4725) (RoF2) · [C→S decode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L150) · [C→S decode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L5194) · Types referenced: [ApplyPoison_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-02#applypoison_struct-l4725) (RoF2), [ApplyPoison_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-02#applypoison_struct-l5297) (shared) · [Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L218) · [Zone packet construction](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L3613) · Shared construction type [ApplyPoison_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-02#applypoison_struct-l5297)

### OP_Save

`0x4a39` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L304) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L518)

[C→S decode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L203) · [C→S decode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L6289) · Types referenced: [Save_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-12#save_struct-l4557) (RoF2), [Save_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-13#save_struct-l5065) (shared) · [Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L458)

### OP_TestBuff

`0x7cb8` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L305) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L608)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L483)

### OP_CustomTitles

`0x100e` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L306) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L145)

Direction and payload layout are undetermined in this index.

### OP_Split

`0x3a54` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L307) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L589)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L475)

### OP_YellForHelp

`0x4e56` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L308) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L666)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L513) · [Zone packet construction](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L17530)

### OP_LoadSpellSet

`0x261d` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L309) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L360)

[C→S decode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L193) · [C→S decode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L6134) · Types referenced: [LoadSpellSet_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-09#loadspellset_struct-l4695) (RoF2), [LoadSpellSet_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-10#loadspellset_struct-l5242) (shared) · [Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L388)

### OP_Bandolier

`0x7677` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L310) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L78)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L226)

### OP_PotionBelt

`0x1a3e` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L311) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L469)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L432)

### OP_DuelDecline

`0x6a46` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L312) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L162)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L276)

### OP_DuelAccept

`0x68d3` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L313) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L163)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L277)

### OP_SaveOnZoneReq

`0x600d` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L314) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L519)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L459)

### OP_ReadBook

`0x72df` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L315) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L487)

[S→C encode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L109) · [S→C encode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L3471) · Types referenced: [BookText_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-03#booktext_struct-l2805) (shared), [BookRequest_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-03#bookrequest_struct-l2919) (RoF2) · [C→S decode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L199) · [C→S decode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L6240) · Types referenced: [BookRequest_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-03#bookrequest_struct-l2919) (RoF2), [BookRequest_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-03#bookrequest_struct-l2817) (shared) · [Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L441)

### OP_Dye

`0x23b9` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L316) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L165)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L279)

### OP_InterruptCast

`0x048c` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L317) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L318)

Direction and payload layout are undetermined in this index.

### OP_AAAction

`0x424e` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L318) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L21)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L161)

### OP_LeadershipExpToggle

`0x74bd` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L319) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L344)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L380)

### OP_LeadershipExpUpdate

`0x2797` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L320) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L345)

[S→C encode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L97) · [S→C encode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L2386) · Types referenced: [LeadershipExpUpdate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-10#leadershipexpupdate_struct-l4837) (shared), [LeadershipExpUpdate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-09#leadershipexpupdate_struct-l4360) (RoF2)

### OP_PurchaseLeadershipAA

`0x6c55` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L321) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L471)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L433)

### OP_UpdateLeadershipAA

`0x0026` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L322) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L641)

[Zone packet construction](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L13184) · Shared construction type [UpdateLeadershipAA_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-16#updateleadershipaa_struct-l4848)

### OP_MarkNPC

`0x1fb5` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L323) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L377)

Direction and payload layout are undetermined in this index.

### OP_ClearNPCMarks

`0x2003` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L324) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L115)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L246)

### OP_DelegateAbility

`0x76b8` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L325) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L148)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L269)

### OP_SetGroupTarget

`0x2814` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L326) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L543)

Direction and payload layout are undetermined in this index.

### OP_Charm

`0x5d92` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L327) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L110)

Direction and payload layout are undetermined in this index.

### OP_Stun

`0x36a4` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L328) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L591)

[S→C encode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L127) · [S→C encode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L3960) · Types referenced: [Stun_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-14#stun_struct-l2684) (shared), [Stun_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-13#stun_struct-l2790) (RoF2)

### OP_SendFindableNPCs

`0x4613` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L329) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L525)

Direction and payload layout are undetermined in this index.

### OP_FindPersonRequest

`0x5cea` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L330) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L205)

Housing plot searches and ordinary Find Person requests can share this message path. The housing helper checks its own 40-byte request form. [Payload evidence](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/housing/plot_find_wire.h#L6-L16)

[C→S decode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L177) · [C→S decode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L5789) · Types referenced: [FindPersonRequest_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-06#findpersonrequest_struct-l4046) (RoF2), [FindPersonRequest_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-06#findpersonrequest_struct-l4436) (shared) · [Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L295)

### OP_FindPersonReply

`0x7e58` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L331) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L204)

Direction and payload layout are undetermined in this index.

### OP_Sound

`0x1a30` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L332) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L583)

Direction and payload layout are undetermined in this index.

### OP_CashReward

`0x5f7a` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L333) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L102)

Direction and payload layout are undetermined in this index.

### OP_RefreshPetBuffs

`0x5882` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L334) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L438)

Direction and payload layout are undetermined in this index.

### OP_LevelAppearance

`0x3bc9` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L335) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L348)

Direction and payload layout are undetermined in this index.

### OP_Translocate

`0x6580` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L336) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L629)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L498)

### OP_Sacrifice

`0x1821` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L337) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L515)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L455)

### OP_PopupResponse

`0x08a6` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L338) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L467)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L431)

### OP_OnLevelMessage

`0x575b` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L339) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L431)

[S→C encode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L105) · [S→C encode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L2593) · Types referenced: [OnLevelMessage_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-12#onlevelmessage_struct-l1907) (shared), [OnLevelMessage_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-11#onlevelmessage_struct-l2154) (RoF2)

### OP_AugmentInfo

`0x0afb` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L340) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L73)

[S→C encode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L42) · [S→C encode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L520) · Types referenced: [AugmentInfo_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-02#augmentinfo_struct-l5364) (shared), [AugmentInfo_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-02#augmentinfo_struct-l5062) (RoF2) · [C→S decode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L151) · [C→S decode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L5205) · Types referenced: [AugmentInfo_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-02#augmentinfo_struct-l5062) (RoF2), [AugmentInfo_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-02#augmentinfo_struct-l5364) (shared) · [Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L221)

### OP_Petition

`0x3de3` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L341) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L442)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L418)

### OP_SomeItemPacketMaybe

`0x747c` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L342) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L582)

[S→C encode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L123) · [S→C encode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L3833) · Types referenced: [Arrow_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-02#arrow_struct-l5027) (shared), [Arrow_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-02#arrow_struct-l4519) (RoF2)

### OP_PVPStats

`0x4b15` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L343) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L476)

Direction and payload layout are undetermined in this index.

### OP_PVPLeaderBoardRequest

`0x04aa` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L344) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L475)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L435)

### OP_PVPLeaderBoardReply

`0x071f` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L345) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L474)

[Zone packet construction](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L13260) · Shared construction type [PVPLeaderBoard_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-12#pvpleaderboard_struct-l5413)

### OP_PVPLeaderBoardDetailsRequest

`0x3707` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L346) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L473)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L434)

### OP_PVPLeaderBoardDetailsReply

`0x25b7` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L347) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L472)

[Zone packet construction](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L13233) · Shared construction type [PVPLeaderBoardDetailsReply_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-12#pvpleaderboarddetailsreply_struct-l5432)

### OP_RestState

`0x000f` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L348) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L510)

Direction and payload layout are undetermined in this index.

### OP_RespawnWindow

`0x0ecb` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L349) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L508)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L452)

### OP_LDoNButton

`0x5327` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L350) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L338)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L374)

### OP_SetStartCity

`0x6326` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L351) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L548)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L466)

### OP_VoiceMacroIn

`0x17fd` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L352) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L645)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L505)

### OP_VoiceMacroOut

`0x409a` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L353) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L646)

Direction and payload layout are undetermined in this index.

### OP_ItemViewUnknown

`0x465b` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L354) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L333)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L370)

### OP_VetRewardsAvaliable

`0x590e` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L355) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L644)

[S→C encode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L136) · [S→C encode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L4511) · Types referenced: [InternalVeteranReward](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-09#internalveteranreward-l5463) (shared), [VeteranReward](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-16#veteranreward-l5087) (RoF2), [VeteranRewardEntry](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-16#veteranrewardentry-l5078) (RoF2), [VeteranRewardItem](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-16#veteranrewarditem-l5070) (RoF2)

### OP_VetClaimRequest

`0x1126` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L356) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L643)

[C→S decode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L212) · [C→S decode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L6599) · Types referenced: [VeteranClaim](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-16#veteranclaim-l5093) (RoF2), [VeteranClaim](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-16#veteranclaim-l5471) (shared) · [Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L504)

### OP_VetClaimReply

`0x16d4` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L357) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L642)

[S→C encode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L135) · [S→C encode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L4499) · Types referenced: [VeteranClaim](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-16#veteranclaim-l5471) (shared), [VeteranClaim](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-16#veteranclaim-l5093) (RoF2) · [Zone packet construction](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L17112) · Shared construction type [VeteranClaim](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-16#veteranclaim-l5471)

### OP_DisciplineUpdate

`0x759e` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L358) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L159)

[S→C encode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L60) · [S→C encode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L1306) · Types referenced: [Disciplines_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-05#disciplines_struct-l750) (shared), [Disciplines_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-05#disciplines_struct-l918) (RoF2)

### OP_DisciplineTimer

`0x6989` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L359) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L158)

Direction and payload layout are undetermined in this index.

### OP_BecomeCorpse

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L360) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L84)

Mapping comment: Unused?

Direction and payload layout are undetermined in this index.

### OP_Action2

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L361) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L26)

Mapping comment: Unused?

Direction and payload layout are undetermined in this index.

### OP_MobUpdate

`0x2c84` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L362) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L416)

Direction and payload layout are undetermined in this index.

### OP_NPCMoveUpdate

`0x5892` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L363) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L430)

Direction and payload layout are undetermined in this index.

### OP_CameraEffect

`0x127f` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L364) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L97)

Direction and payload layout are undetermined in this index.

### OP_SpellEffect

`0x5936` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L365) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L588)

Direction and payload layout are undetermined in this index.

### OP_AddNimbusEffect

`0xc693` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L366) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L38)

Direction and payload layout are undetermined in this index.

### OP_RemoveNimbusEffect

`0x7b1e` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L367) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L497)

Direction and payload layout are undetermined in this index.

### OP_AltCurrency

`0x6b6d` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L368) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L58)

[S→C encode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L38) · [S→C encode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L444) · Types referenced: [AltCurrencyPopulate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-01#altcurrencypopulate_struct-l5920) (shared), [AltCurrencyPopulate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-01#altcurrencypopulate_struct-l2336) (RoF2), [AltCurrencyPopulateEntry_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-01#altcurrencypopulateentry_struct-l2324) (RoF2), [AltCurrencyUpdate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-01#altcurrencyupdate_struct-l5928) (shared)

### OP_AltCurrencyMerchantRequest

`0x5409` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L369) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L60)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L212)

### OP_AltCurrencyMerchantReply

`0x27a2` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L370) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L59)

[Zone packet construction](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L3164)

### OP_AltCurrencyPurchase

`0x3788` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L371) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L61)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L213)

### OP_AltCurrencySell

`0x40b6` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L372) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L63)

[S→C encode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L39) · [S→C encode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L484) · Types referenced: [AltCurrencySellItem_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-01#altcurrencysellitem_struct-l5997) (shared), [AltCurrencySellItem_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-01#altcurrencysellitem_struct-l2414) (RoF2) · [C→S decode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L147) · [C→S decode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L5158) · Types referenced: [AltCurrencySellItem_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-01#altcurrencysellitem_struct-l2414) (RoF2), [AltCurrencySellItem_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-01#altcurrencysellitem_struct-l5997) (shared) · [Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L215)

### OP_AltCurrencySellSelection

`0x532a` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L373) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L64)

[C→S decode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L148) · [C→S decode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L5171) · Types referenced: [AltCurrencySelectItem_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-01#altcurrencyselectitem_struct-l2356) (RoF2), [AltCurrencySelectItem_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-01#altcurrencyselectitem_struct-l5940) (shared) · [Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L216) · [Zone packet construction](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L3533) · Shared construction type [AltCurrencySelectItemReply_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-01#altcurrencyselectitemreply_struct-l5967)

### OP_AltCurrencyReclaim

`0x0339` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L374) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L62)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L214)

### OP_CrystalCountUpdate

`0x467f` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L375) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L142)

[S→C encode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L144) · [S→C encode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L5079) · Types referenced: [CrystalCountUpdate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-05#crystalcountupdate_struct-l5486) (shared), [CrystalCountUpdate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-05#crystalcountupdate_struct-l5459) (RoF2)

### OP_CrystalCreate

`0x7aee` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L376) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L143)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L265)

### OP_CrystalReclaim

`0x2439` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L377) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L144)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L266)

### OP_Untargetable

`0x053c` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L378) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L638)

Direction and payload layout are undetermined in this index.

### OP_IncreaseStats

`0x70a3` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L379) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L310)

Direction and payload layout are undetermined in this index.

### OP_Weblink

`0x6f4b` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L380) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L650)

Direction and payload layout are undetermined in this index.

### OP_OpenContainer

`0x06c8` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L381) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L432)

[C→S decode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L196) · [C→S decode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L6108) · Types referenced: [InventorySlot_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-08#inventoryslot_struct-l57) (RoF2), [OpenContainer_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-12#opencontainer_struct-l5304) (shared) · [Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L410)

### OP_Marquee

`0x502e` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L382) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L379)

Direction and payload layout are undetermined in this index.

### OP_ItemRecastDelay

`0x15a9` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L383) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L330)

Direction and payload layout are undetermined in this index.

### OP_ResetAA

`0x1669` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L385) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L677)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L515)

### OP_Fling

`0x6f80` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L386) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L210)

Direction and payload layout are undetermined in this index.

### OP_CancelSneakHide

`0x0927` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L387) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L99)

Direction and payload layout are undetermined in this index.

### OP_AggroMeterLockTarget

`0x1643` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L388) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L55)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L211)

### OP_AggroMeterTargetInfo

`0x16bc` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L389) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L56)

Direction and payload layout are undetermined in this index.

### OP_AggroMeterUpdate

`0x1781` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L390) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L57)

Direction and payload layout are undetermined in this index.

### OP_UnderWorld

`0x2eb3` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L391) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L678)

Mapping comment: clients sends up when they detect an underworld issue, might be useful for cheat detection

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L516)

### OP_KickPlayers

`0x6770` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L392) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L336)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L373)

### OP_BookButton

`0x6146` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L393) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L91)

[C→S decode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L156) · [C→S decode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L5327) · Types referenced: [BookButton_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-03#bookbutton_struct-l2931) (RoF2), [BookButton_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-03#bookbutton_struct-l2826) (shared) · [Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L235)
