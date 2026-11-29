[Protocol home](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Protocol) · [Opcode index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcode-Index) · [Layout index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layout-Index) · [Serialized formats](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Wire-Formats)

## Zone entry and startup

53 source-order assignments. The full index supports Ctrl+F by opcode name or hexadecimal value.

### OP_AckPacket

`0x471d` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L62) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L24)

Direction and payload layout are undetermined in this index.

### OP_ZoneEntry

`0x5089` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L63) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L669)

[S→C encode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L140) · [S→C encode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L4668) · Forwards to [OP_ZoneSpawns](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Zone-Entry#op_zonespawns) · [C→S decode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L215) · [C→S decode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L6626) · Types referenced: [ClientZoneEntry_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-04#clientzoneentry_struct-l545) (RoF2), [ClientZoneEntry_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-04#clientzoneentry_struct-l359) (shared) · [Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L158) · [Zone packet construction](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L2037) · Shared construction type [ServerZoneEntry_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-13#serverzoneentry_struct-l369)

### OP_ReqNewZone

`0x7887` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L64) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L501)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L143)

### OP_NewZone

`0x1795` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L65) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L429)

[S→C encode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L104) · [S→C encode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L2510) · Types referenced: [NewZone_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-12#newzone_struct-l374) (shared), [NewZone_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-11#newzone_struct-l566) (RoF2) · [Zone packet construction](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L1332) · Shared construction type [NewZone_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-12#newzone_struct-l374)

### OP_ZoneSpawns

`0x5237` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L66) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L675)

Server spawn output is serialized field by field. Optional content and strings vary by spawn. [Payload evidence](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L4701-L4789)

[S→C encode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L143) · [S→C encode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L4701) · Types referenced: [Spawn_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-14#spawn_struct-l223) (shared), [Spawn_Struct_Bitfields](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-13#spawn_struct_bitfields-l337) (RoF2), [Texture_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-14#texture_struct-l205) (RoF2), [Spawn_Struct_Position](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-13#spawn_struct_position-l404) (RoF2)

### OP_PlayerProfile

`0x6506` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L67) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L459)

[S→C encode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L106) · [S→C encode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L2617) · Types referenced: [PlayerProfile_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-12#playerprofile_struct-l955) (shared) · [Zone packet construction](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L1979) · Shared construction type [PlayerProfile_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-12#playerprofile_struct-l955)

### OP_TimeOfDay

`0x5070` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L68) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L610)

[Zone packet construction](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L2054) · Shared construction type [TimeOfDay_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-15#timeofday_struct-l2146)

### OP_LevelUpdate

`0x1eec` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L69) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L349)

Direction and payload layout are undetermined in this index.

### OP_Stamina

`0x2a79` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L70) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L590)

[Zone packet construction](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L6000) · Shared construction type [Stamina_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-14#stamina_struct-l1528)

### OP_RequestClientZoneChange

`0x3fcf` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L71) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L503)

[S→C encode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L112) · [S→C encode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L3514) · Types referenced: [RequestClientZoneChange_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-13#requestclientzonechange_struct-l1307) (shared), [RequestClientZoneChange_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-12#requestclientzonechange_struct-l1440) (RoF2)

### OP_ZoneChange

`0x2d18` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L72) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L667)

[S→C encode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L139) · [S→C encode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L4648) · Types referenced: [ZoneChange_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-16#zonechange_struct-l1291) (shared), [ZoneChange_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-16#zonechange_struct-l1425) (RoF2) · [C→S decode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L214) · [C→S decode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L6609) · Types referenced: [ZoneChange_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-16#zonechange_struct-l1425) (RoF2), [ZoneChange_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-16#zonechange_struct-l1291) (shared) · [Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L514) · [World input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/world/client.cpp#L1254)

### OP_LockoutTimerInfo

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L73) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L362)

Direction and payload layout are undetermined in this index.

### OP_ZoneServerReady

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L74) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L674)

[Zone packet construction](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L1303)

