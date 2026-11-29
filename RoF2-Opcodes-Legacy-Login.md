[Protocol home](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Protocol) · [Opcode index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcode-Index) · [Layout index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layout-Index) · [Serialized formats](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Wire-Formats)

## Legacy, petitions, login and raw messages

85 source-order assignments. The full index supports Ctrl+F by opcode name or hexadecimal value.

### OP_ForceFindPerson

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L653) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L213)

Direction and payload layout are undetermined in this index.

### OP_LocInfo

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L654) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L361)

Direction and payload layout are undetermined in this index.

### OP_ReloadUI

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L655) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L494)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L446)

### OP_ItemName

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L656) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L326)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L366) · [Zone packet construction](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L9874) · Shared construction type [ItemNamePacket_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-09#itemnamepacket_struct-l604)

### OP_ItemLinkText

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L657) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L325)

Direction and payload layout are undetermined in this index.

### OP_MultiLineMsg

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L658) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L426)

Direction and payload layout are undetermined in this index.

### OP_MendHPUpdate

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L659) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L382)

Direction and payload layout are undetermined in this index.

### OP_TargetReject

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L660) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L599)

[Zone packet construction](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L16097) · Shared construction type [TargetReject_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-14#targetreject_struct-l1175)

### OP_SafePoint

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L661) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L517)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L457)

### OP_ApproveZone

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L662) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L70)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L136)

### OP_ZoneComplete

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L663) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L668)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L157)

### OP_ClientError

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L664) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L121)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L138)

### OP_DumpName

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L665) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L164)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L278)

### OP_Heartbeat

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L666) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L305)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L356)

### OP_CrashDump

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L667) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L141)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L264) · [World input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/world/client.cpp#L1261)

### OP_LoginComplete

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L668) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L365)

[World input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/world/client.cpp#L1263)

### OP_PickLockSuccess

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L671)

Direction and payload layout are undetermined in this index.

### OP_PlayMP3

`0x5770` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L672) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L464)

Direction and payload layout are undetermined in this index.

### OP_ReclaimCrystals

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L673) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L493)

Direction and payload layout are undetermined in this index.

### OP_DynamicWall

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L674) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L166)

Direction and payload layout are undetermined in this index.

### OP_OpenDiscordMerchant

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L675) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L433)

Direction and payload layout are undetermined in this index.

### OP_DiscordMerchantInventory

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L676) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L160)

Direction and payload layout are undetermined in this index.

### OP_GiveMoney

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L677) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L219)

Direction and payload layout are undetermined in this index.

### OP_RequestKnowledgeBase

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L678) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L506)

Direction and payload layout are undetermined in this index.

### OP_KnowledgeBase

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L679) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L337)

Direction and payload layout are undetermined in this index.

### OP_SlashAdventure

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L680)

Mapping comment: /adventure

Direction and payload layout are undetermined in this index.

### OP_BecomePVPPrompt

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L681)

Direction and payload layout are undetermined in this index.

### OP_MoveLogRequest

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L682) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L425)

Mapping comment: gone I think

Direction and payload layout are undetermined in this index.

### OP_MoveLogDisregard

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L683) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L424)

Mapping comment: gone I think

Direction and payload layout are undetermined in this index.

### OP_AnnoyingZoneUnknown

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L686) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L66)

Direction and payload layout are undetermined in this index.

### OP_Some6ByteHPUpdate

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L687) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L581)

Mapping comment: seems to happen when you target group members

Direction and payload layout are undetermined in this index.

### OP_QueryResponseThing

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L688) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L477)

Direction and payload layout are undetermined in this index.

### OP_PetitionSearch

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L696) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L451)

Mapping comment: search term for petition

Direction and payload layout are undetermined in this index.

### OP_PetitionSearchResults

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L697) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L452)

Mapping comment: (list of?) matches from search

Direction and payload layout are undetermined in this index.

### OP_PetitionSearchText

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L698) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L453)

Mapping comment: text results of search

Direction and payload layout are undetermined in this index.

### OP_PetitionUpdate

`0x1901` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L700) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L455)

[S→C encode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L219) · [S→C encode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L356) · Types referenced: [PetitionUpdate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-12#petitionupdate_struct-l2636) (shared), [PetitionUpdate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-11#petitionupdate_struct-l2723) (RoF2) · [Zone packet construction](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L12868) · Shared construction type [PetitionUpdate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-12#petitionupdate_struct-l2636)

### OP_PetitionCheckout

`0x376b` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L701) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L445)

[S→C encode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L220) · [S→C encode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L374) · Types referenced: [Petition_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-12#petition_struct-l2647) (shared), [Petition_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-11#petition_struct-l2749) (RoF2) · [Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L421)

### OP_PetitionCheckIn

`0x09d3` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L702) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L444)

[C→S decode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L223) · [C→S decode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L5105) · Types referenced: [Petition_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-11#petition_struct-l2749) (RoF2), [Petition_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-12#petition_struct-l2647) (shared) · [Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L420)

### OP_PetitionQue

`0x166c` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L703) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L448)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L423)

