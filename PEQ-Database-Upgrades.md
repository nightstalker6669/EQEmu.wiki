## Current release

The r47 full PEQ dump, including `database/full.sql` in the server ZIP, is for a **new, empty database only**. Fresh installs default to Rain of Fear. Importing the full dump over an existing database replaces tables and can destroy player data. Keep your existing database, quests and configuration with their matched server release.

[EQEmu r47](https://github.com/nightstalker6669/EQEmu/releases/tag/rof2-ci-r47-a1-d7ac36f9b3a6) · [Matching PEQ release](https://github.com/nightstalker6669/EQEmu-Database/releases/tag/peq-rof2-2026-11-29-default-era) · [RoF2 installation guide](https://github.com/nightstalker6669/EQEmu/blob/develop/docs/rof2/INSTALL.md)

## Historical upgrade from Field of Scale r26 to Rathe r2

This specific managed-volume upgrade was verified on **EverForge 0.3.0 with Linux amd64 Docker Compose**. The workflow backed up the existing installation, stopped all writers and applied the guarded Rathe migration and managed-volume marker. It then installed the matched server and applied the eight Rathe quest files separately, preserving 52 existing managed quest files. Windows verification covered CI build, tests and published packages. The historical contract identifies the supported starting state and prerequisites.

[Rathe upgrade contract](https://github.com/nightstalker6669/EQEmu-Database/blob/507facf847cb110528126a932e013035ca584bf7/migrations/rathe/UPGRADE-CONTRACT.json) · [EverForge verification scope](https://github.com/nightstalker6669/EQEmu/blob/develop/docs/rof2/EVERFORGE.md#validation-and-scope)

## In development

A general in-place PEQ upgrade path and EverForge integration are in development. The planned workflow will check the installed version against a supported starting state, require a backup and stopped writers, and apply ordered migrations while retaining player data and private configuration. It will verify the target database before pairing it with the matching server and quest content. Supported starting releases, exact steps and recovery procedures will be documented after verification.
