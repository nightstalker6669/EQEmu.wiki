[Protocol home](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Protocol) · [Opcode index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcode-Index) · [Layout index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layout-Index) · [Serialized formats](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Wire-Formats)

## Shared packet types · ZonePoints to ZoneUnavail_Struct

Fields are shown in declaration order. Unknown fields retain their source names.

### ZonePoints L2477

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2477-L2480)

Referenced by: [OP_SendZonepoints](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Zone-Entry#op_sendzonepoints)

- `uint32 count;`
- `struct ZonePoint_Entry zpe[0];` — Always add one extra to the end after all zonepoints

### ZoneServerInfo_Struct L3679

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 130 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L3679-L3683)

Referenced by: [OP_ZoneServerInfo](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-World#op_zoneserverinfo)

- `+0` `char ip[128];`
- `+128` `uint16 port;`

### ZoneUnavail_Struct L2488

Struct · Shared emulator type. Its presence here does not establish a RoF2 wire layout. · 24 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L2488-L2492)

Referenced by: [OP_ZoneUnavail](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-World#op_zoneunavail)

- `+0` `char zonename[16];`
- `+16` `int16 unknown[4];`
