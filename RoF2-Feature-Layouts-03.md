[Protocol home](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Protocol) · [Opcode index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcode-Index) · [Layout index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layout-Index) · [Serialized formats](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Wire-Formats)

## Feature layout helpers · Part 3

Fields are shown in declaration order. Unknown fields retain their source names.

### RankPresentation L22

Struct · Feature serializer or helper declaration. Confirm payload shape in its read and write routines. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/shroud/wire.h#L22)

- `uint32_t rank_id{}, current{}, maximum{}, total_cost{};`

### Template L23

Struct · Feature serializer or helper declaration. Confirm payload shape in its read and write routines. · Size not derived · [source](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/shroud/wire.h#L23-L40)

- `uint32_t id{},progression{},branch{},level{},race{},class_id{},gender{},hp{},mana{},endurance{},stat{},unlock_xp{};`
- `std::string name,description,progression_name,branch_name;`
- `uint32_t content_version{1}, monster_points{};`
- `bool verified{},test_only{true};`
- `std::string evidence_ref,entitlement_key;`
- `std::array<uint32_t,7> attributes{};`
- `std::array<uint32_t,NativeStatCount> native_stats{};`
- `bool has_native_stats{},has_native_resources{},resource_maxima{};`
- `float model_size{};`
- `std::vector<uint32_t> abilities,ability_names,free_abilities;`
- `std::vector<Equipment> equipment;`
- `std::vector<RankPresentation> rank_presentations;`
