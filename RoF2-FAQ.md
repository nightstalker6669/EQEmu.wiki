## What does a fresh install enable?

The matched **r47** server and PEQ seed start in **Rain of Fear (19)** for the May 10, 2013 RoF2 client. AAs through Rain of Fear are eligible when the character meets the usual requirements. Quest and mission prerequisites still apply.

Use the full PEQ dump only with a **new, empty database**. The standalone PEQ archive and the server’s bundled `database/full.sql` contain the same dump. Importing it into an existing database replaces tables and can destroy player data.

[RoF2 installation guide](https://github.com/nightstalker6669/EQEmu/blob/develop/docs/rof2/INSTALL.md) · [Matching r47 PEQ release](https://github.com/nightstalker6669/EQEmu-Database/releases/tag/peq-rof2-2026-11-29-default-era) · [Clean-install verification](https://github.com/nightstalker6669/EQEmu-Database/blob/3043f613b8a6b0a00bd0233564a39881cdd9712e/releases/peq-rof2-2026-11-29-default-era/FRESH-INSTALL-VERIFICATION.json)

## Which settings control AA expansion eligibility?

- `Expansion:CurrentExpansion` sets the current era. With `Expansion:UseCurrentExpansionAAOnly` enabled, ranks from later expansions are excluded. The r47 PEQ `default` ruleset ships with `19` and `true`, respectively.
- Player AA ranks also have to pass the character’s expansion mask. The r47 seed uses `World:ExpansionSettings = 524287` and `World:UseClientBasedExpansionSettings = false`. If client-based expansion settings are enabled, the player’s client version supplies its mask. Class, race, level and other rank requirements still apply.
- Check the ruleset actually loaded in the affected zone, especially on a customized server. A zone can load a named ruleset that inherits the defaults and overrides individual values. Authorized GMs can check it with `#rules current` and read a local value with `#rules get Expansion:CurrentExpansion`.

[AA expansion checks](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/aa.cpp#L1809-L1828) · [Player expansion mask](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L18024-L18032) · [Ruleset loading](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/rulesys.cpp#L257-L321)

## Where do I hire a mercenary?

In the **Plane of Knowledge**, use **Find** to look for **Guardian Vaehan** or **Guardian Drendle** with the **Human Mercenary Liaison** title. They are near each other in the stock r47 catalog at approximately X 948 and 904, Y 274. **Guardian Rirak**, the **Dwarf Mercenary Liaison**, is around X 566, Y 25. Check the subtitle. Ordinary guardians do not offer contracts, and the catalog contains another Guardian Drendle without the liaison title.

Interact with the liaison at close range to open the hiring window. Choose an offered mercenary and select **Hire**. Use the mercenary management window for contracts you already own, including stance changes and suspension. The choices reflect that liaison’s catalog, your client, and any applicable progression gates. The r47 default ruleset enables `Mercs:AllowMercs`, and stock Plane of Knowledge permits mercenaries. A customized ruleset or zone can restrict availability.

[Mercenary gameplay and rules](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/mercenary/README.md) · [Liaison offer checks](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L11314-L11344) · [r47 PEQ catalog](https://github.com/nightstalker6669/EQEmu-Database/releases/tag/peq-rof2-2026-11-29-default-era)
