[Protocol home](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Protocol) · [Opcode index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcode-Index) · [Layout index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layout-Index) · [Serialized formats](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Wire-Formats)

## RoF2 patch layouts · Surname_Struct to TintProfile

Fields are shown in declaration order. Unknown fields retain their source names.

### Surname_Struct L1888

Struct · Source-defined layout · 100 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L1888-L1894)

- `+0` `char name[64];`
- `+64` `uint32 unknown0064;`
- `+68` `char lastname[32];`

### SuspendMercenary_Struct L5400

Struct · Source-defined layout · 1 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L5400-L5403)

- `+0` `uint8 SuspendMerc;` — Seen 30 (48) for suspending or unsuspending

### SuspendMercenaryResponse_Struct L5406

Struct · Source-defined layout · 4 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L5406-L5409)

- `+0` `uint32 SuspendTime;` — Unix Timestamp - Seen a9 11 78 4f

### SwapSpell_Struct L714

Struct · Source-defined layout · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L714-L718)

- `+0` `uint32 from_slot;`
- `+4` `uint32 to_slot;`

### TargetReject_Struct L1325

Struct · Source-defined layout · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L1325-L1327)

- `+0` `uint8 unknown00[12];`

### TaskActivity_Struct L4150

Struct · Source-defined layout · Inactive example · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4150-L4173)

- `uint32 TaskSequenceNumber;`
- `uint32 unknown2;`
- `uint32 TaskID;`
- `uint32 ActivityID;`
- `uint32 unknown3;`
- `uint32 ActivityType;`
- `uint32 Optional;`
- `uint8 unknown5;`
- `char Text1[1];` — Variable length - Null terminated
- `uint32 Text2Len;` — Lenth of the following string
- `char Text2[1];` — Variable length - not Null terminated
- `uint32 GoalCount;`
- `uint32 String1Len;` — Lenth of the following string - Seen 2
- `char String1[1];` — Numeric String - Seen "-1" - not Null terminated
- `uint32 String2Len;` — Lenth of the following string - Seen 2
- `char String2[1];` — Numeric String - Seen "-1" - not Null terminated
- `char ZoneIDString1[1];` — Numeric String - Seen "398" - Null terminated
- `uint32 unknown7;` — Seen 0
- `char Text3[1];` — Variable length - Null terminated
- `uint32 DoneCount;`
- `uint8 unknown9;` — Seen 1
- `char ZoneIDString2[1];` — Numeric String - Seen "398" - Null terminated

### TaskActivityComplete_Struct L4310

Struct · Source-defined layout · 24 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4310-L4317)

- `+0` `uint32 TaskIndex;`
- `+4` `uint32 unknown2;` — 0x00000002
- `+8` `uint32 unknown3;`
- `+12` `uint32 ActivityID;`
- `+16` `uint32 unknown4;` — 0x00000001
- `+20` `uint32 unknown5;` — 0x00000001

### TaskActivityData1_Struct L4286

Struct · Source-defined layout · 20 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4286-L4292)

- `+0` `uint32 GoalCount;`
- `+4` `uint32 unknown1;` — 0xffffffff
- `+8` `uint32 unknown2;` — 0xffffffff
- `+12` `uint32 ZoneID;` — seen 0x36
- `+16` `uint32 unknown3;`

### TaskActivityHeader_Struct L4275

Struct · Source-defined layout · 32 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4275-L4284)

- `+0` `uint32 TaskSequenceNumber;`
- `+4` `uint32 unknown2;` — Seen 0x00000002
- `+8` `uint32 TaskID;`
- `+12` `uint32 ActivityID;`
- `+16` `uint32 unknown3;`
- `+20` `uint32 ActivityType;`
- `+24` `uint32 Optional;`
- `+28` `uint32 unknown5;`

### TaskActivityShort_Struct L4300

Struct · Source-defined layout · 28 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4300-L4308)

- `+0` `uint32 TaskSequenceNumber;`
- `+4` `uint32 unknown2;` — Seen 0x00000002
- `+8` `uint32 TaskID;`
- `+12` `uint32 ActivityID;`
- `+16` `uint32 unknown3;`
- `+20` `uint32 ActivityType;` — 0xffffffff for the short packet
- `+24` `uint32 unknown4;`

### TaskActivityTrailer_Struct L4294

Struct · Source-defined layout · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4294-L4297)

- `+0` `uint32 DoneCount;`
- `+4` `uint32 unknown1;` — Seen 1

### TaskComplete_Struct L4321

Struct · Source-defined layout · Inactive example · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4321-L4324)

- `uint32 unknown00;` — 0x00000000
- `uint32 unknown04;` — 0x00000002

### TaskDescription_Struct L4115

Struct · Source-defined layout · Inactive example · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4115-L4134)

