[Protocol home](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Protocol) · [Opcode index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcode-Index) · [Layout index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layout-Index) · [Serialized formats](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Wire-Formats)

## Feature layout helpers · Part 2

Fields are shown in declaration order. Unknown fields retain their source names.

### PlacementType L25

Enum · Feature serializer or helper declaration. Confirm payload shape in its read and write routines. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/housing/item_wire.h#L25)

- `Floor = 0`
- `Wall = 1`
- `Ceiling = 2`

### Reader L73

Struct · Feature serializer or helper declaration. Confirm payload shape in its read and write routines. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/housing/item_wire.h#L73-L90)

- `const uint8_t *data;`
- `size_t size;`
- `size_t offset = 0;`
- `bool valid = true;`

### ItemOperation L15

Struct · Feature serializer or helper declaration. Confirm payload shape in its read and write routines. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/housing/layout_wire.h#L15-L20)

- `uint32_t source_estate_id=0,native_item_id=0,quantity=0,target_estate_id=0;`

### Load L31

Struct · Feature serializer or helper declaration. Confirm payload shape in its read and write routines. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/housing/layout_wire.h#L31)

- `uint32_t yard_estate_id=0,house_estate_id=0;`
- `std::vector<Operation> operations;`

### PlacementOperation L21

Struct · Feature serializer or helper declaration. Confirm payload shape in its read and write routines. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/housing/layout_wire.h#L21-L29)

- `std::string guid;`
- `uint8_t source_kind=0;`
- `std::array<uint16_t,3> source_slots{};` — Compact ItemPtr location; ffff is -1.
- `uint32_t source_estate_id=0,native_item_id=0;`
- `std::array<float,7> heading_pitch_roll_scale_x_y_z{};`
- `uint32_t target_estate_id=0;`

### GoRequest L52

Struct · Feature serializer or helper declaration. Confirm payload shape in its read and write routines. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/housing/neighborhood_wire.h#L52-L56)

- `uint32_t selected_id = 0;`
- `uint32_t sentinel = 0xffffffff;`
- `uint32_t reserved = 0;`

### Row L30

Struct · Feature serializer or helper declaration. Confirm payload shape in its read and write routines. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/housing/neighborhood_wire.h#L30-L38)

- `uint32_t id = 0;`
- `std::string name;`
- `uint32_t guild_id = NoGuild;`
- `uint32_t player_plots = 0;`
- `uint32_t used_player_plots = 0;`
- `uint32_t guild_plots = 0;`
- `uint32_t used_guild_plots = 0;`

### SearchRequest L40

Struct · Feature serializer or helper declaration. Confirm payload shape in its read and write routines. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/housing/neighborhood_wire.h#L40-L50)

- `uint32_t mode = 0;` — 0 search/My Plots; 1 My Items; 2 selected-row owners.
- `uint32_t context_or_selected_id = 0;`
- `uint32_t reserved = 0;`
- `std::string neighborhood_name;`
- `std::string player_name;`
- `std::string guild_name;`
- `uint8_t flag220 = 0;`
- `uint8_t flag221 = 0;`
- `std::array<uint8_t, 2> padding{};` — Semantics unknown; preserve rather than infer.

### Wire L7

Struct · Feature serializer or helper declaration. Confirm payload shape in its read and write routines. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/housing/ownership_transfer_wire.h#L7)

- `uint32_t native_plot_id=0;`
- `std::string target_name;`
- `std::array<uint8_t,EstateWire::PurchaseSize> source{};`

### Member L11

Struct · Feature serializer or helper declaration. Confirm payload shape in its read and write routines. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/housing/permission_wire.h#L11)

- `std::string name;`
- `uint32_t group{};`

### Snapshot L12

Struct · Feature serializer or helper declaration. Confirm payload shape in its read and write routines. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/housing/permission_wire.h#L12-L16)

- `uint32_t estate_id{};`
- `std::array<uint32_t,7> masks=NativeDefaults;`
- `std::vector<Member> members;`

### Actor L45

Struct · Feature serializer or helper declaration. Confirm payload shape in its read and write routines. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/housing/placement_wire.h#L45-L50)

- `std::string model,guid;`
- `uint8_t is_npc{};`
- `float npc_height{};`
- `uint32_t record_num{},estate_id{},item_id{};`
- `std::array<float,7> scale_heading_pitch_roll_y_x_z{1,0,0,0,0,0,0};`
- `uint8_t ignore_collisions{},disable_rotation{},disable_free{};`
- `uint32_t placement_type{};`
- `std::array<float,6> min_max_default_scale_heading_pitch_roll{1,1,1,0,0,0};`
- `uint32_t light_type{};`

### Begin L25

Struct · Feature serializer or helper declaration. Confirm payload shape in its read and write routines. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/housing/placement_wire.h#L25-L29)

- `Source source;`
- `uint32_t action{1};`
- `uint8_t inventory_source{};`
- `std::array<uint8_t,3> padding{};`
- `std::array<uint32_t,2> trailing{};`

### Commit L30

Struct · Feature serializer or helper declaration. Confirm payload shape in its read and write routines. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/housing/placement_wire.h#L30-L34)

- `Source source;`
- `std::array<float,7> transform{0,0,0,1,0,0,0};` — heading,pitch,roll,scale,position3; axis names unresolved.
- `std::array<float,3> vector_a{},vector_b{};` — Native collision-box extents/center; caller validates authoritative geometry.