### OP_ZoneInUnknown

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L75) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L671)

Direction and payload layout are undetermined in this index.

### OP_LogoutReply

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L76) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L370)

[Zone packet construction](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L6370)

### OP_PreLogoutReply

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L77) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L470)

Direction and payload layout are undetermined in this index.

### OP_SpawnAppearance

`0x0971` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L80) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L584)

[S→C encode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L124) · [S→C encode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L3863) · Types referenced: [SpawnAppearance_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-14#spawnappearance_struct-l536) (shared), [ChangeSize_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-04#changesize_struct-l5860) (shared) · [Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L150) · [Zone packet construction](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L5628) · Shared construction type [SpawnAppearance_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-14#spawnappearance_struct-l536)

### OP_ChangeSize

`0x4707` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L81) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L104)

Direction and payload layout are undetermined in this index.

### OP_TributeUpdate

`0x5961` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L82) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L637)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L503)

### OP_TributeTimer

`0x073d` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L83) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L635)

Direction and payload layout are undetermined in this index.

### OP_SendTributes

`0x729b` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L84) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L533)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L148)

### OP_RequestGuildTributes

`0x4d5e` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L85) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L505)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L147)

### OP_TributeInfo

`0x4254` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L86) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L630)

[S→C encode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L133) · [S→C encode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L4463) · Types referenced: [TributeAbility_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-16#tributeability_struct-l4109) (shared), [TributeAbility_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-15#tributeability_struct-l3882) (RoF2)

### OP_Weather

`0x661e` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L87) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L649)

[Zone packet construction](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L2145)

### OP_ReqClientSpawn

`0x35fa` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L88) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L500)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L142)

### OP_SpawnDoor

`0x7291` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L89) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L585)

[S→C encode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L125) · [S→C encode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L3891) · Types referenced: [Door_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-05#door_struct-l2918) (shared), [Door_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-05#door_struct-l3019) (RoF2)

### OP_UpdateSingleDoor

`0x51df` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L90)

Direction and payload layout are undetermined in this index.

### OP_GroundSpawn

`0x6fca` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L91) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L242)

[S→C encode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L76) · [S→C encode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L1624) · Types referenced: [Object_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-12#object_struct-l2840) (shared) · [Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L321)

### OP_SendZonepoints

`0x69a4` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L92) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L534)

[S→C encode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L118) · [S→C encode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L3755) · Types referenced: [ZonePoints](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-17#zonepoints-l2477) (shared), [ZonePoints](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-16#zonepoints-l2543) (RoF2), [ZonePoint_Entry](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-16#zonepoint_entry-l2530) (RoF2)

### OP_BlockedBuffs

`0x3033` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L93) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L89)

[S→C encode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L47) · [S→C encode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L821) · Types referenced: [BlockedBuffs_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-03#blockedbuffs_struct-l587) (shared), [BlockedBuffs_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-03#blockedbuffs_struct-l4700) (RoF2) · [C→S decode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L155) · [C→S decode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L5311) · Types referenced: [BlockedBuffs_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-03#blockedbuffs_struct-l4700) (RoF2), [BlockedBuffs_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-03#blockedbuffs_struct-l587) (shared) · [Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L137) · [Zone packet construction](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L4620) · Shared construction type [BlockedBuffs_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-03#blockedbuffs_struct-l587)

### OP_RemoveBlockedBuffs

`0x0de7` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L94) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L496)

[S→C encode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L111) · [S→C encode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L3512) · Forwards to [OP_BlockedBuffs](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Zone-Entry#op_blockedbuffs) · [C→S decode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L201) · [C→S decode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L6268) · Forwards to [OP_BlockedBuffs](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Zone-Entry#op_blockedbuffs) · [Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L447) · [Zone packet construction](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L14434) · Shared construction type [BlockedBuffs_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-03#blockedbuffs_struct-l587)

### OP_ClearBlockedBuffs

`0x34cb` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L95) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L113)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L245)

