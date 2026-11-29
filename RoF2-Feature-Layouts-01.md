[Protocol home](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Protocol) · [Opcode index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcode-Index) · [Layout index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layout-Index) · [Serialized formats](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Wire-Formats)

## Feature layout helpers · Part 1

Fields are shown in declaration order. Unknown fields retain their source names.

### Action L13

Struct · Feature serializer or helper declaration. Confirm payload shape in its read and write routines. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/fellowship/rof2_wire.h#L13)

- `uint32_t action{}, target_id{}, fellowship_hint{}, kit{};`
- `std::string motd;`

### Kit L14

Struct · Feature serializer or helper declaration. Confirm payload shape in its read and write routines. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/fellowship/rof2_wire.h#L14)

- `uint32_t id{}, description_id{};`
- `std::string name;`
- `bool usable{};`

### NativeCampfireMetadata L18

Struct · Feature serializer or helper declaration. Confirm payload shape in its read and write routines. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/fellowship/rof2_wire.h#L18)

- `uint32_t timestamp{}, second_timestamp{};`

### Trailer L9

Struct · Feature serializer or helper declaration. Confirm payload shape in its read and write routines. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/fungal_item_operation_wire.h#L9-L10)

- `uint32_t magic=Magic,version=1;`
- `uint64_t run=0,outcome=0;`
- `uint32_t accepted=0,recipient=0;`

### ListEntry L41

Struct · Feature serializer or helper declaration. Confirm payload shape in its read and write routines. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/guild_banner_wire.h#L41-L46)

- `uint32_t id;`
- `std::string_view name;`
- `uint32_t description_id;`
- `bool usable;`

### ListRequest L25

Struct · Feature serializer or helper declaration. Confirm payload shape in its read and write routines. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/guild_banner_wire.h#L25-L29)

- `uint32_t guild_hint;`
- `bool usable_only;`
- `uint32_t filter;`

### PlantRequest L31

Struct · Feature serializer or helper declaration. Confirm payload shape in its read and write routines. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/guild_banner_wire.h#L31-L39)

- `uint32_t banner_id;`
- `float y;`
- `float x;`
- `float z;`
- `bool new_selection;`
- `bool save_settings;`
- `uint8_t additional_action;`

### Action L9

Enum · Feature serializer or helper declaration. Confirm payload shape in its read and write routines. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/housing/escrow_wire.h#L9)

- `Deposit=0`
- `Withdraw=1`
- `SelectUpkeep=2`
- `AddDay=3`
- `AddWeek=4`
- `WithdrawAll=7`

### Message L11

Struct · Feature serializer or helper declaration. Confirm payload shape in its read and write routines. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/housing/escrow_wire.h#L11-L17)

- `uint32_t action{},estate_id{},component_id{};`
- `std::string first,second;`
- `uint8_t response_flag{};`
- `uint32_t opaque_word{};`
- `std::vector<Value> values;`

### Value L10

Struct · Feature serializer or helper declaration. Confirm payload shape in its read and write routines. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/housing/escrow_wire.h#L10)

- `int32_t type{},subtype{};`
- `int64_t amount{};`

### CostComponent L26

Struct · Feature serializer or helper declaration. Confirm payload shape in its read and write routines. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/housing/estate_wire.h#L26)

- `uint32_t id{};`
- `std::vector<CostValue> values;`

### CostScheme L27

Struct · Feature serializer or helper declaration. Confirm payload shape in its read and write routines. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/housing/estate_wire.h#L27)

- `uint32_t id{};`
- `std::vector<CostComponent> components;`

### CostValue L25

Struct · Feature serializer or helper declaration. Confirm payload shape in its read and write routines. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/housing/estate_wire.h#L25)

- `int32_t type_id{};`
- `uint32_t subtype_id{};`
- `int64_t amount{};`

### Definition L16

Struct · Feature serializer or helper declaration. Confirm payload shape in its read and write routines. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/housing/estate_wire.h#L16-L24)

- `uint32_t id{}, area_id{}, purchase_scheme{}, upkeep_scheme{}, max_items{}, max_non_estate_items{}, max_children{}, zone_id{}, dynamic_zone_id{}, type{}, group_id{};`
- `std::string address;`
- `uint32_t icon{}, max_npc_items{};`
- `std::array<float,3> switch_coordinates{};`
- `float switch_heading{};`
- `std::vector<uint32_t> children;`

### EscrowBalance L34

Struct · Feature serializer or helper declaration. Confirm payload shape in its read and write routines. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/housing/estate_wire.h#L34)

- `uint32_t currency_key{};`
- `double balance{};`

### EstateSnapshot L35

Struct · Feature serializer or helper declaration. Confirm payload shape in its read and write routines. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/housing/estate_wire.h#L35-L44)

- `uint32_t estate_id{}, static_id{}, parent_id{}, definition_id{}, guild_id{0xffffffff}, fellowship_id{};`
- `std::string owner_name, owner_handle;`
- `uint32_t default_permission_level{};`
- `std::string dynamic_name;`
- `std::vector<uint32_t> children;`
- `std::vector<EscrowBalance> escrow;`
- `uint32_t default_upkeep_component{}, expiry_time{};`
- `uint8_t voting_opted_out{};`

