## Current release

The r47 full PEQ dump, including `database/full.sql` in the server ZIP, is for a **new, empty database only**. Fresh installs default to Rain of Fear. Importing the full dump over an existing database replaces tables and can destroy player data. For a supported existing r46 installation, use the upgrade package below.

[EQEmu r47](https://github.com/nightstalker6669/EQEmu/releases/tag/rof2-ci-r47-a1-d7ac36f9b3a6) · [Matching PEQ release](https://github.com/nightstalker6669/EQEmu-Database/releases/tag/peq-rof2-2026-11-29-default-era) · [RoF2 installation guide](https://github.com/nightstalker6669/EQEmu/blob/develop/docs/rof2/INSTALL.md)

## Standalone MariaDB upgrade from r46 to r47

Use this package with an existing database from the [r46 Xorbb Partisan PEQ release](https://github.com/nightstalker6669/EQEmu-Database/releases/tag/peq-rof2-2026-11-28-xorbb-partisan) and the matched r47 runtime. The runner was verified on MariaDB 10.11.19. It preserves player data, custom content, and all rule values by default. The optional `--rule-policy rof-defaults` changes the shipped default era from 9 to 19 only if its preconditions match. Custom rulesets and their overrides are preserved.

[Upgrade ZIP](https://github.com/nightstalker6669/EQEmu-Database/releases/download/peq-rof2-2026-11-29-default-era/PEQ-RoF2-upgrade-r46-to-r47.zip) · [ZIP checksum](https://github.com/nightstalker6669/EQEmu-Database/releases/download/peq-rof2-2026-11-29-default-era/PEQ-RoF2-upgrade-r46-to-r47.zip.sha256)

Verify the ZIP with `sha256sum -c PEQ-RoF2-upgrade-r46-to-r47.zip.sha256`, extract it, and check the extracted files with `sha256sum -c SHA256SUMS`. Use Python 3, a MariaDB client, and a private client options file. Substitute your actual database name and options-file path. Use `--native-baseline r46` only when you know the database came from the published r46 seed and has no EverForge ready marker.

```sh
manifest_sha=b791e91f07592b751f0d2728e626ff5a7310da92e6c6789ee1c87b42eb230fb9
python3 upgrade.py plan --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --defaults-file /secure/peq-client.cnf \
  --database peq_full --native-baseline r46
```

Proceed when the plan reports `ready`. Stop all database writers, including the server and any editors, and verify a restorable backup of the database, server files, and configuration.

```sh
python3 upgrade.py apply --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --defaults-file /secure/peq-client.cnf \
  --database peq_full --native-baseline r46 --writers-stopped --backup-confirmed
```

If you select the optional policy, pass it to both commands. Run the same plan again after applying, or after an interruption, to check the recorded outcome. Keep writers stopped until the matched r47 runtime and required resources are installed and validated. The package README covers blocked plans and recovery.

## Historical upgrade from Field of Scale r26 to Rathe r2

This specific managed-volume upgrade was verified on **EverForge 0.3.0 with Linux amd64 Docker Compose**. The workflow backed up the existing installation, stopped all writers and applied the guarded Rathe migration and managed-volume marker. It then installed the matched server and applied the eight Rathe quest files separately, preserving 52 existing managed quest files. Windows verification covered CI build, tests and published packages. The historical contract identifies the supported starting state and prerequisites.

[Rathe upgrade contract](https://github.com/nightstalker6669/EQEmu-Database/blob/507facf847cb110528126a932e013035ca584bf7/migrations/rathe/UPGRADE-CONTRACT.json) · [EverForge verification scope](https://github.com/nightstalker6669/EQEmu/blob/develop/docs/rof2/EVERFORGE.md#validation-and-scope)

## EverForge integration

The managed r46-to-r47 procedure has passed Linux amd64 Compose verification. The versioned public image and Docker instructions are pending registry verification.
