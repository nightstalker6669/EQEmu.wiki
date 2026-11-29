[Protocol home](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Protocol) · [Opcode index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcode-Index) · [Layout index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layout-Index) · [Serialized formats](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Wire-Formats)

## World login and character select

41 source-order assignments. The full index supports Ctrl+F by opcode name or hexadecimal value.

### OP_Unknown

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L12)

Direction and payload layout are undetermined in this index.

### OP_ExploreUnknown

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L13) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L19)

Mapping comment: used for unknown explorer

Direction and payload layout are undetermined in this index.

### OP_SendLoginInfo

`0x7a09` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L17) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L527)

[World input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/world/client.cpp#L1211)

### OP_ApproveWorld

`0x7499` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L18) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L69)

[World input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/world/client.cpp#L1264) · [World packet construction](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/world/client.cpp#L1801) · Shared construction type [ApproveWorld_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-02#approveworld_struct-l3636)

### OP_LogServer

`0x7ceb` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L19) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L371)

[S→C encode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L98) · [S→C encode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L2398) · Types referenced: [LogServer_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-10#logserver_struct-l3608) (shared), [LogServer_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-09#logserver_struct-l3434) (RoF2) · [World packet construction](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/world/client.cpp#L148) · Shared construction type [LogServer_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-10#logserver_struct-l3608)

### OP_SendCharInfo

`0x00d2` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L20) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L523)

[S→C encode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L116) · [S→C encode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L3650) · Types referenced: [CharacterSelect_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-04#characterselect_struct-l190) (shared), [CharacterSelect_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-04#characterselect_struct-l276) (RoF2), [CharacterSelectEntry_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-04#characterselectentry_struct-l237) (RoF2), [CharacterSelectEntry_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-04#characterselectentry_struct-l155) (shared)

### OP_ExpansionInfo

`0x590d` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L21) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L193)

[S→C encode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L72) · [S→C encode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L1536) · Types referenced: [ExpansionInfo_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-06#expansioninfo_struct-l71) (shared), [ExpansionInfo_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-06#expansioninfo_struct-l4720) (RoF2) · [World packet construction](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/world/client.cpp#L217) · Shared construction type [ExpansionInfo_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-06#expansioninfo_struct-l71)

### OP_GuildsList

`0x507a` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L22) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L298)

[S→C encode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L85) · [S→C encode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L2008) · Types referenced: [GuildsListMessaging_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-08#guildslistmessaging_struct-l1757) (shared) · [World packet construction](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/world/client.cpp#L1789)

### OP_EnterWorld

`0x578f` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L23) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L190)

[World packet construction](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/world/client.cpp#L210) · [World input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/world/client.cpp#L1232)

### OP_PostEnterWorld

`0x6259` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L24) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L468)

[World packet construction](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/world/client.cpp#L439)

### OP_World_Client_CRC1

`0x0f13` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L25) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L653)

[World input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/world/client.cpp#L1198)

### OP_World_Client_CRC2

`0x4b8d` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L26) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L654)

[World input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/world/client.cpp#L1199)

### OP_World_Client_CRC3

`0x298d` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L27) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L655)

[World input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/world/client.cpp#L1200)

### OP_SendSpellChecksum

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L28)

Direction and payload layout are undetermined in this index.

### OP_SendSkillCapsChecksum

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L29)

Direction and payload layout are undetermined in this index.

### OP_SendMaxCharacters

`0x5475` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L32) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L528)

[World packet construction](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/world/client.cpp#L261) · Shared construction type [MaxCharacters_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-10#maxcharacters_struct-l6069)

### OP_SendMembership

`0x7acc` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L33) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L529)

[S→C encode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L117) · [S→C encode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L327) · Types referenced: [Membership_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-10#membership_struct-l6076) (shared), [Membership_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-09#membership_struct-l311) (RoF2) · [World packet construction](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/world/client.cpp#L273) · Shared construction type [Membership_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-10#membership_struct-l6076)

### OP_SendMembershipDetails

`0x057b` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L34) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L530)

[S→C encode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L23) · [S→C encode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L293) · Types referenced: [Membership_Details_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-10#membership_details_struct-l6107) (shared), [Membership_Details_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-09#membership_details_struct-l297) (RoF2) · [World packet construction](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/world/client.cpp#L330) · Shared construction type [Membership_Details_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-10#membership_details_struct-l6107)

### OP_CharacterCreateRequest

`0x6773` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L35) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L108)

[World packet construction](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/world/client.cpp#L725) · [World input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/world/client.cpp#L1223)

### OP_CharacterCreate

`0x6bbf` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L36) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L107)

[C→S decode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L162) · [C→S decode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L5569) · Types referenced: [CharCreate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-04#charcreate_struct-l870) (RoF2), [CharCreate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-04#charcreate_struct-l683) (shared) · [World input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/world/client.cpp#L1228)

### OP_DeleteCharacter

`0x1808` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L37) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L149)

[World input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/world/client.cpp#L1236)

### OP_RandomNameGenerator

`0x5954` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L38) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L484)

[World input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/world/client.cpp#L1219)

### OP_ApproveName

`0x56a2` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L39) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L68)

[World packet construction](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/world/client.cpp#L638) · [World input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/world/client.cpp#L1215)

### OP_MOTD

`0x0c22` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L40) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L419)

[World packet construction](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/world/client.cpp#L1020)

### OP_SetChatServer

`0x1bc5` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L41) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L540)

[Zone packet construction](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L13315) · [World packet construction](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/world/client.cpp#L1093)

### OP_SetChatServer2

`0x7eec` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L42) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L541)

[Zone packet construction](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L13341) · [World packet construction](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/world/client.cpp#L1119)

### OP_ZoneServerInfo

`0x4c44` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L43) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L673)

[S→C encode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L142) · [S→C encode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L4691) · Types referenced: [ZoneServerInfo_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-17#zoneserverinfo_struct-l3679) (shared) · [World packet construction](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/world/client.cpp#L1713) · Shared construction type [ZoneServerInfo_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-17#zoneserverinfo_struct-l3679)

### OP_WorldComplete

`0x4493` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L44) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L657)

[World input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/world/client.cpp#L1240)

### OP_WorldUnknown001

`0x2301` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L45) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L660)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L509)

### OP_FloatListThing

`0x46c6` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L46) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L211)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L297)

### OP_ZoneUnavail

`0x4cb4` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L49) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L676)

[World packet construction](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/world/client.cpp#L1758) · Shared construction type [ZoneUnavail_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-17#zoneunavail_struct-l2488)

### OP_WorldClientReady

`0x23c1` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L50) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L656)

[World input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/world/client.cpp#L1265)

### OP_CharacterStillInZone

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L51)

Direction and payload layout are undetermined in this index.

### OP_WorldChecksumFailure

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L52)

Direction and payload layout are undetermined in this index.

### OP_WorldLoginFailed

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L53)

Direction and payload layout are undetermined in this index.

### OP_WorldLogout

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L54) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L658)

[World input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/world/client.cpp#L1245)

### OP_WorldLevelTooHigh

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L55)

Direction and payload layout are undetermined in this index.

### OP_CharInacessable

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L56)

Direction and payload layout are undetermined in this index.

### OP_UserCompInfo

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L57)

Direction and payload layout are undetermined in this index.

### OP_SendExeChecksum

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L58)

Direction and payload layout are undetermined in this index.

### OP_SendBaseDataChecksum

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L59)

Direction and payload layout are undetermined in this index.