### OP_PetitionUnCheckout

`0x012c` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L704) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L454)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L426)

### OP_PetitionDelete

`0x381c` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L705) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L447)

[C→S decode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L221) · [C→S decode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L5094) · Types referenced: [PetitionDelete_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-11#petitiondelete_struct-l2743) (RoF2), [PetitionUpdate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-12#petitionupdate_struct-l2636) (shared) · [Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L422)

### OP_DeletePetition

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L706) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L152)

Direction and payload layout are undetermined in this index.

### OP_PetitionResolve

`0x4e42` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L707) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L450)

[C→S decode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L222) · [C→S decode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L5103) · Forwards to [OP_PetitionDelete](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Legacy-Login#op_petitiondelete) · [Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L425)

### OP_PDeletePetition

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L708) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L437)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L416)

### OP_PetitionBug

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L709) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L443)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L419)

### OP_PetitionRefresh

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L710) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L449)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L424)

### OP_PetitionCheckout2

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L711) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L446)

Direction and payload layout are undetermined in this index.

### OP_PetitionViewPetition

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L712)

Direction and payload layout are undetermined in this index.

### OP_SessionReady

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L715) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L539)

[Login input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/loginserver/client.cpp#L55)

### OP_Login

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L716) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L363)

[Login input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/loginserver/client.cpp#L60)

### OP_ServerListRequest

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L717) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L537)

[Login input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/loginserver/client.cpp#L71)

### OP_PlayEverquestRequest

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L718) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L462)

[Login input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/loginserver/client.cpp#L82)

### OP_PlayEverquestResponse

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L719) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L463)

Direction and payload layout are undetermined in this index.

### OP_ChatMessage

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L720) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L111)

[Login packet construction](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/loginserver/client.cpp#L120)

### OP_LoginAccepted

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L721) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L364)

Direction and payload layout are undetermined in this index.

### OP_ServerListResponse

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L722) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L538)

Direction and payload layout are undetermined in this index.

### OP_Poll

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L723) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L465)

Direction and payload layout are undetermined in this index.

### OP_EnterChat

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L724) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L189)

Direction and payload layout are undetermined in this index.

### OP_PollResponse

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L725) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L466)

Direction and payload layout are undetermined in this index.

### OP_RAWSessionRequest

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L728)

Direction and payload layout are undetermined in this index.

### OP_RAWSessionResponse

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L729)

Direction and payload layout are undetermined in this index.

### OP_RAWCombined

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L730)

Direction and payload layout are undetermined in this index.

### OP_RAWSessionDisconnect

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L731)

Direction and payload layout are undetermined in this index.

### OP_RAWKeepAlive

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L732)

Direction and payload layout are undetermined in this index.

### OP_RAWSessionStatRequest

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L733)

Direction and payload layout are undetermined in this index.

### OP_RAWSessionStatResponse

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L734)

Direction and payload layout are undetermined in this index.

### OP_RAWPacket

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L735)

Direction and payload layout are undetermined in this index.

### OP_RAWFragment

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L736)

Direction and payload layout are undetermined in this index.

### OP_RAWOutOfOrderAck

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L737)

Direction and payload layout are undetermined in this index.

### OP_RAWAck

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L738)

Direction and payload layout are undetermined in this index.

### OP_RAWAppCombined

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L739)

Direction and payload layout are undetermined in this index.

### OP_RAWOutOfSession

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L740)

Direction and payload layout are undetermined in this index.

### OP_Some3ByteHPUpdate

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L743) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L580)

Mapping comment: initial HP update for mobs

Direction and payload layout are undetermined in this index.

### OP_InitialHPUpdate

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L744) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L311)

Direction and payload layout are undetermined in this index.

### OP_UpdateAura

`0x1456` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L747) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L640)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L506)

### OP_RemoveTrap

`0x71da` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L748) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L498)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L448)

### OP_PickZoneWindow

`0x72d8` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L750) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L458)

Direction and payload layout are undetermined in this index.

### OP_PickZone

`0xaaba` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L751) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L457)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L430)

### OP_EvolveItem

`0x7cfb` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L754) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L192)

[S→C encode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L71) · [S→C encode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L1484) · Types referenced: [EvolveItemMessaging](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-06#evolveitemmessaging-l6588) (shared), [EvolveXPWindowSend](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-06#evolvexpwindowsend-l6593) (shared) · [Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L292)

### OP_TradeSkillRecipeInspect

`0x4f7e` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L756) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L628)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L497)

### OP_InvokeChangePetNameImmediate

`0x046d` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L763) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L320)

Direction and payload layout are undetermined in this index.

### OP_InvokeChangePetName

`0x4506` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L764) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L319)

Direction and payload layout are undetermined in this index.

### OP_ChangePetName

`0x5dab` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L765) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L106)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L244)

### OP_InvokeNameChangeImmediate

`0x4fe2` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L767) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L321)

Direction and payload layout are undetermined in this index.

### OP_InvokeNameChangeLazy

`0x2f2e` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L768) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L322)

Direction and payload layout are undetermined in this index.