### Preview L51

Struct · Feature serializer or helper declaration. Confirm payload shape in its read and write routines. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/housing/placement_wire.h#L51-L56)

- `Actor actor;`
- `uint8_t source_kind{};`
- `std::array<int16_t,3> source_slots{33,-1,-1};`
- `std::array<uint8_t,3> flags{};`
- `std::array<uint32_t,3> words{};`
- `std::vector<std::pair<uint32_t,uint32_t>> region_results;` — KEY(regionID),RESULT(0 permits).
- `std::pair<uint32_t,uint32_t> fallback{};` — KEY(zone estate),RESULT. Not permission authority.

### Source L10

Struct · Feature serializer or helper declaration. Confirm payload shape in its read and write routines. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/housing/placement_wire.h#L10-L15)

- `std::array<uint8_t,18> guid{};`
- `std::array<uint8_t,2> padding{};`
- `std::array<uint32_t,3> location{};`
- `uint32_t estate_id{},item_id{},opaque{};`

### Request L8

Struct · Feature serializer or helper declaration. Confirm payload shape in its read and write routines. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/housing/plot_find_wire.h#L8)

- `uint32_t estate_id=0;`

### Region L11

Struct · Feature serializer or helper declaration. Confirm payload shape in its read and write routines. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/housing/region_wire.h#L11-L16)

- `uint32_t id{};`
- `std::array<float,16> matrix{};` — Affine row matrix, native translation Y/X/Z at12/13/14.
- `std::array<float,3> opaque_vector{};`
- `std::array<uint32_t,2> opaque_ids{0xffffffff,0xffffffff};`

### Writer L18

Struct · Feature serializer or helper declaration. Confirm payload shape in its read and write routines. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/housing/region_wire.h#L18-L22)

- `std::vector<uint8_t> bytes;`

### Request L9

Struct · Feature serializer or helper declaration. Confirm payload shape in its read and write routines. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/housing/sale_wire.h#L9)

- `uint32_t estate_id=0;`
- `uint8_t padding=0;`

### Anchor L59

Struct · Feature serializer or helper declaration. Confirm payload shape in its read and write routines. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/housing/trophy_anchor_wire.h#L59-L64)

- `std::string caster;`
- `std::array<uint32_t,5> words{0,0xffffffff,0xffffffff,0xffffffff,0xffffffff};`

### Benefits L41

Struct · Feature serializer or helper declaration. Confirm payload shape in its read and write routines. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/housing/trophy_anchor_wire.h#L41-L45)

- `uint32_t enabled=0;`
- `std::array<uint32_t,Slots> ids=[] {std::array<uint32_t,Slots> a{};a.fill(EmptyBenefit);return a;}();`
- `std::array<int32_t,Slots> tiers=[] {std::array<int32_t,Slots> a{};a.fill(-1);return a;}();`

### Selection L32

Struct · Feature serializer or helper declaration. Confirm payload shape in its read and write routines. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/housing/trophy_anchor_wire.h#L32)

- `uint32_t slot=0,benefit_id=EmptyBenefit;`
- `int32_t tier=-1;`

### Row L14

Struct · Feature serializer or helper declaration. Confirm payload shape in its read and write routines. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/mercenary/rof2_wire.h#L14-L19)

- `std::array<uint32_t,9> values{};` — template/type/subtype, gold costs, status, alternate costs/type
- `uint8_t unknown36{};`
- `int32_t time_left{};`
- `uint32_t command{}, selected_stance{}, unknown53{};`
- `uint8_t unknown57{};`
- `std::string name;`
- `std::vector<Stance> stances;`

### Stance L13

Struct · Feature serializer or helper declaration. Confirm payload shape in its read and write routines. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/mercenary/rof2_wire.h#L13)

- `uint32_t index{}, id{};`

### CatalogueHeader L33

Struct · Feature serializer or helper declaration. Confirm payload shape in its read and write routines. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/rof2_monster_task_wire.h#L33-L37)

- `uint32_t task_id;`
- `std::array<uint32_t, 3> opaque_fields{};`
- `bool selection_locked = false;`

### Role L39

Struct · Feature serializer or helper declaration. Confirm payload shape in its read and write routines. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/rof2_monster_task_wire.h#L39-L46)

- `uint32_t template_id;`
- `uint32_t minimum;`
- `uint32_t maximum;`
- `uint32_t opaque_0c;`
- `bool available;`
- `std::string_view name;`

### SelectionResult L23

Enum · Feature serializer or helper declaration. Confirm payload shape in its read and write routines. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/rof2_monster_task_wire.h#L23-L31)

- `Selected = 0`
- `Ineligible = 1`
- `UnknownFailure = 2`
- `Unavailable = 3`
- `Locked = 4`
- `AlreadySelected = 5`
- `InsideOtherMission = 6`

### Equipment L21

Struct · Feature serializer or helper declaration. Confirm payload shape in its read and write routines. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/shroud/wire.h#L21)

- `uint32_t item_id{};`
- `std::string name;`

### PreviewAbility L41

Struct · Feature serializer or helper declaration. Confirm payload shape in its read and write routines. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/shroud/wire.h#L41)

- `uint32_t rank_id, title_sid;`