### OP_WorldObjectsSent

`0x5ae2` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L96) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L659)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L154) · [Zone packet construction](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L1315)

### OP_SendExpZonein

`0x5f8e` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L97) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L524)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L146) · [Zone packet construction](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L1305)

### OP_SendAATable

`0x66b5` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L98) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L522)

[S→C encode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L115) · [S→C encode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L3572) · Types referenced: [AARankInfo_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-01#aarankinfo_struct-l5093) (shared), [SendAA_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-13#sendaa_struct-l4589) (RoF2), [AA_Ability](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-01#aa_ability-l4581) (RoF2), [AARankEffect_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-01#aarankeffect_struct-l5127) (shared) · [Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L145)

### OP_ClearAA

`0x0f50` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L99) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L112)

Direction and payload layout are undetermined in this index.

### OP_ClearLeadershipAbilities

`0x6da5` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L100) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L114)

Direction and payload layout are undetermined in this index.

### OP_RespondAA

`0x7a27` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L101) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L509)

[S→C encode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L113) · [S→C encode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L3532) · Types referenced: [AATable_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-01#aatable_struct-l5215) (shared), [AATable_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-01#aatable_struct-l4663) (RoF2)

### OP_UpdateAA

`0x66f0` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L102) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L639)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L152)

### OP_SendAAStats

`0x43c8` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L103) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L521)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L144) · [Zone packet construction](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L1299)

### OP_AAExpUpdate

`0x7d14` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L104) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L22)

Direction and payload layout are undetermined in this index.

### OP_ExpUpdate

`0x20ed` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L105) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L194)

Direction and payload layout are undetermined in this index.

### OP_HPUpdate

`0x2828` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L106) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L308)

[S→C encode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L87) · [S→C encode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L2066) · Types referenced: [SpawnHPUpdate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-14#spawnhpupdate_struct-l1471) (shared), [SpawnHPUpdate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-13#spawnhpupdate_struct-l1679) (RoF2)

### OP_ManaChange

`0x5467` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L107) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L375)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L392)

### OP_TGB

`0x0876` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L108) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L609)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L151)

### OP_SpecialMesg

`0x0083` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L109) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L587)

[S→C encode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L126) · [S→C encode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L3924)

### OP_GuildMemberList

`0x12a6` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L110) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L275)

[S→C encode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L83) · [S→C encode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L1899) · Types referenced: [Internal_GuildMembers_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-09#internal_guildmembers_struct-l3889) (shared), [GuildMembers_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-08#guildmembers_struct-l3725) (RoF2), [GuildMemberEntry_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-08#guildmemberentry_struct-l3705) (RoF2), [Internal_GuildMemberEntry_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-09#internal_guildmemberentry_struct-l3872) (shared)

### OP_GuildMOTD

`0x3e13` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L111) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L285)

Direction and payload layout are undetermined in this index.

### OP_CharInventory

`0x5ca6` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L112) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L109)

Server inventory output writes a count and serialized item data. Length varies with the items. [Payload evidence](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L1178-L1220)

[S→C encode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L53) · [S→C encode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L1178)

### OP_WearChange

`0x7994` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L113) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L648)

[S→C encode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L137) · [S→C encode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L4567) · Types referenced: [WearChange_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-16#wearchange_struct-l1259) (shared), [WearChange_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-16#wearchange_struct-l1393) (RoF2) · [Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L153) · [World input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/world/client.cpp#L1262)

### OP_ClientUpdate

`0x7dfc` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L114) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L124)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L140)

### OP_ClientReady

`0x345d` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L115) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L122)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L139) · [Zone packet construction](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L1310)

### OP_SetServerFilter

`0x444d` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L116) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L547)

[C→S decode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L204) · [C→S decode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L6299) · Types referenced: [SetServerFilter_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-13#setserverfilter_struct-l2839) (RoF2), [SetServerFilter_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-13#setserverfilter_struct-l2733) (shared) · [Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L149)