### Inspection L28

Struct · Feature serializer or helper declaration. Confirm payload shape in its read and write routines. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/housing/estate_wire.h#L28-L33)

- `uint32_t estate_id{}, definition_id{}, parent_id{}, guild_id{0xffffffff}, fellowship_id{};`
- `uint8_t type{};`
- `std::array<std::string,4> strings{};` — context, display name, owner name, owner handle
- `std::array<uint32_t,4> opaque_tail{};`

### PlotSearchRequest L49

Struct · Feature serializer or helper declaration. Confirm payload shape in its read and write routines. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/housing/estate_wire.h#L49-L52)

- `uint32_t mode{},context{};`
- `std::string owner_query;`
- `std::array<uint8_t,NeighborhoodWire::SearchSize> source{};` — Includes opaque native filters/padding.

### PlotSearchRow L45

Struct · Feature serializer or helper declaration. Confirm payload shape in its read and write routines. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/housing/estate_wire.h#L45-L48)

- `uint32_t numeric_icon_value{}, type{}, estate_id{};`
- `std::array<std::string,2> strings{};` — Native fourth/second columns; names unresolved.

### PurchaseRequest L60

Struct · Feature serializer or helper declaration. Confirm payload shape in its read and write routines. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/housing/estate_wire.h#L60-L65)

- `uint32_t estate_id{}, sentinel_a{}, sentinel_b{}, price_component{}, upkeep_component{}, client_cached_guild_roster_count{};`
- `std::array<uint8_t,160> reserved{};`
- `std::array<uint8_t,3> flags{};`
- `uint8_t padding{};`

### VotingOptOutRequest L53

Struct · Feature serializer or helper declaration. Confirm payload shape in its read and write routines. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/housing/estate_wire.h#L53)

- `uint32_t estate_id{};`
- `bool opted_out{};`

### Writer L69

Class · Feature serializer or helper declaration. Confirm payload shape in its read and write routines. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/housing/estate_wire.h#L69-L87)

- `std::vector<uint8_t> bytes;`

### Bank L8

Struct · Feature serializer or helper declaration. Confirm payload shape in its read and write routines. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/housing/guild_trophy_wire.h#L8)

- `std::array<uint32_t,4> ids{UINT32_MAX,UINT32_MAX,UINT32_MAX,UINT32_MAX};`
- `std::array<int32_t,4> tiers{};`

### OptIn L12

Struct · Feature serializer or helper declaration. Confirm payload shape in its read and write routines. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/housing/guild_trophy_wire.h#L12)

- `bool enabled=false;`
- `std::string name;`

### ActorQuery L9

Struct · Feature serializer or helper declaration. Confirm payload shape in its read and write routines. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/housing/interaction_wire.h#L9)

- `uint32_t estate_id{},item_id{};`

### HouseSwap L14

Struct · Feature serializer or helper declaration. Confirm payload shape in its read and write routines. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/housing/interaction_wire.h#L14)

- `ActorQuery current,replacement;`

### Query L8

Struct · Feature serializer or helper declaration. Confirm payload shape in its read and write routines. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/housing/interaction_wire.h#L8)

- `QueryProfile profile{QueryProfile::List};`
- `PlacementWire::Source source;`
- `std::array<uint32_t,2> mouse{};`
- `uint32_t opaque760{};`

### QueryProfile L7

Enum · Feature serializer or helper declaration. Confirm payload shape in its read and write routines. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/housing/interaction_wire.h#L7)

- `List`
- `ActorRightClick`

### Packets L6

Struct · Feature serializer or helper declaration. Confirm payload shape in its read and write routines. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/housing/item_list_wire.h#L6)

- `Bytes list;`
- `std::vector<Bytes> deltas;`

### Metadata L29

Struct · Feature serializer or helper declaration. Confirm payload shape in its read and write routines. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/housing/item_wire.h#L29-L57)

- `uint32_t placeable = 0;`
- `uint8_t ignore_collisions = 0;`
- `uint32_t placement_type = static_cast<uint32_t>(PlacementType::Floor);`
- `uint32_t definition_id = 0;`
- `float scale_min = 0;`
- `float scale_max = 0;`
- `uint32_t upkeep_id = 0;`
- `int32_t max_per_estate = 0;`
- `std::string housepet_filename;`
- `bool interactive = false;`
- `uint32_t trophy_benefit_id = 0xffffffff;`
- `bool disable_rotation = false;`
- `bool disable_free_placement = false;`
- `uint32_t respawn_interval = 0;`
- `float default_scale = 0;`
- `float default_heading = 0;`
- `float default_pitch = 0;`
- `float default_roll = 0;`
- `std::vector<uint32_t> socket_subclasses;`
- `bool collectible = false;`
- `bool no_destroy = false;`
- `bool marketplace = false;`
- `bool no_zone = false;`
- `uint32_t maker_id = 0;`
- `bool no_ground = false;`
- `std::vector<uint32_t> estate_ids;`
- `bool instance_placeable = true;`