- `uint32 activity_count;` — not right.
- `uint32 taskid;`
- `uint8 unk;`
- `uint32 id3;`
- `uint32 unknown13;`
- `char name[1];` — variable length, 0 terminated
- `uint32 unknown18;`
- `uint32 unknown22;`
- `uint32 unknown26;`
- `char desc[1];` — variable length, 0 terminated
- `uint32 reward_count;` — not sure
- `uint8 unknown31;`
- `uint32 unknown31;`
- `uint32 unknown35;`
- `uint16 unknown39;`
- `char reward_link[1];` — variable length, 0 terminated
- `uint32 unknown43;` — maybe crystal count?

### TaskDescriptionData1_Struct L4255

Struct · Source-defined layout · 12 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4255-L4259)

- `+0` `uint32 Duration;`
- `+4` `uint32 unknown2;`
- `+8` `uint32 StartTime;`

### TaskDescriptionData2_Struct L4261

Struct · Source-defined layout · 14 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4261-L4267)

- `+0` `uint32 RewardCount;`
- `+4` `uint32 unknown1;`
- `+8` `uint32 unknown2;`
- `+12` `uint16 unknown3;`

### TaskDescriptionHeader_Struct L4247

Struct · Source-defined layout · 17 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4247-L4253)

- `+0` `uint32 SequenceNumber;` — The order the tasks appear in the journal. 0 for first task, 1 for second, etc.
- `+4` `uint32 TaskID;`
- `+8` `uint32 unknown2;`
- `+12` `uint32 unknown3;`
- `+16` `uint8 unknown4;`

### TaskDescriptionTrailer_Struct L4269

Struct · Source-defined layout · 5 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4269-L4273)

- `+0` `uint32 Points;`
- `+4` `uint8 has_reward_selection;`

### TaskHistory_Struct L4180

Struct · Source-defined layout · Inactive example · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4180-L4183)

- `uint32 completed_count;`
- `TaskHistoryEntry_Struct entries[0];`

### TaskHistoryEntry_Struct L4175

Struct · Source-defined layout · Inactive example · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4175-L4179)

- `uint32 task_id;`
- `char name[1];`
- `uint32 completed_time;`

### TaskHistoryReplyData1_Struct L4336

Struct · Source-defined layout · 4 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4336-L4338)

- `+0` `uint32 ActivityType;`

### TaskHistoryReplyData2_Struct L4340

Struct · Source-defined layout · 20 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4340-L4346)

- `+0` `uint32 GoalCount;`
- `+4` `uint32 unknown04;` — 0xffffffff
- `+8` `uint32 unknown08;` — 0xffffffff
- `+12` `uint32 ZoneID;`
- `+16` `uint32 unknown16;`

### TaskHistoryReplyHeader_Struct L4331

Struct · Source-defined layout · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4331-L4334)

- `+0` `uint32 TaskID;`
- `+4` `uint32 ActivityCount;`

### TaskHistoryRequest_Struct L4327

Struct · Source-defined layout · 4 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4327-L4329)

- `+0` `uint32 TaskIndex;` — This is the sequence the task was sent in the Completed Tasks packet.

### TaskMemberList_Struct L4137

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4137-L4146)

- `uint32 gopher_id;`
- `uint32 unknown04;`
- `uint32 member_count;` — 1 less than the number of members
- `char list_pointer[0];`

### TempMerchantList L4031

Struct · Source-defined layout · 20 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L4031-L4037)

- `+0` `uint32 npcid;`
- `+4` `uint32 slot;`
- `+8` `uint32 item;`
- `+12` `uint32 charges;` — charges/quantity
- `+16` `uint32 origslot;`

### Texture_Struct L205

Struct · Source-defined layout · 20 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L205-L212)

Referenced by: [OP_ZoneSpawns](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcodes-Zone-Entry#op_zonespawns)

- `+0` `uint32 Material;`
- `+4` `uint32 Unknown1;`
- `+8` `uint32 EliteMaterial;`
- `+12` `uint32 HeroForgeModel;`
- `+16` `uint32 Material2;` — Same as material?

### TimeOfDay_Struct L2241

Struct · Source-defined layout · 8 B (packed declaration) · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2241-L2249)

- `+0` `uint8 hour;`
- `+1` `uint8 minute;`
- `+2` `uint8 day;`
- `+3` `uint8 month;`
- `+4` `uint16 year;`
- `+6` `uint16 unknown0016;` — Placeholder

### Tint_Struct L170

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L170-L181)

- [Tint_Struct anonymous union at L172](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-14#tint_struct-anonymous-union-at-l172-l172)

### Tint_Struct anonymous union at L172 L172

Union · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L172-L180)

- [Anonymous struct at L173](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-02#anonymous-struct-at-l173-l173)
- `uint32 Color;`

### TintProfile L183

Struct · Source-defined layout · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L183-L199)

- [TintProfile anonymous union at L185](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-15#tintprofile-anonymous-union-at-l185-l185)
