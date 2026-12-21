## Current release

The r74 full PEQ dump, including `database/full.sql` in the server ZIP, is for a **new, empty database only**. Fresh installs default to Rain of Fear. Importing the dump over a populated database can replace tables and destroy player data. For a compatible r73 installation, follow the two-phase upgrade below.

[EQEmu r74](https://github.com/nightstalker6669/EQEmu/releases/tag/rof2-ci-r74-a1-4826ea8ed285) · [Matching PEQ release](https://github.com/nightstalker6669/EQEmu-Database/releases/tag/peq-rof2-2026-12-20-hot-tier2-through-tier4) · [RoF2 installation guide](https://github.com/nightstalker6669/EQEmu/blob/develop/docs/rof2/INSTALL.md)

## Two-phase House of Thule Tier 2–4 upgrade from r73 to r74

This upgrade adds House of Thule Tier 2–4 raid progression. The schema helper prepares the Tier 2 and late-raid receipt tables and their recording routines. The existing v2 runner applies the catalog and records the upgrade.

[Upgrade ZIP](https://github.com/nightstalker6669/EQEmu-Database/releases/download/peq-rof2-2026-12-20-hot-tier2-through-tier4/PEQ-RoF2-upgrade-r73-to-r74.zip) · [ZIP checksum](https://github.com/nightstalker6669/EQEmu-Database/releases/download/peq-rof2-2026-12-20-hot-tier2-through-tier4/PEQ-RoF2-upgrade-r73-to-r74.zip.sha256)

Verify the ZIP with `sha256sum -c PEQ-RoF2-upgrade-r73-to-r74.zip.sha256`. Extract it and run `sha256sum -c SHA256SUMS` in the extracted directory. Keep the bundled helper, runner, manifest, and the SQL files together. Stop all game and database writers. Make and verify a restorable backup of the database and local runtime files before the schema step. Keep the original backup until both phases and the runtime startup checks pass.

### Standalone MariaDB

Use Python 3, the MariaDB client, and a private client options file. Substitute the actual database name and options-file path. Use `--native-baseline r73` for a known standalone r73 installation. Run both schema commands with the same database account. It must be able to inspect the exact stored routine definition and prepare the required objects. The server database account needs EXECUTE on the new routine and its usual table permissions.

```sh
manifest_sha=38ef3b307d9b79fa870ac6e98c3cb92aea75bca377999ab22f00f16ec50e5b05
db=peq_full
client_cnf=/secure/peq-client.cnf

python3 schema-bootstrap.py plan --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --database "$db" \
  --defaults-file "$client_cnf" --native-baseline r73
```

When the plan reports `needs_schema`, apply the schema step with writers stopped and the backup verified. If the plan reports `already_present`, continue to the catalog plan.

```sh
python3 schema-bootstrap.py apply --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --database "$db" \
  --defaults-file "$client_cnf" --native-baseline r73 \
  --writers-stopped --backup-confirmed
```

After `prepared` or `already_present`, run the catalog plan.

```sh
python3 upgrade.py plan --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --database "$db" \
  --defaults-file "$client_cnf" --native-baseline r73
```

Apply only when the plan reports `ready`.

```sh
python3 upgrade.py apply --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --database "$db" \
  --defaults-file "$client_cnf" --native-baseline r73 \
  --writers-stopped --backup-confirmed
```

Repeat the catalog plan and confirm `already_applied`. Install the exact matched server package and quest overlays before starting the server. Back up local Lua edits and resolve conflicts on changed paths before reopening access.

### EverForge 0.3.3 managed upgrade

Keep the same r73 Compose project, named volumes, private environment, runtime configuration, and resource overrides. Use the existing EverForge 0.3.3 image on Linux amd64. Verify the selected project and database, stop game and other writers, and keep the project's MariaDB service running. Take and verify the pre-DDL backup before running the helper. The existing updater makes its own backup after the helper step.

Set `bundle` and `client_cnf` to absolute paths under your control. The private client options file must connect to the intended project's internal MariaDB service and be readable by the helper container. The installed EverForge marker selects the baseline. Use the same account for schema planning and preparation, and verify it can inspect the stored routine definition. The server database account needs EXECUTE on the new routine and its usual table permissions. Match your existing MariaDB connection settings. The stock isolated Ubuntu Compose setup uses `protocol=TCP` and `skip-ssl` in its private client options. Use your deployment’s verified TLS settings if applicable.

```sh
bundle=/absolute/path/to/extracted-upgrade
client_cnf=/secure/peq-client.cnf
manifest_sha=38ef3b307d9b79fa870ac6e98c3cb92aea75bca377999ab22f00f16ec50e5b05

docker compose --profile '*' run --rm --pull never --no-deps -T --user 0:0 \
  --volume "$bundle:/upgrade-input:ro" \
  --volume "$client_cnf:/run/peq-client.cnf:ro" \
  --entrypoint python3 server /upgrade-input/schema-bootstrap.py plan \
  --manifest /upgrade-input/UPGRADE-MANIFEST.json --manifest-sha256 "$manifest_sha" \
  --database peq_full --defaults-file /run/peq-client.cnf
```

On `needs_schema`, use the same command with `apply` in place of `plan` and append `--writers-stopped --backup-confirmed`. After `prepared` or `already_present`, use the existing updater from the original setup directory with the same Compose selection.

```sh
python3 everforge.py update rof2-ci-r74-a1-4826ea8ed285 \
  --manifest "$bundle/UPGRADE-MANIFEST.json" \
  --manifest-sha256 "$manifest_sha"
```

If EverForge reports that serving configuration and the migration database differ, keep writers stopped and verify that the serving configuration and the updater use the same project database and expected application credentials. Verify the update succeeded before restarting game services that remain stopped. Check World and Zone registration and the expected loaded quest files.

### Interruption and recovery

If either phase stops unexpectedly, keep writers stopped and rerun its read-only plan. `already_present` confirms the expected tables and stored routine. `already_applied` confirms the catalog ledger committed. If a plan reports a conflict or a different schema, investigate the reported difference before writing. For a full rollback after either phase, restore the verified pre-DDL backup and the matching r73 server files in a separate recovery environment before switching back.

## Two-phase House of Thule Tier 1 upgrade from r72 to r73

This upgrade adds House of Thule Tier 1 raid progression. The schema helper prepares the House of Thule Tier 1 raid receipt tables and the recording routine. The existing v2 runner applies the catalog and records the upgrade.

[Upgrade ZIP](https://github.com/nightstalker6669/EQEmu-Database/releases/download/peq-rof2-2026-12-20-hot-tier1/PEQ-RoF2-upgrade-r72-to-r73.zip) · [ZIP checksum](https://github.com/nightstalker6669/EQEmu-Database/releases/download/peq-rof2-2026-12-20-hot-tier1/PEQ-RoF2-upgrade-r72-to-r73.zip.sha256)

Verify the ZIP with `sha256sum -c PEQ-RoF2-upgrade-r72-to-r73.zip.sha256`. Extract it and run `sha256sum -c SHA256SUMS` in the extracted directory. Keep the bundled helper, runner, manifest, and both SQL files together. Stop all game and database writers. Make and verify a restorable backup of the database and local runtime files before the schema step. Keep the original backup until both phases and the runtime startup checks pass.

### Standalone MariaDB

Use Python 3, the MariaDB client, and a private client options file. Substitute the actual database name and options-file path. Use `--native-baseline r72` for a known standalone r72 installation. Run both schema commands with the same database account. It must be able to inspect the exact stored routine definition and prepare the required objects. The server database account needs EXECUTE on the new routine and its usual table permissions.

```sh
manifest_sha=3609ab388094fbecc8e1dd0b0c3ea1137aee6c71990352f0b4d34cb620e08761
db=peq_full
client_cnf=/secure/peq-client.cnf

python3 schema-bootstrap.py plan --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --database "$db" \
  --defaults-file "$client_cnf" --native-baseline r72
```

When the plan reports `needs_schema`, apply the schema step with writers stopped and the backup verified. If the plan reports `already_present`, continue to the catalog plan.

```sh
python3 schema-bootstrap.py apply --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --database "$db" \
  --defaults-file "$client_cnf" --native-baseline r72 \
  --writers-stopped --backup-confirmed
```

After `prepared` or `already_present`, run the catalog plan.

```sh
python3 upgrade.py plan --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --database "$db" \
  --defaults-file "$client_cnf" --native-baseline r72
```

Apply only when the plan reports `ready`.

```sh
python3 upgrade.py apply --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --database "$db" \
  --defaults-file "$client_cnf" --native-baseline r72 \
  --writers-stopped --backup-confirmed
```

Repeat the catalog plan and confirm `already_applied`. Install the exact matched server package and quest overlays before starting the server. Back up local Lua edits and resolve conflicts on changed paths before reopening access.

### EverForge 0.3.3 managed upgrade

Keep the same r72 Compose project, named volumes, private environment, runtime configuration, and resource overrides. Use the existing EverForge 0.3.3 image on Linux amd64. Verify the selected project and database, stop game and other writers, and keep the project's MariaDB service running. Take and verify the pre-DDL backup before running the helper. The existing updater makes its own backup after the helper step.

Set `bundle` and `client_cnf` to absolute paths under your control. The private client options file must connect to the intended project's internal MariaDB service and be readable by the helper container. The installed EverForge marker selects the baseline. Use the same account for schema planning and preparation, and verify it can inspect the stored routine definition. The server database account needs EXECUTE on the new routine and its usual table permissions. Match your existing MariaDB connection settings. The stock isolated Ubuntu Compose setup uses `protocol=TCP` and `skip-ssl` in its private client options. Use your deployment’s verified TLS settings if applicable.

```sh
bundle=/absolute/path/to/extracted-upgrade
client_cnf=/secure/peq-client.cnf
manifest_sha=3609ab388094fbecc8e1dd0b0c3ea1137aee6c71990352f0b4d34cb620e08761

docker compose --profile '*' run --rm --pull never --no-deps -T --user 0:0 \
  --volume "$bundle:/upgrade-input:ro" \
  --volume "$client_cnf:/run/peq-client.cnf:ro" \
  --entrypoint python3 server /upgrade-input/schema-bootstrap.py plan \
  --manifest /upgrade-input/UPGRADE-MANIFEST.json --manifest-sha256 "$manifest_sha" \
  --database peq_full --defaults-file /run/peq-client.cnf
```

On `needs_schema`, use the same command with `apply` in place of `plan` and append `--writers-stopped --backup-confirmed`. After `prepared` or `already_present`, use the existing updater from the original setup directory with the same Compose selection.

```sh
python3 everforge.py update rof2-ci-r73-a1-d09c2289de18 \
  --manifest "$bundle/UPGRADE-MANIFEST.json" \
  --manifest-sha256 "$manifest_sha"
```

Verify the update succeeded before restarting game services that remain stopped. Check World and Zone registration and the expected loaded quest files.

### Interruption and recovery

If either phase stops unexpectedly, keep writers stopped and rerun its read-only plan. `already_present` confirms the expected tables and stored routine. `already_applied` confirms the catalog ledger committed. If a plan reports a conflict or a different schema, investigate the reported difference before writing. For a full rollback after either phase, restore the verified pre-DDL backup and the matching r72 server files in a separate recovery environment before switching back.

## Two-phase Convorteum upgrade from r71 to r72

This upgrade adds Convorteum raid progression. The schema helper prepares the Convorteum raid receipt tables and the recording routine. The existing v2 runner applies the catalog and records the upgrade.

[Upgrade ZIP](https://github.com/nightstalker6669/EQEmu-Database/releases/download/peq-rof2-2026-12-20-underfoot-convorteum/PEQ-RoF2-upgrade-r71-to-r72.zip) · [ZIP checksum](https://github.com/nightstalker6669/EQEmu-Database/releases/download/peq-rof2-2026-12-20-underfoot-convorteum/PEQ-RoF2-upgrade-r71-to-r72.zip.sha256)

Verify the ZIP with `sha256sum -c PEQ-RoF2-upgrade-r71-to-r72.zip.sha256`. Extract it and run `sha256sum -c SHA256SUMS` in the extracted directory. Keep the bundled helper, runner, manifest, and both SQL files together. Stop all game and database writers. Make and verify a restorable backup of the database and local runtime files before the schema step. Keep the original backup until both phases and the runtime startup checks pass.

### Standalone MariaDB

Use Python 3, the MariaDB client, and a private client options file. Substitute the actual database name and options-file path. Use `--native-baseline r71` for a known standalone r71 installation. Run both schema commands with the same database account. It must be able to inspect the exact stored routine definition and prepare the required objects. The server database account needs EXECUTE on the new routine and its usual table permissions.

```sh
manifest_sha=60126345bd58974804032663d78b22bfc51abe4b5e9f53f617516c8fbb7e2711
db=peq_full
client_cnf=/secure/peq-client.cnf

python3 schema-bootstrap.py plan --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --database "$db" \
  --defaults-file "$client_cnf" --native-baseline r71
```

When the plan reports `needs_schema`, apply the schema step with writers stopped and the backup verified. If the plan reports `already_present`, continue to the catalog plan.

```sh
python3 schema-bootstrap.py apply --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --database "$db" \
  --defaults-file "$client_cnf" --native-baseline r71 \
  --writers-stopped --backup-confirmed
```

After `prepared` or `already_present`, run the catalog plan.

```sh
python3 upgrade.py plan --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --database "$db" \
  --defaults-file "$client_cnf" --native-baseline r71
```

Apply only when the plan reports `ready`.

```sh
python3 upgrade.py apply --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --database "$db" \
  --defaults-file "$client_cnf" --native-baseline r71 \
  --writers-stopped --backup-confirmed
```

Repeat the catalog plan and confirm `already_applied`. Install the exact matched server package and quest overlays before starting the server. Back up local Lua edits and resolve conflicts on changed paths before reopening access.

### EverForge 0.3.3 managed upgrade

Keep the same r71 Compose project, named volumes, private environment, runtime configuration, and resource overrides. Use the existing EverForge 0.3.3 image on Linux amd64. Verify the selected project and database, stop game and other writers, and keep the project's MariaDB service running. Take and verify the pre-DDL backup before running the helper. The existing updater makes its own backup after the helper step.

Set `bundle` and `client_cnf` to absolute paths under your control. The private client options file must connect to the intended project's internal MariaDB service and be readable by the helper container. The installed EverForge marker selects the baseline. Use the same account for schema planning and preparation, and verify it can inspect the stored routine definition. The server database account needs EXECUTE on the new routine and its usual table permissions. Match your existing MariaDB connection settings. The stock isolated Ubuntu Compose setup uses `protocol=TCP` and `skip-ssl` in its private client options. Use your deployment’s verified TLS settings if applicable.

```sh
bundle=/absolute/path/to/extracted-upgrade
client_cnf=/secure/peq-client.cnf
manifest_sha=60126345bd58974804032663d78b22bfc51abe4b5e9f53f617516c8fbb7e2711

docker compose --profile '*' run --rm --pull never --no-deps -T --user 0:0 \
  --volume "$bundle:/upgrade-input:ro" \
  --volume "$client_cnf:/run/peq-client.cnf:ro" \
  --entrypoint python3 server /upgrade-input/schema-bootstrap.py plan \
  --manifest /upgrade-input/UPGRADE-MANIFEST.json --manifest-sha256 "$manifest_sha" \
  --database peq_full --defaults-file /run/peq-client.cnf
```

On `needs_schema`, use the same command with `apply` in place of `plan` and append `--writers-stopped --backup-confirmed`. After `prepared` or `already_present`, use the existing updater from the original setup directory with the same Compose selection.

```sh
python3 everforge.py update rof2-ci-r72-a1-c0f8540758fa \
  --manifest "$bundle/UPGRADE-MANIFEST.json" \
  --manifest-sha256 "$manifest_sha"
```

Verify the update succeeded before restarting game services that remain stopped. Check World and Zone registration and the expected loaded quest files.

### Interruption and recovery

If either phase stops unexpectedly, keep writers stopped and rerun its read-only plan. `already_present` confirms the expected tables and stored routine. `already_applied` confirms the catalog ledger committed. If a plan reports a conflict or a different schema, investigate the reported difference before writing. For a full rollback after either phase, restore the verified pre-DDL backup and the matching r71 server files in a separate recovery environment before switching back.

## Two-phase An Audience with Brell Serilis upgrade from r70 to r71

This upgrade adds An Audience with Brell Serilis raid progression. The schema helper prepares the Audience raid receipt tables and the recording routine. The existing v2 runner applies the catalog and records the upgrade.

[Upgrade ZIP](https://github.com/nightstalker6669/EQEmu-Database/releases/download/peq-rof2-2026-12-20-underfoot-audience/PEQ-RoF2-upgrade-r70-to-r71.zip) · [ZIP checksum](https://github.com/nightstalker6669/EQEmu-Database/releases/download/peq-rof2-2026-12-20-underfoot-audience/PEQ-RoF2-upgrade-r70-to-r71.zip.sha256)

Verify the ZIP with `sha256sum -c PEQ-RoF2-upgrade-r70-to-r71.zip.sha256`. Extract it and run `sha256sum -c SHA256SUMS` in the extracted directory. Keep the bundled helper, runner, manifest, and both SQL files together. Stop all game and database writers. Make and verify a restorable backup of the database and local runtime files before the schema step. Keep the original backup until both phases and the runtime startup checks pass.

### Standalone MariaDB

Use Python 3, the MariaDB client, and a private client options file. Substitute the actual database name and options-file path. Use `--native-baseline r70` for a known standalone r70 installation. Run both schema commands with the same database account. It must be able to inspect the exact stored routine definition and prepare the required objects. The server database account needs EXECUTE on the new routine and its usual table permissions.

```sh
manifest_sha=5f11c2b43c595848df378eaeb4ce8957b9ddc4685f4d357fa04fbaec84f84ad9
db=peq_full
client_cnf=/secure/peq-client.cnf

python3 schema-bootstrap.py plan --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --database "$db" \
  --defaults-file "$client_cnf" --native-baseline r70
```

When the plan reports `needs_schema`, apply the schema step with writers stopped and the backup verified. If the plan reports `already_present`, continue to the catalog plan.

```sh
python3 schema-bootstrap.py apply --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --database "$db" \
  --defaults-file "$client_cnf" --native-baseline r70 \
  --writers-stopped --backup-confirmed
```

After `prepared` or `already_present`, run the catalog plan.

```sh
python3 upgrade.py plan --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --database "$db" \
  --defaults-file "$client_cnf" --native-baseline r70
```

Apply only when the plan reports `ready`.

```sh
python3 upgrade.py apply --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --database "$db" \
  --defaults-file "$client_cnf" --native-baseline r70 \
  --writers-stopped --backup-confirmed
```

Repeat the catalog plan and confirm `already_applied`. Install the exact matched server package and quest overlays before starting the server. Back up local Lua edits and resolve conflicts on changed paths before reopening access.

### EverForge 0.3.3 managed upgrade

Keep the same r70 Compose project, named volumes, private environment, runtime configuration, and resource overrides. Use the existing EverForge 0.3.3 image on Linux amd64. Verify the selected project and database, stop game and other writers, and keep the project's MariaDB service running. Take and verify the pre-DDL backup before running the helper. The existing updater makes its own backup after the helper step.

Set `bundle` and `client_cnf` to absolute paths under your control. The private client options file must connect to the intended project's internal MariaDB service and be readable by the helper container. The installed EverForge marker selects the baseline. Use the same account for schema planning and preparation, and verify it can inspect the stored routine definition. The server database account needs EXECUTE on the new routine and its usual table permissions. Match your existing MariaDB connection settings. The stock isolated Ubuntu Compose setup uses `protocol=TCP` and `skip-ssl` in its private client options. Use your deployment’s verified TLS settings if applicable.

```sh
bundle=/absolute/path/to/extracted-upgrade
client_cnf=/secure/peq-client.cnf
manifest_sha=5f11c2b43c595848df378eaeb4ce8957b9ddc4685f4d357fa04fbaec84f84ad9

docker compose --profile '*' run --rm --pull never --no-deps -T --user 0:0 \
  --volume "$bundle:/upgrade-input:ro" \
  --volume "$client_cnf:/run/peq-client.cnf:ro" \
  --entrypoint python3 server /upgrade-input/schema-bootstrap.py plan \
  --manifest /upgrade-input/UPGRADE-MANIFEST.json --manifest-sha256 "$manifest_sha" \
  --database peq_full --defaults-file /run/peq-client.cnf
```

On `needs_schema`, use the same command with `apply` in place of `plan` and append `--writers-stopped --backup-confirmed`. After `prepared` or `already_present`, use the existing updater from the original setup directory with the same Compose selection.

```sh
python3 everforge.py update rof2-ci-r71-a1-281f135a25d9 \
  --manifest "$bundle/UPGRADE-MANIFEST.json" \
  --manifest-sha256 "$manifest_sha"
```

Verify the update succeeded before restarting game services that remain stopped. Check World and Zone registration and the expected loaded quest files.

### Interruption and recovery

If either phase stops unexpectedly, keep writers stopped and rerun its read-only plan. `already_present` confirms the expected tables and stored routine. `already_applied` confirms the catalog ledger committed. If a plan reports a conflict or a different schema, investigate the reported difference before writing. For a full rollback after either phase, restore the verified pre-DDL backup and the matching r70 server files in a separate recovery environment before switching back.

## Two-phase Amulet of Brell upgrade from r69 to r70

This upgrade adds Amulet of Brell raid progression. The schema helper prepares the Amulet raid event, member victory, and Amulet flag tables and the recording routine. The existing v2 runner applies the catalog and records the upgrade.

[Upgrade ZIP](https://github.com/nightstalker6669/EQEmu-Database/releases/download/peq-rof2-2026-12-15-underfoot-amulet/PEQ-RoF2-upgrade-r69-to-r70.zip) · [ZIP checksum](https://github.com/nightstalker6669/EQEmu-Database/releases/download/peq-rof2-2026-12-15-underfoot-amulet/PEQ-RoF2-upgrade-r69-to-r70.zip.sha256)

Verify the ZIP with `sha256sum -c PEQ-RoF2-upgrade-r69-to-r70.zip.sha256`. Extract it and run `sha256sum -c SHA256SUMS` in the extracted directory. Keep the bundled helper, runner, manifest, and both SQL files together. Stop all game and database writers. Make and verify a restorable backup of the database and local runtime files before the schema step. Keep the original backup until both phases and the runtime startup checks pass.

### Standalone MariaDB

Use Python 3, the MariaDB client, and a private client options file. Substitute the actual database name and options-file path. Use `--native-baseline r69` for a known standalone r69 installation. Run both schema commands with the same database account. It must be able to inspect the exact stored routine definition and prepare the required objects. The server database account needs EXECUTE on the new routine and its usual table permissions.

```sh
manifest_sha=885bc1f96322c4567937fd7f3b0c977e287ebe1220b7a4007c51c52a3a411363
db=peq_full
client_cnf=/secure/peq-client.cnf

python3 schema-bootstrap.py plan --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --database "$db" \
  --defaults-file "$client_cnf" --native-baseline r69
```

When the plan reports `needs_schema`, apply the schema step with writers stopped and the backup verified. If the plan reports `already_present`, continue to the catalog plan.

```sh
python3 schema-bootstrap.py apply --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --database "$db" \
  --defaults-file "$client_cnf" --native-baseline r69 \
  --writers-stopped --backup-confirmed
```

After `prepared` or `already_present`, run the catalog plan.

```sh
python3 upgrade.py plan --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --database "$db" \
  --defaults-file "$client_cnf" --native-baseline r69
```

Apply only when the plan reports `ready`.

```sh
python3 upgrade.py apply --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --database "$db" \
  --defaults-file "$client_cnf" --native-baseline r69 \
  --writers-stopped --backup-confirmed
```

Repeat the catalog plan and confirm `already_applied`. Install the exact matched server package and quest overlays before starting the server. Back up local Lua edits and resolve conflicts on changed paths before reopening access.

### EverForge 0.3.3 managed upgrade

Keep the same r69 Compose project, named volumes, private environment, runtime configuration, and resource overrides. Use the existing EverForge 0.3.3 image on Linux amd64. Verify the selected project and database, stop game and other writers, and keep the project's MariaDB service running. Take and verify the pre-DDL backup before running the helper. The existing updater makes its own backup after the helper step.

Set `bundle` and `client_cnf` to absolute paths under your control. The private client options file must connect to the intended project's internal MariaDB service and be readable by the helper container. The installed EverForge marker selects the baseline. Use the same account for schema planning and preparation, and verify it can inspect the stored routine definition. The server database account needs EXECUTE on the new routine and its usual table permissions. Match your existing MariaDB connection settings. The stock isolated Ubuntu Compose setup uses `protocol=TCP` and `skip-ssl` in its private client options. Use your deployment’s verified TLS settings if applicable.

```sh
bundle=/absolute/path/to/extracted-upgrade
client_cnf=/secure/peq-client.cnf
manifest_sha=885bc1f96322c4567937fd7f3b0c977e287ebe1220b7a4007c51c52a3a411363

docker compose --profile '*' run --rm --pull never --no-deps -T --user 0:0 \
  --volume "$bundle:/upgrade-input:ro" \
  --volume "$client_cnf:/run/peq-client.cnf:ro" \
  --entrypoint python3 server /upgrade-input/schema-bootstrap.py plan \
  --manifest /upgrade-input/UPGRADE-MANIFEST.json --manifest-sha256 "$manifest_sha" \
  --database peq_full --defaults-file /run/peq-client.cnf
```

On `needs_schema`, use the same command with `apply` in place of `plan` and append `--writers-stopped --backup-confirmed`. After `prepared` or `already_present`, use the existing updater from the original setup directory with the same Compose selection.

```sh
python3 everforge.py update rof2-ci-r70-a1-7ad7d428ba3e \
  --manifest "$bundle/UPGRADE-MANIFEST.json" \
  --manifest-sha256 "$manifest_sha"
```

Verify the update succeeded before restarting game services that remain stopped. Check World and Zone registration and the expected loaded quest files.

### Interruption and recovery

If either phase stops unexpectedly, keep writers stopped and rerun its read-only plan. `already_present` confirms the expected tables and stored routine. `already_applied` confirms the catalog ledger committed. If a plan reports a conflict or a different schema, investigate the reported difference before writing. For a full rollback after either phase, restore the verified pre-DDL backup and the matching r69 server files in a separate recovery environment before switching back.

## Two-phase Emblem of Brell upgrade from r68 to r69

This upgrade adds Emblem of Brell raid progression. The schema helper prepares the raid and Coin receipt tables and routine. The existing v2 runner applies the catalog and records the upgrade.

[Upgrade ZIP](https://github.com/nightstalker6669/EQEmu-Database/releases/download/peq-rof2-2026-12-15-underfoot-emblem/PEQ-RoF2-upgrade-r68-to-r69.zip) · [ZIP checksum](https://github.com/nightstalker6669/EQEmu-Database/releases/download/peq-rof2-2026-12-15-underfoot-emblem/PEQ-RoF2-upgrade-r68-to-r69.zip.sha256)

Verify the ZIP with `sha256sum -c PEQ-RoF2-upgrade-r68-to-r69.zip.sha256`. Extract it and run `sha256sum -c SHA256SUMS` in the extracted directory. Keep the bundled helper, runner, manifest, and both SQL files together. Stop all game and database writers. Make and verify a restorable backup of the database and local runtime files before the schema step. Keep the original backup until both phases and the runtime startup checks pass.

### Standalone MariaDB

Use Python 3, the MariaDB client, and a private client options file. Substitute the actual database name and options-file path. Use `--native-baseline r68` for a known standalone r68 installation. Run both schema commands with the same database account. It must be able to inspect the exact stored routine definition and prepare the required objects. The server database account needs EXECUTE on the new routine and its usual table permissions.

```sh
manifest_sha=6fddb9dd4bae82d4a29a6bfc6800f58ae1e196aa4d25f358ffc287abc34eaa93
db=peq_full
client_cnf=/secure/peq-client.cnf

python3 schema-bootstrap.py plan --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --database "$db" \
  --defaults-file "$client_cnf" --native-baseline r68
```

When the plan reports `needs_schema`, apply the schema step with writers stopped and the backup verified. If the plan reports `already_present`, continue to the catalog plan.

```sh
python3 schema-bootstrap.py apply --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --database "$db" \
  --defaults-file "$client_cnf" --native-baseline r68 \
  --writers-stopped --backup-confirmed
```

After `prepared` or `already_present`, run the catalog plan.

```sh
python3 upgrade.py plan --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --database "$db" \
  --defaults-file "$client_cnf" --native-baseline r68
```

Apply only when the plan reports `ready`.

```sh
python3 upgrade.py apply --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --database "$db" \
  --defaults-file "$client_cnf" --native-baseline r68 \
  --writers-stopped --backup-confirmed
```

Repeat the catalog plan and confirm `already_applied`. Install the exact matched server package and quest overlays before starting the server. Back up local Lua edits and resolve conflicts on changed paths before reopening access.

### EverForge 0.3.2 managed upgrade

Keep the same r68 Compose project, named volumes, private environment, runtime configuration, and resource overrides. Use the existing EverForge 0.3.2 image on Linux amd64. Verify the selected project and database, stop game and other writers, and keep the project's MariaDB service running. Take and verify the pre-DDL backup before running the helper. The existing updater makes its own backup after the helper step.

Set `bundle` and `client_cnf` to absolute paths under your control. The private client options file must connect to the intended project's internal MariaDB service and be readable by the helper container. The installed EverForge marker selects the baseline. Use the same account for schema planning and preparation, and verify it can inspect the stored routine definition. The server database account needs EXECUTE on the new routine and its usual table permissions. Match your existing MariaDB connection settings. The stock isolated Ubuntu Compose setup uses `protocol=TCP` and `skip-ssl` in its private client options. Use your deployment’s verified TLS settings if applicable.

```sh
bundle=/absolute/path/to/extracted-upgrade
client_cnf=/secure/peq-client.cnf
manifest_sha=6fddb9dd4bae82d4a29a6bfc6800f58ae1e196aa4d25f358ffc287abc34eaa93

docker compose --profile '*' run --rm --no-deps -T \
  --volume "$bundle:/upgrade-input:ro" \
  --volume "$client_cnf:/run/peq-client.cnf:ro" \
  --entrypoint python3 server /upgrade-input/schema-bootstrap.py plan \
  --manifest /upgrade-input/UPGRADE-MANIFEST.json --manifest-sha256 "$manifest_sha" \
  --database peq_full --defaults-file /run/peq-client.cnf
```

On `needs_schema`, use the same command with `apply` in place of `plan` and append `--writers-stopped --backup-confirmed`. After `prepared` or `already_present`, use the existing updater from the original setup directory with the same Compose selection.

```sh
python3 everforge.py update rof2-ci-r69-a1-2ac0f1c20089 \
  --manifest "$bundle/UPGRADE-MANIFEST.json" \
  --manifest-sha256 "$manifest_sha"
```

Verify the update succeeded before restarting game services that remain stopped. Check World and Zone registration and the expected loaded quest files.

### Interruption and recovery

If either phase stops unexpectedly, keep writers stopped and rerun its read-only plan. `already_present` confirms the expected tables and stored routine. `already_applied` confirms the catalog ledger committed. If a plan reports a conflict or a different schema, investigate the reported difference before writing. For a full rollback after either phase, restore the verified pre-DDL backup and the matching r68 server files in a separate recovery environment before switching back.

## Two-phase Coin of Brell upgrade from r67 to r68

This upgrade adds Coin of Brell raid progression. The schema helper prepares the raid and Coin receipt tables and routine. The existing v2 runner applies the catalog and records the upgrade.

[Upgrade ZIP](https://github.com/nightstalker6669/EQEmu-Database/releases/download/peq-rof2-2026-12-14-underfoot-coin/PEQ-RoF2-upgrade-r67-to-r68.zip) · [ZIP checksum](https://github.com/nightstalker6669/EQEmu-Database/releases/download/peq-rof2-2026-12-14-underfoot-coin/PEQ-RoF2-upgrade-r67-to-r68.zip.sha256)

Verify the ZIP with `sha256sum -c PEQ-RoF2-upgrade-r67-to-r68.zip.sha256`. Extract it and run `sha256sum -c SHA256SUMS` in the extracted directory. Keep the bundled helper, runner, manifest, and both SQL files together. Stop all game and database writers. Make and verify a restorable backup of the database and local runtime files before the schema step. Keep the original backup until both phases and the runtime startup checks pass.

### Standalone MariaDB

Use Python 3, the MariaDB client, and a private client options file. Substitute the actual database name and options-file path. Use `--native-baseline r67` for a known standalone r67 installation. Run both schema commands with the same database account. It must be able to inspect the exact stored routine definition and prepare the required objects. The server database account needs EXECUTE on the new routine and its usual table permissions.

```sh
manifest_sha=0fd75a8f674aa56a84c6e094f980846764dd6d486f3d6689ad9a858269af56eb
db=peq_full
client_cnf=/secure/peq-client.cnf

python3 schema-bootstrap.py plan --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --database "$db" \
  --defaults-file "$client_cnf" --native-baseline r67
```

When the plan reports `needs_schema`, apply the schema step with writers stopped and the backup verified. If the plan reports `already_present`, continue to the catalog plan.

```sh
python3 schema-bootstrap.py apply --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --database "$db" \
  --defaults-file "$client_cnf" --native-baseline r67 \
  --writers-stopped --backup-confirmed
```

After `prepared` or `already_present`, run the catalog plan.

```sh
python3 upgrade.py plan --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --database "$db" \
  --defaults-file "$client_cnf" --native-baseline r67
```

Apply only when the plan reports `ready`.

```sh
python3 upgrade.py apply --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --database "$db" \
  --defaults-file "$client_cnf" --native-baseline r67 \
  --writers-stopped --backup-confirmed
```

Repeat the catalog plan and confirm `already_applied`. Install the exact matched server package and quest overlays before starting the server. Back up local Lua edits and resolve conflicts on changed paths before reopening access.

### EverForge 0.3.2 managed upgrade

Keep the same r67 Compose project, named volumes, private environment, runtime configuration, and resource overrides. Use the existing EverForge 0.3.2 image on Linux amd64. Verify the selected project and database, stop game and other writers, and keep the project's MariaDB service running. Take and verify the pre-DDL backup before running the helper. The existing updater makes its own backup after the helper step.

Set `bundle` and `client_cnf` to absolute paths under your control. The private client options file must connect to the intended project's internal MariaDB service and be readable by the helper container. The installed EverForge marker selects the baseline. Use the same account for schema planning and preparation, and verify it can inspect the stored routine definition. The server database account needs EXECUTE on the new routine and its usual table permissions. Match your existing MariaDB connection settings. The stock isolated Ubuntu Compose setup uses `protocol=TCP` and `skip-ssl` in its private client options. Use your deployment’s verified TLS settings if applicable.

```sh
bundle=/absolute/path/to/extracted-upgrade
client_cnf=/secure/peq-client.cnf
manifest_sha=0fd75a8f674aa56a84c6e094f980846764dd6d486f3d6689ad9a858269af56eb

docker compose --profile '*' run --rm --no-deps -T \
  --volume "$bundle:/upgrade-input:ro" \
  --volume "$client_cnf:/run/peq-client.cnf:ro" \
  --entrypoint python3 server /upgrade-input/schema-bootstrap.py plan \
  --manifest /upgrade-input/UPGRADE-MANIFEST.json --manifest-sha256 "$manifest_sha" \
  --database peq_full --defaults-file /run/peq-client.cnf
```

On `needs_schema`, use the same command with `apply` in place of `plan` and append `--writers-stopped --backup-confirmed`. After `prepared` or `already_present`, use the existing updater from the original setup directory with the same Compose selection.

```sh
python3 everforge.py update rof2-ci-r68-a1-556fec57bc0c \
  --manifest "$bundle/UPGRADE-MANIFEST.json" \
  --manifest-sha256 "$manifest_sha"
```

Verify the update succeeded before restarting game services that remain stopped. Check World and Zone registration and the expected loaded quest files.

### Interruption and recovery

If either phase stops unexpectedly, keep writers stopped and rerun its read-only plan. `already_present` confirms the expected tables and stored routine. `already_applied` confirms the catalog ledger committed. If a plan reports a conflict or a different schema, investigate the reported difference before writing. For a full rollback after either phase, restore the verified pre-DDL backup and the matching r67 server files in a separate recovery environment before switching back.

## Two-phase Underfoot Tier 9 upgrade from r66 to r67

The schema helper creates and verifies the Underfoot Tier 9 attendance table. Stop database writers and verify a restorable pre-schema backup before running it. Continue with the managed apply only after the schema step reports `prepared` or `already_present`.

The upgrade guard expects both `Underfoot:EnableTier8Progression` and `Underfoot:EnableTier9Progression` enabled in ruleset 1. If the guard refuses a custom configuration, keep your settings and review the mismatch before retrying. The existing v2 runner applies the catalog and records the upgrade.

[Upgrade ZIP](https://github.com/nightstalker6669/EQEmu-Database/releases/download/peq-rof2-2026-12-13-underfoot-t9/PEQ-RoF2-upgrade-r66-to-r67.zip) · [ZIP checksum](https://github.com/nightstalker6669/EQEmu-Database/releases/download/peq-rof2-2026-12-13-underfoot-t9/PEQ-RoF2-upgrade-r66-to-r67.zip.sha256)

Verify the ZIP with `sha256sum -c PEQ-RoF2-upgrade-r66-to-r67.zip.sha256`. Extract it and run `sha256sum -c SHA256SUMS` in the extracted directory. Keep the bundled helper, runner, manifest, and both SQL files together. Stop all game and database writers. Make and verify a restorable backup of the database and local runtime files before the schema step. Keep the original backup until both phases and the runtime startup checks pass.

### Standalone MariaDB

Use Python 3, the MariaDB client, and a private client options file. Substitute the actual database name and options-file path. Use `--native-baseline r66` for a known standalone r66 installation. Run both schema commands with the same database account. It must be able to inspect the attendance table definition and create the table.

```sh
manifest_sha=6559526634b8f68c9b5485aeda4bb9ac6b2ce1f1425f396b125af7349c291d06
db=peq_full
client_cnf=/secure/peq-client.cnf

python3 schema-bootstrap.py plan --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --database "$db" \
  --defaults-file "$client_cnf" --native-baseline r66
```

When the plan reports `needs_schema`, apply the schema step with writers stopped and the backup verified. If the plan reports `already_present`, continue to the catalog plan.

```sh
python3 schema-bootstrap.py apply --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --database "$db" \
  --defaults-file "$client_cnf" --native-baseline r66 \
  --writers-stopped --backup-confirmed
```

After `prepared` or `already_present`, run the catalog plan.

```sh
python3 upgrade.py plan --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --database "$db" \
  --defaults-file "$client_cnf" --native-baseline r66
```

Apply only when the plan reports `ready`.

```sh
python3 upgrade.py apply --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --database "$db" \
  --defaults-file "$client_cnf" --native-baseline r66 \
  --writers-stopped --backup-confirmed
```

Repeat the catalog plan and confirm `already_applied`. Install the exact matched server package and quest overlays before starting the server. Back up local Lua edits and resolve conflicts on changed paths before reopening access.

### EverForge 0.3.2 managed upgrade

Keep the same r66 Compose project, named volumes, private environment, runtime configuration, and resource overrides. Use the existing EverForge 0.3.2 image on Linux amd64. Verify the selected project and database, stop game and other writers, and keep the project's MariaDB service running. Take and verify the pre-DDL backup before running the helper. The existing updater makes its own backup after the helper step.

Set `bundle` and `client_cnf` to absolute paths under your control. The private client options file must connect to the intended project's internal MariaDB service and be readable by the helper container. The installed EverForge marker selects the baseline. Use the same account for schema planning and preparation, and verify it can inspect and create the attendance table. Match your existing MariaDB connection settings. The stock isolated Ubuntu Compose setup uses `protocol=TCP` and `skip-ssl` in its private client options. Use your deployment’s verified TLS settings if applicable.

```sh
bundle=/absolute/path/to/extracted-upgrade
client_cnf=/secure/peq-client.cnf
manifest_sha=6559526634b8f68c9b5485aeda4bb9ac6b2ce1f1425f396b125af7349c291d06

docker compose --profile '*' run --rm --no-deps -T \
  --volume "$bundle:/upgrade-input:ro" \
  --volume "$client_cnf:/run/peq-client.cnf:ro" \
  --entrypoint python3 server /upgrade-input/schema-bootstrap.py plan \
  --manifest /upgrade-input/UPGRADE-MANIFEST.json --manifest-sha256 "$manifest_sha" \
  --database peq_full --defaults-file /run/peq-client.cnf
```

On `needs_schema`, use the same command with `apply` in place of `plan` and append `--writers-stopped --backup-confirmed`. After `prepared` or `already_present`, use the existing updater from the original setup directory with the same Compose selection.

```sh
python3 everforge.py update rof2-ci-r67-a1-a4d97ab9a819 \
  --manifest "$bundle/UPGRADE-MANIFEST.json" \
  --manifest-sha256 "$manifest_sha"
```

Verify the update succeeded before restarting game services that remain stopped. Check World and Zone registration and the expected loaded quest files.

### Interruption and recovery

If either phase stops unexpectedly, keep writers stopped and rerun its read-only plan. `already_present` confirms the expected attendance table. `already_applied` confirms the catalog ledger committed. If a plan reports a conflict or a different schema, investigate the reported difference before writing. For a full rollback after either phase, restore the verified pre-DDL backup and the matching r66 server files in a separate recovery environment before switching back.

## Two-phase Underfoot Tier 8 upgrade from r65 to r66

The schema helper creates and verifies the Underfoot Tier 8 attendance table. The existing v2 runner applies the catalog and records the upgrade.

[Upgrade ZIP](https://github.com/nightstalker6669/EQEmu-Database/releases/download/peq-rof2-2026-12-13-underfoot-t8/PEQ-RoF2-upgrade-r65-to-r66.zip) · [ZIP checksum](https://github.com/nightstalker6669/EQEmu-Database/releases/download/peq-rof2-2026-12-13-underfoot-t8/PEQ-RoF2-upgrade-r65-to-r66.zip.sha256)

Verify the ZIP with `sha256sum -c PEQ-RoF2-upgrade-r65-to-r66.zip.sha256`. Extract it and run `sha256sum -c SHA256SUMS` in the extracted directory. Keep the bundled helper, runner, manifest, and both SQL files together. Stop all game and database writers. Make and verify a restorable backup of the database and local runtime files before the schema step. Keep the original backup until both phases and the runtime startup checks pass.

### Standalone MariaDB

Use Python 3, the MariaDB client, and a private client options file. Substitute the actual database name and options-file path. Use `--native-baseline r65` for a known standalone r65 installation. Run both schema commands with the same database account. It must be able to inspect the attendance table definition and create the table.

```sh
manifest_sha=55931a3fb727891e4010c966e45b3d3b540fd48d48701f2e3b626851384fbb7b
db=peq_full
client_cnf=/secure/peq-client.cnf

python3 schema-bootstrap.py plan --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --database "$db" \
  --defaults-file "$client_cnf" --native-baseline r65
```

When the plan reports `needs_schema`, apply the schema step with writers stopped and the backup verified. If the plan reports `already_present`, continue to the catalog plan.

```sh
python3 schema-bootstrap.py apply --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --database "$db" \
  --defaults-file "$client_cnf" --native-baseline r65 \
  --writers-stopped --backup-confirmed
```

After `prepared` or `already_present`, run the catalog plan.

```sh
python3 upgrade.py plan --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --database "$db" \
  --defaults-file "$client_cnf" --native-baseline r65
```

Apply only when the plan reports `ready`.

```sh
python3 upgrade.py apply --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --database "$db" \
  --defaults-file "$client_cnf" --native-baseline r65 \
  --writers-stopped --backup-confirmed
```

Repeat the catalog plan and confirm `already_applied`. Install the exact matched server package and quest overlays before starting the server. Back up local Lua edits and resolve conflicts on changed paths before reopening access.

### EverForge 0.3.2 managed upgrade

Keep the same r65 Compose project, named volumes, private environment, runtime configuration, and resource overrides. Use the existing EverForge 0.3.2 image on Linux amd64. Verify the selected project and database, stop game and other writers, and keep the project's MariaDB service running. Take and verify the pre-DDL backup before running the helper. The existing updater makes its own backup after the helper step.

Set `bundle` and `client_cnf` to absolute paths under your control. The private client options file must connect to the intended project's internal MariaDB service and be readable by the helper container. The installed EverForge marker selects the baseline. Use the same account for schema planning and preparation, and verify it can inspect and create the attendance table. Match your existing MariaDB connection settings. The stock isolated Ubuntu Compose setup uses `protocol=TCP` and `skip-ssl` in its private client options. Use your deployment’s verified TLS settings if applicable.

```sh
bundle=/absolute/path/to/extracted-upgrade
client_cnf=/secure/peq-client.cnf
manifest_sha=55931a3fb727891e4010c966e45b3d3b540fd48d48701f2e3b626851384fbb7b

docker compose --profile '*' run --rm --no-deps -T \
  --volume "$bundle:/upgrade-input:ro" \
  --volume "$client_cnf:/run/peq-client.cnf:ro" \
  --entrypoint python3 server /upgrade-input/schema-bootstrap.py plan \
  --manifest /upgrade-input/UPGRADE-MANIFEST.json --manifest-sha256 "$manifest_sha" \
  --database peq_full --defaults-file /run/peq-client.cnf
```

On `needs_schema`, use the same command with `apply` in place of `plan` and append `--writers-stopped --backup-confirmed`. After `prepared` or `already_present`, use the existing updater from the original setup directory with the same Compose selection.

```sh
python3 everforge.py update rof2-ci-r66-a1-16f66f6da024 \
  --manifest "$bundle/UPGRADE-MANIFEST.json" \
  --manifest-sha256 "$manifest_sha"
```

Verify the update succeeded before restarting game services that remain stopped. Check World and Zone registration and the expected loaded quest files.

### Interruption and recovery

If either phase stops unexpectedly, keep writers stopped and rerun its read-only plan. `already_present` confirms the expected attendance table. `already_applied` confirms the catalog ledger committed. If a plan reports a conflict or a different schema, investigate the reported difference before writing. For a full rollback after either phase, restore the verified pre-DDL backup and the matching r65 server files in a separate recovery environment before switching back.

## Two-phase Underfoot Tier 6 and 7 upgrade from r64 to r65

The schema helper creates and verifies the Underfoot attendance table. The existing v2 runner applies the catalog and records the upgrade.

[Upgrade ZIP](https://github.com/nightstalker6669/EQEmu-Database/releases/download/peq-rof2-2026-12-12-underfoot-t67/PEQ-RoF2-upgrade-r64-to-r65.zip) · [ZIP checksum](https://github.com/nightstalker6669/EQEmu-Database/releases/download/peq-rof2-2026-12-12-underfoot-t67/PEQ-RoF2-upgrade-r64-to-r65.zip.sha256)

Verify the ZIP with `sha256sum -c PEQ-RoF2-upgrade-r64-to-r65.zip.sha256`. Extract it and run `sha256sum -c SHA256SUMS` in the extracted directory. Keep the bundled helper, runner, manifest, and both SQL files together. Stop all game and database writers. Make and verify a restorable backup of the database and local runtime files before the schema step. Keep the original backup until both phases and the runtime startup checks pass.

### Standalone MariaDB

Use Python 3, the MariaDB client, and a private client options file. Substitute the actual database name and options-file path. Use `--native-baseline r64` for a known standalone r64 installation. Run both schema commands with the same database account. It must be able to inspect the attendance table definition and create the table.

```sh
manifest_sha=01896f94e6475a3106ad25e4dfb482e5b41d31e2aca6980b08516ab71184af53
db=peq_full
client_cnf=/secure/peq-client.cnf

python3 schema-bootstrap.py plan --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --database "$db" \
  --defaults-file "$client_cnf" --native-baseline r64
```

When the plan reports `needs_schema`, apply the schema step with writers stopped and the backup verified. If the plan reports `already_present`, continue to the catalog plan.

```sh
python3 schema-bootstrap.py apply --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --database "$db" \
  --defaults-file "$client_cnf" --native-baseline r64 \
  --writers-stopped --backup-confirmed
```

After `prepared` or `already_present`, run the catalog plan.

```sh
python3 upgrade.py plan --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --database "$db" \
  --defaults-file "$client_cnf" --native-baseline r64
```

Apply only when the plan reports `ready`.

```sh
python3 upgrade.py apply --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --database "$db" \
  --defaults-file "$client_cnf" --native-baseline r64 \
  --writers-stopped --backup-confirmed
```

Repeat the catalog plan and confirm `already_applied`. Install the exact matched server package and quest overlays before starting the server. Back up local Lua edits and resolve conflicts on changed paths before reopening access.

### EverForge 0.3.2 managed upgrade

Keep the same r64 Compose project, named volumes, private environment, runtime configuration, and resource overrides. Use the existing EverForge 0.3.2 image on Linux amd64. Verify the selected project and database, stop game and other writers, and keep the project's MariaDB service running. Take and verify the pre-DDL backup before running the helper. The existing updater makes its own backup after the helper step.

Set `bundle` and `client_cnf` to absolute paths under your control. The private client options file must connect to the intended project's internal MariaDB service and be readable by the helper container. The installed EverForge marker selects the baseline. Use the same account for schema planning and preparation, and verify it can inspect and create the attendance table. Match your existing MariaDB connection settings. The stock isolated Ubuntu Compose setup uses `protocol=TCP` and `skip-ssl` in its private client options. Use your deployment’s verified TLS settings if applicable.

```sh
bundle=/absolute/path/to/extracted-upgrade
client_cnf=/secure/peq-client.cnf
manifest_sha=01896f94e6475a3106ad25e4dfb482e5b41d31e2aca6980b08516ab71184af53

docker compose --profile '*' run --rm --no-deps -T \
  --volume "$bundle:/upgrade-input:ro" \
  --volume "$client_cnf:/run/peq-client.cnf:ro" \
  --entrypoint python3 server /upgrade-input/schema-bootstrap.py plan \
  --manifest /upgrade-input/UPGRADE-MANIFEST.json --manifest-sha256 "$manifest_sha" \
  --database peq_full --defaults-file /run/peq-client.cnf
```

On `needs_schema`, use the same command with `apply` in place of `plan` and append `--writers-stopped --backup-confirmed`. After `prepared` or `already_present`, use the existing updater from the original setup directory with the same Compose selection.

```sh
python3 everforge.py update rof2-ci-r65-a1-4734ca6f70b7 \
  --manifest "$bundle/UPGRADE-MANIFEST.json" \
  --manifest-sha256 "$manifest_sha"
```

Verify the update succeeded before restarting game services that remain stopped. Check World and Zone registration and the expected loaded quest files.

### Interruption and recovery

If either phase stops unexpectedly, keep writers stopped and rerun its read-only plan. `already_present` confirms the expected attendance table. `already_applied` confirms the catalog ledger committed. If a plan reports a conflict or a different schema, investigate the reported difference before writing. For a full rollback after either phase, restore the verified pre-DDL backup and the matching r64 server files in a separate recovery environment before switching back.

## Two-phase Void G upgrade from r63 to r64

The schema helper prepares the Void G receipt tables and routine. The existing v2 runner applies the catalog and records the upgrade.

[Upgrade ZIP](https://github.com/nightstalker6669/EQEmu-Database/releases/download/peq-rof2-2026-12-11-sod-void-g/PEQ-RoF2-upgrade-r63-to-r64.zip) · [ZIP checksum](https://github.com/nightstalker6669/EQEmu-Database/releases/download/peq-rof2-2026-12-11-sod-void-g/PEQ-RoF2-upgrade-r63-to-r64.zip.sha256)

Verify the ZIP with `sha256sum -c PEQ-RoF2-upgrade-r63-to-r64.zip.sha256`. Extract it and run `sha256sum -c SHA256SUMS` in the extracted directory. Keep the bundled helper, runner, manifest, and both SQL files together. Stop all game and database writers. Make and verify a restorable backup of the database and local runtime files before the schema step. Keep the original backup until both phases and the runtime startup checks pass.

### Standalone MariaDB

Use Python 3, the MariaDB client, and a private client options file. Substitute the actual database name and options-file path. Use `--native-baseline r63` for a known standalone r63 installation. Run both schema commands with the same database account. It must be able to inspect the exact stored routine definition and prepare the required objects. The server database account needs EXECUTE on the new routine and its usual table permissions.

```sh
manifest_sha=b794fe12dbf81b94a4e1bb548de2f8e5e5e5fc4f6a2c6e30bec673a3651c9d99
db=peq_full
client_cnf=/secure/peq-client.cnf

python3 schema-bootstrap.py plan --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --database "$db" \
  --defaults-file "$client_cnf" --native-baseline r63
```

When the plan reports `needs_schema`, apply the schema step with writers stopped and the backup verified. If the plan reports `already_present`, continue to the catalog plan.

```sh
python3 schema-bootstrap.py apply --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --database "$db" \
  --defaults-file "$client_cnf" --native-baseline r63 \
  --writers-stopped --backup-confirmed
```

After `prepared` or `already_present`, run the catalog plan.

```sh
python3 upgrade.py plan --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --database "$db" \
  --defaults-file "$client_cnf" --native-baseline r63
```

Apply only when the plan reports `ready`.

```sh
python3 upgrade.py apply --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --database "$db" \
  --defaults-file "$client_cnf" --native-baseline r63 \
  --writers-stopped --backup-confirmed
```

Repeat the catalog plan and confirm `already_applied`. Install the exact matched server package and quest overlays before starting the server. Back up local Lua edits and resolve conflicts on changed paths before reopening access.

### EverForge 0.3.2 managed upgrade

Keep the same r63 Compose project, named volumes, private environment, runtime configuration, and resource overrides. Use the existing EverForge 0.3.2 image on Linux amd64. Verify the selected project and database, stop game and other writers, and keep the project's MariaDB service running. Take and verify the pre-DDL backup before running the helper. The existing updater makes its own backup after the helper step.

Set `bundle` and `client_cnf` to absolute paths under your control. The private client options file must connect to the intended project's internal MariaDB service and be readable by the helper container. The installed EverForge marker selects the baseline. Use the same account for schema planning and preparation, and verify it can inspect the stored routine definition. The server database account needs EXECUTE on the new routine and its usual table permissions. Match your existing MariaDB connection settings. The stock isolated Ubuntu Compose setup uses `protocol=TCP` and `skip-ssl` in its private client options. Use your deployment’s verified TLS settings if applicable.

```sh
bundle=/absolute/path/to/extracted-upgrade
client_cnf=/secure/peq-client.cnf
manifest_sha=b794fe12dbf81b94a4e1bb548de2f8e5e5e5fc4f6a2c6e30bec673a3651c9d99

docker compose --profile '*' run --rm --no-deps -T \
  --volume "$bundle:/upgrade-input:ro" \
  --volume "$client_cnf:/run/peq-client.cnf:ro" \
  --entrypoint python3 server /upgrade-input/schema-bootstrap.py plan \
  --manifest /upgrade-input/UPGRADE-MANIFEST.json --manifest-sha256 "$manifest_sha" \
  --database peq_full --defaults-file /run/peq-client.cnf
```

On `needs_schema`, use the same command with `apply` in place of `plan` and append `--writers-stopped --backup-confirmed`. After `prepared` or `already_present`, use the existing updater from the original setup directory with the same Compose selection.

```sh
python3 everforge.py update rof2-ci-r64-a1-3d9f761dc6a2 \
  --manifest "$bundle/UPGRADE-MANIFEST.json" \
  --manifest-sha256 "$manifest_sha"
```

Verify the update succeeded before restarting game services that remain stopped. Check World and Zone registration and the expected loaded quest files.

### Interruption and recovery

If either phase stops unexpectedly, keep writers stopped and rerun its read-only plan. `already_present` confirms the expected tables and stored routine. `already_applied` confirms the catalog ledger committed. If a plan reports a conflict or a different schema, investigate the reported difference before writing. For a full rollback after either phase, restore the verified pre-DDL backup and the matching r63 server files in a separate recovery environment before switching back.

## Standalone MariaDB Void F upgrade from r62 to r63

Use this package for a compatible existing [r62 PEQ database](https://github.com/nightstalker6669/EQEmu-Database/releases/tag/peq-rof2-2026-12-05-corrupted-tov). It adds the Seeds of Destruction progression needed to earn Void F. The guarded migration keeps existing player and mission history and adds the Void F rule. The standalone runner checks the starting schema and required content before writing. If the plan reports a conflict, review the named rows and resolve it before applying.

[Upgrade ZIP](https://github.com/nightstalker6669/EQEmu-Database/releases/download/peq-rof2-2026-12-11-sod-void-f/PEQ-RoF2-upgrade-r62-to-r63.zip) · [ZIP checksum](https://github.com/nightstalker6669/EQEmu-Database/releases/download/peq-rof2-2026-12-11-sod-void-f/PEQ-RoF2-upgrade-r62-to-r63.zip.sha256)

Verify the ZIP with `sha256sum -c PEQ-RoF2-upgrade-r62-to-r63.zip.sha256`. Extract it and run `sha256sum -c SHA256SUMS` in the extracted directory. Keep the bundled Python runner, manifest, and SQL member together. Use Python 3, the MariaDB client, and a private client options file. Substitute your own options-file path and database name. Use `--native-baseline r62` for a known standalone r62 installation.

```sh
manifest_sha=f89a6e232e4b12a558492b250e4ddfa12163adee510d671230862bccfea0eaee
python3 upgrade.py plan --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --defaults-file /secure/peq-client.cnf \
  --database peq_full --native-baseline r62
```

When the plan reports `ready`, stop the game, editors, and all other database writers. Verify a restorable backup of the database, server files, quests and configuration. Apply with the same settings:

```sh
python3 upgrade.py apply --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --defaults-file /secure/peq-client.cnf \
  --database peq_full --native-baseline r62 --writers-stopped --backup-confirmed
```

Run the same plan again to confirm `already_applied`. Install the matched r63 runtime before reopening access. Install the quest overlays from the matching r63 package. Back up local quest edits and resolve conflicts on changed paths before opening access. Use the runner to apply the SQL so the content and migration ledger commit together. If an interruption leaves the outcome unclear, rerun the plan before attempting recovery. The package README covers status codes and rollback.

## EverForge 0.3.2 managed Void F upgrade from r62 to r63

Use the published [EverForge 0.3.2 image](https://hub.docker.com/r/nightsta69/everforge-rof2/tags) on Linux amd64. Keep the existing r62 Compose project, database and server-data volumes, private environment, and resource overrides. Use the host helper with the `update` command and the verified r62 → r63 bundle above. EverForge 0.3.1’s built-in updater predates this bundle format.

Verify the server image digest against the tested EverForge 0.3.2 image. If needed, add this override to your existing Compose file list.

```yaml
services:
  server:
    image: nightsta69/everforge-rof2@sha256:2e94c6e9b398f2f22c0d09cc196f674a1e97d66cf1f72b4cb91acf72751b13e0
```

Confirm the server image in `docker compose config --images`. Verify a restorable backup, keep MariaDB running, and stop external writers and local file edits. From the existing setup directory, run:

```sh
python3 everforge.py update rof2-ci-r63-a1-0e84a8fc6fb6 \
  --manifest /absolute/path/to/extracted/UPGRADE-MANIFEST.json \
  --manifest-sha256 f89a6e232e4b12a558492b250e4ddfa12163adee510d671230862bccfea0eaee
```

The helper stops Compose writers, verifies a private backup, applies the migration, installs the r63 runtime, and refreshes its caches. The upgrade preserves prior mission history and existing rules while adding the Void F rule. The helper restarts services that were running before the update. If only MariaDB was running, start the server after the update succeeds and verify its health.

If a pending upgrade blocks startup, keep writers stopped and rerun the exact same command after resolving the reported failure. To reverse a committed transition, verify the saved backup in a separate recovery project and pair it with the r62 runtime before switching back.

## Two-phase Corrupted Temple of Veeshan upgrade from r61 to r62

The schema helper prepares the Corrupted Temple of Veeshan receipt tables and routine. The existing v2 runner applies the catalog and records the upgrade.

[Upgrade ZIP](https://github.com/nightstalker6669/EQEmu-Database/releases/download/peq-rof2-2026-12-05-corrupted-tov/PEQ-RoF2-upgrade-r61-to-r62.zip) · [ZIP checksum](https://github.com/nightstalker6669/EQEmu-Database/releases/download/peq-rof2-2026-12-05-corrupted-tov/PEQ-RoF2-upgrade-r61-to-r62.zip.sha256)

Verify the ZIP with `sha256sum -c PEQ-RoF2-upgrade-r61-to-r62.zip.sha256`. Extract it and run `sha256sum -c SHA256SUMS` in the extracted directory. Keep the bundled helper, runner, manifest, and both SQL files together. Stop all game and database writers. Make and verify a restorable backup of the database and local runtime files before the schema step. Keep the original backup until both phases and the runtime startup checks pass.

### Standalone MariaDB

Use Python 3, the MariaDB client, and a private client options file. Substitute the actual database name and options-file path. Use `--native-baseline r61` for a known standalone r61 installation. Run both schema commands with the same database account. It must be able to inspect the exact stored routine definition and prepare the required objects. The server database account needs EXECUTE on the new routine and its usual table permissions.

```sh
manifest_sha=f12b8846e3261a588b79974ab7589dec5774a8f91d50d5e66f9e252474f1e9ac
db=peq_full
client_cnf=/secure/peq-client.cnf

python3 schema-bootstrap.py plan --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --database "$db" \
  --defaults-file "$client_cnf" --native-baseline r61
```

When the plan reports `needs_schema`, apply the schema step with writers stopped and the backup verified. If the plan reports `already_present`, continue to the catalog plan.

```sh
python3 schema-bootstrap.py apply --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --database "$db" \
  --defaults-file "$client_cnf" --native-baseline r61 \
  --writers-stopped --backup-confirmed
```

After `prepared` or `already_present`, run the catalog plan.

```sh
python3 upgrade.py plan --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --database "$db" \
  --defaults-file "$client_cnf" --native-baseline r61
```

Apply only when the plan reports `ready`.

```sh
python3 upgrade.py apply --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --database "$db" \
  --defaults-file "$client_cnf" --native-baseline r61 \
  --writers-stopped --backup-confirmed
```

Repeat the catalog plan and confirm `already_applied`. Install the exact matched server package and quest overlays before starting the server. Back up local Lua edits and resolve conflicts on changed paths before reopening access.

### EverForge 0.3.2 managed upgrade

Keep the same r61 Compose project, named volumes, private environment, runtime configuration, and resource overrides. Use the existing EverForge 0.3.2 image on Linux amd64. Verify the selected project and database, stop game and other writers, and keep the project's MariaDB service running. Take and verify the pre-DDL backup before running the helper. The existing updater makes its own backup after the helper step.

Set `bundle` and `client_cnf` to absolute paths under your control. The private client options file must connect to the intended project's internal MariaDB service and be readable by the helper container. The installed EverForge marker selects the baseline. Use the same account for schema planning and preparation, and verify it can inspect the stored routine definition. The server database account needs EXECUTE on the new routine and its usual table permissions. Match your existing MariaDB connection settings. The stock isolated Ubuntu Compose setup uses `protocol=TCP` and `skip-ssl` in its private client options. Use your deployment’s verified TLS settings if applicable.

```sh
bundle=/absolute/path/to/extracted-upgrade
client_cnf=/secure/peq-client.cnf
manifest_sha=f12b8846e3261a588b79974ab7589dec5774a8f91d50d5e66f9e252474f1e9ac

docker compose --profile '*' run --rm --no-deps -T \
  --volume "$bundle:/upgrade-input:ro" \
  --volume "$client_cnf:/run/peq-client.cnf:ro" \
  --entrypoint python3 server /upgrade-input/schema-bootstrap.py plan \
  --manifest /upgrade-input/UPGRADE-MANIFEST.json --manifest-sha256 "$manifest_sha" \
  --database peq_full --defaults-file /run/peq-client.cnf
```

On `needs_schema`, use the same command with `apply` in place of `plan` and append `--writers-stopped --backup-confirmed`. After `prepared` or `already_present`, use the existing updater from the original setup directory with the same Compose selection.

```sh
python3 everforge.py update rof2-ci-r62-a1-423d82a2b18d \
  --manifest "$bundle/UPGRADE-MANIFEST.json" \
  --manifest-sha256 "$manifest_sha"
```

Verify the update succeeded before restarting game services that remain stopped. Check World and Zone registration and the expected loaded quest files.

### Interruption and recovery

If either phase stops unexpectedly, keep writers stopped and rerun its read-only plan. `already_present` confirms the expected tables and stored routine. `already_applied` confirms the catalog ledger committed. If a plan reports a conflict or a different schema, investigate the reported difference before writing. For a full rollback after either phase, restore the verified pre-DDL backup and the matching r61 server files in a separate recovery environment before switching back.

## Two-phase Tier 3 upgrade from r60 to r61

The schema helper prepares the Tier 3 receipt tables and routine. The existing v2 runner applies the catalog and records the upgrade.

[Upgrade ZIP](https://github.com/nightstalker6669/EQEmu-Database/releases/download/peq-rof2-2026-12-05-rof-tier3-raids/PEQ-RoF2-upgrade-r60-to-r61.zip) · [ZIP checksum](https://github.com/nightstalker6669/EQEmu-Database/releases/download/peq-rof2-2026-12-05-rof-tier3-raids/PEQ-RoF2-upgrade-r60-to-r61.zip.sha256)

Verify the ZIP with `sha256sum -c PEQ-RoF2-upgrade-r60-to-r61.zip.sha256`. Extract it and run `sha256sum -c SHA256SUMS` in the extracted directory. Keep the bundled helper, runner, manifest, and both SQL files together. Stop all game and database writers. Make and verify a restorable backup of the database and local runtime files before the schema step. Keep the original backup until both phases and the runtime startup checks pass.

### Standalone MariaDB

Use Python 3, the MariaDB client, and a private client options file. Substitute the actual database name and options-file path. Use `--native-baseline r60` for a known standalone r60 installation. Run both schema commands with the same database account. It must be able to inspect the exact stored routine definition and prepare the required objects. The server database account needs EXECUTE on the new routine and its usual table permissions.

```sh
manifest_sha=880559f18924afbaf8aafad5598280b414133bcdc6efcf0217695a16670ae5af
db=peq_full
client_cnf=/secure/peq-client.cnf

python3 schema-bootstrap.py plan --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --database "$db" \
  --defaults-file "$client_cnf" --native-baseline r60
```

When the plan reports `needs_schema`, apply the schema step with writers stopped and the backup verified. If the plan reports `already_present`, continue to the catalog plan.

```sh
python3 schema-bootstrap.py apply --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --database "$db" \
  --defaults-file "$client_cnf" --native-baseline r60 \
  --writers-stopped --backup-confirmed
```

After `prepared` or `already_present`, run the catalog plan.

```sh
python3 upgrade.py plan --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --database "$db" \
  --defaults-file "$client_cnf" --native-baseline r60
```

Apply only when the plan reports `ready`.

```sh
python3 upgrade.py apply --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --database "$db" \
  --defaults-file "$client_cnf" --native-baseline r60 \
  --writers-stopped --backup-confirmed
```

Repeat the catalog plan and confirm `already_applied`. Install the exact matched server package and quest overlays before starting the server. Back up local Lua edits and resolve conflicts on changed paths before reopening access.

### EverForge 0.3.2 managed upgrade

Keep the same r60 Compose project, named volumes, private environment, runtime configuration, and resource overrides. Use the existing EverForge 0.3.2 image on Linux amd64. Verify the selected project and database, stop game and other writers, and keep the project's MariaDB service running. Take and verify the pre-DDL backup before running the helper. The existing updater makes its own backup after the helper step.

Set `bundle` and `client_cnf` to absolute paths under your control. The private client options file must connect to the intended project's internal MariaDB service and be readable by the helper container. The installed EverForge marker selects the baseline. Use the same account for schema planning and preparation, and verify it can inspect the stored routine definition. The server database account needs EXECUTE on the new routine and its usual table permissions. Match your existing MariaDB connection settings. The stock isolated Ubuntu Compose setup uses `protocol=TCP` and `skip-ssl` in its private client options. Use your deployment’s verified TLS settings if applicable.

```sh
bundle=/absolute/path/to/extracted-upgrade
client_cnf=/secure/peq-client.cnf
manifest_sha=880559f18924afbaf8aafad5598280b414133bcdc6efcf0217695a16670ae5af

docker compose --profile '*' run --rm --no-deps -T \
  --volume "$bundle:/upgrade-input:ro" \
  --volume "$client_cnf:/run/peq-client.cnf:ro" \
  --entrypoint python3 server /upgrade-input/schema-bootstrap.py plan \
  --manifest /upgrade-input/UPGRADE-MANIFEST.json --manifest-sha256 "$manifest_sha" \
  --database peq_full --defaults-file /run/peq-client.cnf
```

On `needs_schema`, use the same command with `apply` in place of `plan` and append `--writers-stopped --backup-confirmed`. After `prepared` or `already_present`, use the existing updater from the original setup directory with the same Compose selection.

```sh
python3 everforge.py update rof2-ci-r61-a2-df1af55a0133 \
  --manifest "$bundle/UPGRADE-MANIFEST.json" \
  --manifest-sha256 "$manifest_sha"
```

Verify the update succeeded before restarting game services that remain stopped. Check World and Zone registration and the expected loaded quest files.

### Interruption and recovery

If either phase stops unexpectedly, keep writers stopped and rerun its read-only plan. `already_present` confirms the expected tables and stored routine. `already_applied` confirms the catalog ledger committed. If a plan reports a conflict or a different schema, investigate the reported difference before writing. For a full rollback after either phase, restore the verified pre-DDL backup and the matching r60 server files in a separate recovery environment before switching back.

## Two-phase Tier 2 upgrade from r59 to r60

The schema helper prepares the Tier 2 receipt tables and routine. The existing v2 runner applies the catalog and records the upgrade.

[Upgrade ZIP](https://github.com/nightstalker6669/EQEmu-Database/releases/download/peq-rof2-2026-12-05-rof-tier2-raids/PEQ-RoF2-upgrade-r59-to-r60.zip) · [ZIP checksum](https://github.com/nightstalker6669/EQEmu-Database/releases/download/peq-rof2-2026-12-05-rof-tier2-raids/PEQ-RoF2-upgrade-r59-to-r60.zip.sha256)

Verify the ZIP with `sha256sum -c PEQ-RoF2-upgrade-r59-to-r60.zip.sha256`. Extract it and run `sha256sum -c SHA256SUMS` in the extracted directory. Keep the bundled helper, runner, manifest, and both SQL files together. Stop all game and database writers. Make and verify a restorable backup of the database and local runtime files before the schema step. Keep the original backup until both phases and the runtime startup checks pass.

### Standalone MariaDB

Use Python 3, the MariaDB client, and a private client options file. Substitute the actual database name and options-file path. Use `--native-baseline r59` for a known standalone r59 installation. Run both schema commands with the same database account. It must be able to inspect the exact stored routine definition and prepare the required objects. The server database account needs EXECUTE on the new routine.

```sh
manifest_sha=72af7b3fd511acfc0395f1850daa3a7af6ba0741b5f5eeedbfcd8620816e9cf6
db=peq_full
client_cnf=/secure/peq-client.cnf

python3 schema-bootstrap.py plan --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --database "$db" \
  --defaults-file "$client_cnf" --native-baseline r59
```

When the plan reports `needs_schema`, apply the schema step with writers stopped and the backup verified. If the plan reports `already_present`, continue to the catalog plan.

```sh
python3 schema-bootstrap.py apply --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --database "$db" \
  --defaults-file "$client_cnf" --native-baseline r59 \
  --writers-stopped --backup-confirmed
```

After `prepared` or `already_present`, run the catalog plan.

```sh
python3 upgrade.py plan --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --database "$db" \
  --defaults-file "$client_cnf" --native-baseline r59
```

Apply only when the plan reports `ready`.

```sh
python3 upgrade.py apply --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --database "$db" \
  --defaults-file "$client_cnf" --native-baseline r59 \
  --writers-stopped --backup-confirmed
```

Repeat the catalog plan and confirm `already_applied`. Install the exact matched server package and quest overlays before starting the server. Back up local Lua edits and resolve conflicts on changed paths before reopening access.

### EverForge 0.3.2 managed upgrade

Keep the same r59 Compose project, named volumes, private environment, runtime configuration, and resource overrides. Use the existing EverForge 0.3.2 image on Linux amd64. Verify the selected project and database, stop game and other writers, and keep the project's MariaDB service running. Take and verify the pre-DDL backup before running the helper. The existing updater makes its own backup after the helper step.

Set `bundle` and `client_cnf` to absolute paths under your control. The private client options file must connect to the intended project's internal MariaDB service and be readable by the helper container. The installed EverForge marker selects the baseline. Use the same account for schema planning and preparation, and verify it can inspect the stored routine definition. The server database account needs EXECUTE on the new routine. Match your existing MariaDB connection settings. The stock isolated Ubuntu Compose setup uses `protocol=TCP` and `skip-ssl` in its private client options. Use your deployment’s verified TLS settings if applicable.

```sh
bundle=/absolute/path/to/extracted-upgrade
client_cnf=/secure/peq-client.cnf
manifest_sha=72af7b3fd511acfc0395f1850daa3a7af6ba0741b5f5eeedbfcd8620816e9cf6

docker compose --profile '*' run --rm --no-deps -T \
  --volume "$bundle:/upgrade-input:ro" \
  --volume "$client_cnf:/run/peq-client.cnf:ro" \
  --entrypoint python3 server /upgrade-input/schema-bootstrap.py plan \
  --manifest /upgrade-input/UPGRADE-MANIFEST.json --manifest-sha256 "$manifest_sha" \
  --database peq_full --defaults-file /run/peq-client.cnf
```

On `needs_schema`, use the same command with `apply` in place of `plan` and append `--writers-stopped --backup-confirmed`. After `prepared` or `already_present`, use the existing updater from the original setup directory with the same Compose selection.

```sh
python3 everforge.py update rof2-ci-r60-a1-7d035845ea5e \
  --manifest "$bundle/UPGRADE-MANIFEST.json" \
  --manifest-sha256 "$manifest_sha"
```

Verify the update succeeded before restarting game services that remain stopped. Check World and Zone registration and the expected loaded quest files.

### Interruption and recovery

If either phase stops unexpectedly, keep writers stopped and rerun its read-only plan. `already_present` confirms the expected tables and stored routine. `already_applied` confirms the catalog ledger committed. If a plan reports a conflict or a different schema, investigate the reported difference before writing. For a full rollback after either phase, restore the verified pre-DDL backup and the matching r59 server files in a separate recovery environment before switching back.

## Two-phase Tier 1 upgrade from r57 to r59

The schema helper prepares the raid victory receipt table. The existing v2 runner then applies the catalog and records the upgrade.

[Upgrade ZIP](https://github.com/nightstalker6669/EQEmu-Database/releases/download/peq-rof2-2026-12-04-rof-tier1-raids-corrected/PEQ-RoF2-upgrade-r57-to-r59.zip) · [ZIP checksum](https://github.com/nightstalker6669/EQEmu-Database/releases/download/peq-rof2-2026-12-04-rof-tier1-raids-corrected/PEQ-RoF2-upgrade-r57-to-r59.zip.sha256)

Verify the ZIP with `sha256sum -c PEQ-RoF2-upgrade-r57-to-r59.zip.sha256`. Extract it and run `sha256sum -c SHA256SUMS` in the extracted directory. Keep the bundled helper, runner, manifest, and both SQL files together. Stop all game and database writers. Make and verify a restorable backup of the database and local runtime files before the schema step. Keep the original backup until both phases and the runtime startup checks pass.

### Standalone MariaDB

Use Python 3, the MariaDB client, and a private client options file. Substitute the actual database name and options-file path. Use `--native-baseline r57` for a known standalone r57 installation.

```sh
manifest_sha=99d1ca0ad0bdfe35ad38acc398ea647afa381f551b6c5c83e9e91f8d19ab3075
db=peq_full
client_cnf=/secure/peq-client.cnf

python3 schema-bootstrap.py plan --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --database "$db" \
  --defaults-file "$client_cnf" --native-baseline r57
```

When the plan reports `needs_schema`, apply the schema step with writers stopped and the backup verified. If the plan reports `already_present`, continue to the catalog plan.

```sh
python3 schema-bootstrap.py apply --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --database "$db" \
  --defaults-file "$client_cnf" --native-baseline r57 \
  --writers-stopped --backup-confirmed
```

After `prepared` or `already_present`, run the catalog plan.

```sh
python3 upgrade.py plan --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --database "$db" \
  --defaults-file "$client_cnf" --native-baseline r57
```

Apply only when the plan reports `ready`.

```sh
python3 upgrade.py apply --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --database "$db" \
  --defaults-file "$client_cnf" --native-baseline r57 \
  --writers-stopped --backup-confirmed
```

Repeat the catalog plan and confirm `already_applied`. Install the exact matched server package and quest overlays before starting the server. Back up local Lua edits and resolve conflicts on changed paths before reopening access.

### EverForge 0.3.2 managed upgrade

Keep the same r57 Compose project, named volumes, private environment, runtime configuration, and resource overrides. Use the existing EverForge 0.3.2 image on Linux amd64. Verify the selected project and database, stop game and other writers, and keep the project's MariaDB service running. Take and verify the pre-DDL backup before running the helper. The existing updater makes its own backup after the helper step.

Set `bundle` and `client_cnf` to absolute paths under your control. The private client options file must connect to the intended project's internal MariaDB service and be readable by the helper container. The installed EverForge marker selects the baseline. Match your existing MariaDB connection settings. The stock isolated Ubuntu Compose setup uses `protocol=TCP` and `skip-ssl` in its private client options. If your deployment uses TLS, use its verified TLS settings.

```sh
bundle=/absolute/path/to/extracted-upgrade
client_cnf=/secure/peq-client.cnf
manifest_sha=99d1ca0ad0bdfe35ad38acc398ea647afa381f551b6c5c83e9e91f8d19ab3075

docker compose --profile '*' run --rm --no-deps -T \
  --volume "$bundle:/upgrade-input:ro" \
  --volume "$client_cnf:/run/tier1-client.cnf:ro" \
  --entrypoint python3 server /upgrade-input/schema-bootstrap.py plan \
  --manifest /upgrade-input/UPGRADE-MANIFEST.json --manifest-sha256 "$manifest_sha" \
  --database peq_full --defaults-file /run/tier1-client.cnf
```

On `needs_schema`, use the same command with `apply` in place of `plan` and append `--writers-stopped --backup-confirmed`. After `prepared` or `already_present`, use the existing updater from the original setup directory with the same Compose selection.

```sh
python3 everforge.py update rof2-ci-r59-a2-46d77827f527 \
  --manifest "$bundle/UPGRADE-MANIFEST.json" \
  --manifest-sha256 "$manifest_sha"
```

Verify the update succeeded before restarting game services that remain stopped. Check World and Zone registration and the expected loaded quest files.

### Interruption and recovery

If either phase stops unexpectedly, keep writers stopped and rerun its read-only plan. `already_present` confirms the table's expected schema. `already_applied` confirms the catalog ledger committed. If a plan reports a conflict or a different schema, investigate the reported difference before writing. For a full rollback after either phase, restore the verified pre-DDL backup and the matching r57 server files in a separate recovery environment before switching back.

## Standalone MariaDB upgrade from r56 to r57

Use this package for a compatible existing [r56 PEQ database](https://github.com/nightstalker6669/EQEmu-Database/releases/tag/peq-rof2-2026-12-03-rof-partisan-hero). It adds May 2013 Rain of Fear Mercenary progression across ten zones. It preserves the r52 public-zone access changes and your installed expansion, AA, and custom rules. The standalone runner checks the starting schema and required content before writing. If the plan reports a conflict, review the named rows and resolve it before applying.

[Upgrade ZIP](https://github.com/nightstalker6669/EQEmu-Database/releases/download/peq-rof2-2026-12-03-rof-mercenary/PEQ-RoF2-upgrade-r56-to-r57.zip) · [ZIP checksum](https://github.com/nightstalker6669/EQEmu-Database/releases/download/peq-rof2-2026-12-03-rof-mercenary/PEQ-RoF2-upgrade-r56-to-r57.zip.sha256)

Verify the ZIP with `sha256sum -c PEQ-RoF2-upgrade-r56-to-r57.zip.sha256`. Extract it and run `sha256sum -c SHA256SUMS` in the extracted directory. Keep the bundled Python runner, manifest, and SQL member together. Use Python 3, the MariaDB client, and a private client options file. Substitute your own options-file path and database name. Use `--native-baseline r56` for a known standalone r56 installation.

```sh
manifest_sha=638bf584cc18a6e96a4cddf7e3283ac30bdb827ff7027710db03d2b6d8afebd6
python3 upgrade.py plan --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --defaults-file /secure/peq-client.cnf \
  --database peq_full --native-baseline r56
```

When the plan reports `ready`, stop the game, editors, and all other database writers. Verify a restorable backup of the database, server files, quests and configuration. Apply with the same settings:

```sh
python3 upgrade.py apply --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --defaults-file /secure/peq-client.cnf \
  --database peq_full --native-baseline r56 --writers-stopped --backup-confirmed
```

Run the same plan again to confirm `already_applied`. Install the matched r57 runtime before reopening access. Install the quest overlays from the matching r57 package. The new quest overlays replace the existing runtime scripts for Asupi and Master Hunter Jilare. Back up local quest edits and resolve conflicts on those paths before opening access. Use the runner to apply the SQL so the content and migration ledger commit together. If an interruption leaves the outcome unclear, rerun the plan before attempting recovery. The package README covers status codes and rollback.

## EverForge 0.3.2 managed upgrade from r56 to r57

Use the published [EverForge 0.3.2 image](https://hub.docker.com/r/nightsta69/everforge-rof2/tags) on Linux amd64. Keep the existing r56 Compose project, database and server-data volumes, private environment, and resource overrides. Use the host helper with the `update` command and the verified r56→r57 bundle above. EverForge 0.3.1’s built-in updater predates this bundle format.

Use the same server image digest as the r55→r56 managed upgrade below. If needed, add this override to the existing Compose file list:

```yaml
services:
  server:
    image: nightsta69/everforge-rof2@sha256:2e94c6e9b398f2f22c0d09cc196f674a1e97d66cf1f72b4cb91acf72751b13e0
```

Confirm the server image in `docker compose config --images`. Verify a restorable backup, keep MariaDB running, and stop external writers and local file edits. From the existing setup directory, run:

```sh
python3 everforge.py update rof2-ci-r57-a1-59fb556ec062 \
  --manifest /absolute/path/to/extracted/UPGRADE-MANIFEST.json \
  --manifest-sha256 638bf584cc18a6e96a4cddf7e3283ac30bdb827ff7027710db03d2b6d8afebd6
```

The helper stops Compose writers, verifies a private backup, applies the migration, installs the r57 runtime, and refreshes its caches. The upgrade preserves existing rules and prior mission completion history. The helper restarts services that were running before the update. If only MariaDB was running, start the server after the update succeeds and verify its health.

If a pending upgrade blocks startup, keep writers stopped and rerun the exact same command after resolving the reported failure. To reverse a committed transition, verify the saved backup in a separate recovery project and pair it with the r56 runtime before switching back.

## Standalone MariaDB upgrade from r55 to r56

Use this package for a compatible existing [r55 PEQ database](https://github.com/nightstalker6669/EQEmu-Database/releases/tag/peq-rof2-2026-12-03-chapterhouse-of-the-fallen). It adds the combined 29-task May 2013 Rain of Fear Partisan and Hero progression in six zones. It preserves the r52 public-zone access changes and your installed expansion, AA, and custom rules. The standalone runner checks the starting schema and required content before writing. If the plan reports a conflict, review the named rows and resolve it before applying.

[Upgrade ZIP](https://github.com/nightstalker6669/EQEmu-Database/releases/download/peq-rof2-2026-12-03-rof-partisan-hero/PEQ-RoF2-upgrade-r55-to-r56.zip) · [ZIP checksum](https://github.com/nightstalker6669/EQEmu-Database/releases/download/peq-rof2-2026-12-03-rof-partisan-hero/PEQ-RoF2-upgrade-r55-to-r56.zip.sha256)

Verify the ZIP with `sha256sum -c PEQ-RoF2-upgrade-r55-to-r56.zip.sha256`. Extract it and run `sha256sum -c SHA256SUMS` in the extracted directory. Keep the bundled Python runner, manifest, and SQL member together. Use Python 3, the MariaDB client, and a private client options file. Substitute your own options-file path and database name. Use `--native-baseline r55` for a known standalone r55 installation.

```sh
manifest_sha=3a510938958d49c1fa906f2ebcb2ef29a535eb7420af02585821487a99c060ee
python3 upgrade.py plan --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --defaults-file /secure/peq-client.cnf \
  --database peq_full --native-baseline r55
```

When the plan reports `ready`, stop the game, editors, and all other database writers. Verify a restorable backup of the database, server files, quests and configuration. Apply with the same settings:

```sh
python3 upgrade.py apply --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --defaults-file /secure/peq-client.cnf \
  --database peq_full --native-baseline r55 --writers-stopped --backup-confirmed
```

Run the same plan again to confirm `already_applied`. Install the matched r56 runtime before reopening access. Install the quest overlays from the matching r56 package. The 29 quest paths include three existing runtime scripts: `eastwastesshard/player.lua`, `kaelshard/a_frost_giant_commoner.lua`, and `shardslanding/#Harbinger_Glask.lua`. Back up local quest edits and resolve conflicts on those paths before opening access. Use the runner to apply the SQL so the content and migration ledger commit together. If an interruption leaves the outcome unclear, rerun the plan before attempting recovery. The package README covers status codes and rollback.

## EverForge 0.3.2 managed upgrade from r55 to r56

Use the published [EverForge 0.3.2 image](https://hub.docker.com/r/nightsta69/everforge-rof2/tags) on Linux amd64. Keep the existing r55 Compose project, database and server-data volumes, private environment, and resource overrides. Use the host helper with the `update` command and the verified r55→r56 bundle above. EverForge 0.3.1’s built-in updater predates this bundle format.

Use the same server image digest as the r54→r55 managed upgrade below. If needed, add this override to the existing Compose file list:

```yaml
services:
  server:
    image: nightsta69/everforge-rof2@sha256:2e94c6e9b398f2f22c0d09cc196f674a1e97d66cf1f72b4cb91acf72751b13e0
```

Confirm the server image in `docker compose config --images`. Verify a restorable backup, keep MariaDB running, and stop external writers and local file edits. From the existing setup directory, run:

```sh
python3 everforge.py update rof2-ci-r56-a1-60dafd6d87fe \
  --manifest /absolute/path/to/extracted/UPGRADE-MANIFEST.json \
  --manifest-sha256 3a510938958d49c1fa906f2ebcb2ef29a535eb7420af02585821487a99c060ee
```

The helper stops Compose writers, verifies a private backup, applies the migration, installs the r56 runtime, and refreshes its caches. The upgrade preserves existing rules and prior mission completion history. The helper restarts services that were running before the update. If only MariaDB was running, start the server after the update succeeds and verify its health.

If a pending upgrade blocks startup, keep writers stopped and rerun the exact same command after resolving the reported failure. To reverse a committed transition, verify the saved backup in a separate recovery project and pair it with the r55 runtime before switching back.

## Standalone MariaDB upgrade from r54 to r55

Use this package for a compatible existing [r54 PEQ database](https://github.com/nightstalker6669/EQEmu-Database/releases/tag/peq-rof2-2026-12-02-grelleths-palace). It adds the Chapterhouse Partisan chain and the two Hero missions, Run, You Fools! and A Matter of Life and Death. It preserves the r52 public-zone access changes and your installed expansion, AA, and custom rules. The standalone runner checks the starting schema and required content before writing. If the plan reports a conflict, review the named rows and resolve it before applying.

[Upgrade ZIP](https://github.com/nightstalker6669/EQEmu-Database/releases/download/peq-rof2-2026-12-03-chapterhouse-of-the-fallen/PEQ-RoF2-upgrade-r54-to-r55.zip) · [ZIP checksum](https://github.com/nightstalker6669/EQEmu-Database/releases/download/peq-rof2-2026-12-03-chapterhouse-of-the-fallen/PEQ-RoF2-upgrade-r54-to-r55.zip.sha256)

Verify the ZIP with `sha256sum -c PEQ-RoF2-upgrade-r54-to-r55.zip.sha256`. Extract it and run `sha256sum -c SHA256SUMS` in the extracted directory. Keep the bundled Python runner, manifest, and SQL member together. Use Python 3, the MariaDB client, and a private client options file. Substitute your own options-file path and database name. Use `--native-baseline r54` for a known standalone r54 installation.

```sh
manifest_sha=9a9cac0aac67a239904c4c72aee09e320544a647b808666b2bb1143a066dfd82
python3 upgrade.py plan --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --defaults-file /secure/peq-client.cnf \
  --database peq_full --native-baseline r54
```

When the plan reports `ready`, stop the game, editors, and all other database writers. Verify a restorable backup of the database, server files, quests and configuration. Apply with the same settings:

```sh
python3 upgrade.py apply --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --defaults-file /secure/peq-client.cnf \
  --database peq_full --native-baseline r54 --writers-stopped --backup-confirmed
```

Run the same plan again to confirm `already_applied`. Install the matched r55 runtime before reopening access. Install the 13 Chapterhouse quest files listed in the r55 manifest under `quest_overlay_files`, including the 12 `chapterhouse` zone scripts and `lua_modules/chapterhouse_progression.lua`. Keep unrelated quest files and resolve any conflicts on those paths before opening access. Use the runner to apply the SQL so the content and migration ledger commit together. If an interruption leaves the outcome unclear, rerun the plan before attempting recovery. The package README covers status codes and rollback.

## EverForge 0.3.2 managed upgrade from r54 to r55

Use the published [EverForge 0.3.2 image](https://hub.docker.com/r/nightsta69/everforge-rof2/tags) on Linux amd64. Keep the existing r54 Compose project, database and server-data volumes, private environment, and resource overrides. Use the host helper with the `update` command and the verified r54→r55 bundle above. EverForge 0.3.1’s built-in updater predates this bundle format.

Use the same server image digest as the r53→r54 managed upgrade below. If needed, add this override to the existing Compose file list:

```yaml
services:
  server:
    image: nightsta69/everforge-rof2@sha256:2e94c6e9b398f2f22c0d09cc196f674a1e97d66cf1f72b4cb91acf72751b13e0
```

Confirm the server image in `docker compose config --images`. Verify a restorable backup, keep MariaDB running, and stop external writers and local file edits. From the existing setup directory, run:

```sh
python3 everforge.py update rof2-ci-r55-a1-0fa5f8174e3b \
  --manifest /absolute/path/to/extracted/UPGRADE-MANIFEST.json \
  --manifest-sha256 9a9cac0aac67a239904c4c72aee09e320544a647b808666b2bb1143a066dfd82
```

The helper stops Compose writers, verifies a private backup, applies the migration, installs the r55 runtime, and refreshes its caches. The upgrade preserves existing rules and prior mission completion history. The helper restarts services that were running before the update. If only MariaDB was running, start the server after the update succeeds and verify its health.

If a pending upgrade blocks startup, keep writers stopped and rerun the exact same command after resolving the reported failure. To reverse a committed transition, verify the saved backup in a separate recovery project and pair it with the r54 runtime before switching back.

## Standalone MariaDB upgrade from r53 to r54

Use this package for a compatible existing [r53 PEQ database](https://github.com/nightstalker6669/EQEmu-Database/releases/tag/peq-rof2-2026-12-02-evantil). It adds the six shared Grelleth’s Palace Partisan tasks and the two Hero missions, The Machinations of Kotul and The Queen’s Decree. It preserves the r52 public-zone access changes and your installed expansion, AA, and custom rules. The standalone runner checks the starting schema and required content before writing. If the plan reports a conflict, review the named rows and resolve it before applying.

[Upgrade ZIP](https://github.com/nightstalker6669/EQEmu-Database/releases/download/peq-rof2-2026-12-02-grelleths-palace/PEQ-RoF2-upgrade-r53-to-r54.zip) · [ZIP checksum](https://github.com/nightstalker6669/EQEmu-Database/releases/download/peq-rof2-2026-12-02-grelleths-palace/PEQ-RoF2-upgrade-r53-to-r54.zip.sha256)

Verify the ZIP with `sha256sum -c PEQ-RoF2-upgrade-r53-to-r54.zip.sha256`. Extract it and run `sha256sum -c SHA256SUMS` in the extracted directory. Keep the bundled Python runner, manifest, and SQL member together. Use Python 3, the MariaDB client, and a private client options file. Substitute your own options-file path and database name. Use `--native-baseline r53` for a known standalone r53 installation.

```sh
manifest_sha=777c511380a0ce48d353492505f83d421cf7265b6ecf1575ccdf772703c25120
python3 upgrade.py plan --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --defaults-file /secure/peq-client.cnf \
  --database peq_full --native-baseline r53
```

When the plan reports `ready`, stop the game, editors, and all other database writers. Verify a restorable backup of the database, server files, quests and configuration. Apply with the same settings:

```sh
python3 upgrade.py apply --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --defaults-file /secure/peq-client.cnf \
  --database peq_full --native-baseline r53 --writers-stopped --backup-confirmed
```

Run the same plan again to confirm `already_applied`. Install the matched r54 runtime before reopening access. Install the eight Grelleth quest files listed in the r54 manifest under `quest_overlay_files`, including the seven `grelleth` zone scripts and `lua_modules/grelleth_progression.lua`. Keep unrelated quest files and resolve any conflicts on those paths before opening access. Use the runner to apply the SQL so the content and migration ledger commit together. If an interruption leaves the outcome unclear, rerun the plan before attempting recovery. The package README covers status codes and rollback.

## EverForge 0.3.2 managed upgrade from r53 to r54

Use the published [EverForge 0.3.2 image](https://hub.docker.com/r/nightsta69/everforge-rof2/tags) on Linux amd64. Keep the existing r53 Compose project, database and server-data volumes, private environment, and resource overrides. Use the host helper with the `update` command and the verified r53→r54 bundle above. EverForge 0.3.1’s built-in updater predates this bundle format.

Use the same server image digest as the r52→r53 managed upgrade below. If needed, add this override to the existing Compose file list:

```yaml
services:
  server:
    image: nightsta69/everforge-rof2@sha256:2e94c6e9b398f2f22c0d09cc196f674a1e97d66cf1f72b4cb91acf72751b13e0
```

Confirm the server image in `docker compose config --images`. Verify a restorable backup, keep MariaDB running, and stop external writers and local file edits. From the existing setup directory, run:

```sh
python3 everforge.py update rof2-ci-r54-a1-fa570755c390 \
  --manifest /absolute/path/to/extracted/UPGRADE-MANIFEST.json \
  --manifest-sha256 777c511380a0ce48d353492505f83d421cf7265b6ecf1575ccdf772703c25120
```

The helper stops Compose writers, verifies a private backup, applies the migration, installs the r54 runtime, and refreshes its caches. The upgrade preserves existing rules and prior mission completion history. The helper restarts services that were running before the update. If only MariaDB was running, start the server after the update succeeds and verify its health.

If a pending upgrade blocks startup, keep writers stopped and rerun the exact same command after resolving the reported failure. To reverse a committed transition, verify the saved backup in a separate recovery project and pair it with the r53 runtime before switching back.

## Standalone MariaDB upgrade from r52 to r53

Use this package for a compatible existing [r52 PEQ database](https://github.com/nightstalker6669/EQEmu-Database/releases/tag/peq-rof2-2026-12-02-public-zone-access). It adds the four Evantil Partisan quests and the Fear Not and Heart of the Oak Hero missions. It preserves the r52 public-zone access changes and your installed expansion, AA, and custom rules. The standalone runner checks the starting schema and required content before writing. If the plan reports a conflict, review the named rows and resolve it before applying.

[Upgrade ZIP](https://github.com/nightstalker6669/EQEmu-Database/releases/download/peq-rof2-2026-12-02-evantil/PEQ-RoF2-upgrade-r52-to-r53.zip) · [ZIP checksum](https://github.com/nightstalker6669/EQEmu-Database/releases/download/peq-rof2-2026-12-02-evantil/PEQ-RoF2-upgrade-r52-to-r53.zip.sha256)

Verify the ZIP with `sha256sum -c PEQ-RoF2-upgrade-r52-to-r53.zip.sha256`. Extract it and run `sha256sum -c SHA256SUMS` in the extracted directory. Keep the bundled Python runner, manifest, and SQL member together. Use Python 3, the MariaDB client, and a private client options file. Substitute your own options-file path and database name. Use `--native-baseline r52` for a known standalone r52 installation.

```sh
manifest_sha=fa9a5458000c3577d2aed734d069d77b1b52aced975b69c3cf7af54f0a783efd
python3 upgrade.py plan --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --defaults-file /secure/peq-client.cnf \
  --database peq_full --native-baseline r52
```

When the plan reports `ready`, stop the game, editors, and all other database writers. Verify a restorable backup of the database, server files, quests and configuration. Apply with the same settings:

```sh
python3 upgrade.py apply --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --defaults-file /secure/peq-client.cnf \
  --database peq_full --native-baseline r52 --writers-stopped --backup-confirmed
```

Run the same plan again to confirm `already_applied`. Install the matched r53 runtime before reopening access. Install the seven Evantil quest files listed in the r53 manifest under `quest_overlay_files`: one under `beastdomain/v0`, five under `eviltree`, and `lua_modules/evantil_progression.lua`. Keep unrelated quest files and resolve any conflicts on those paths before opening access. Use the runner to apply the SQL so the content and migration ledger commit together. If an interruption leaves the outcome unclear, rerun the plan before attempting recovery. The package README covers status codes and rollback.

## EverForge 0.3.2 managed upgrade from r52 to r53

Use the published [EverForge 0.3.2 image](https://hub.docker.com/r/nightsta69/everforge-rof2/tags) on Linux amd64. Keep the existing r52 Compose project, database and server-data volumes, private environment, and resource overrides. Use the host helper with the `update` command and the verified r52→r53 bundle above. EverForge 0.3.1’s built-in updater predates this bundle format.

Use the same server image digest as the r51→r52 managed upgrade below. If needed, add this override to the existing Compose file list:

```yaml
services:
  server:
    image: nightsta69/everforge-rof2@sha256:2e94c6e9b398f2f22c0d09cc196f674a1e97d66cf1f72b4cb91acf72751b13e0
```

Confirm the server image in `docker compose config --images`. Verify a restorable backup, keep MariaDB running, and stop external writers and local file edits. From the existing setup directory, run:

```sh
python3 everforge.py update rof2-ci-r53-a1-efafbf284b81 \
  --manifest /absolute/path/to/extracted/UPGRADE-MANIFEST.json \
  --manifest-sha256 fa9a5458000c3577d2aed734d069d77b1b52aced975b69c3cf7af54f0a783efd
```

The helper stops Compose writers, verifies a private backup, applies the migration, installs the r53 runtime, and refreshes its caches. The upgrade preserves existing rules and prior mission completion history. The helper restarts services that were running before the update. If only MariaDB was running, start the server after the update succeeds and verify its health.

If a pending upgrade blocks startup, keep writers stopped and rerun the exact same command after resolving the reported failure. To reverse a committed transition, verify the saved backup in a separate recovery project and pair it with the r52 runtime before switching back.

## Standalone MariaDB upgrade from r51 to r52

Use this package for a compatible existing [r51 PEQ database](https://github.com/nightstalker6669/EQEmu-Database/releases/tag/peq-rof2-2026-12-02-xorbb-hero). It removes the staff-status requirement from nine public base-zone records and preserves the installed expansion, AA, and custom rules. Ordinary entry requirements still apply, and some of these zones still lack a working public entrance. The standalone runner checks the starting schema and required content before writing. If the plan reports a conflict, review the named rows and resolve it before applying.

[Upgrade ZIP](https://github.com/nightstalker6669/EQEmu-Database/releases/download/peq-rof2-2026-12-02-public-zone-access/PEQ-RoF2-upgrade-r51-to-r52.zip) · [ZIP checksum](https://github.com/nightstalker6669/EQEmu-Database/releases/download/peq-rof2-2026-12-02-public-zone-access/PEQ-RoF2-upgrade-r51-to-r52.zip.sha256)

Verify the ZIP with `sha256sum -c PEQ-RoF2-upgrade-r51-to-r52.zip.sha256`. Extract it and run `sha256sum -c SHA256SUMS` in the extracted directory. Keep the bundled Python runner, manifest, and SQL member together. Use Python 3, the MariaDB client, and a private client options file. Substitute your own options-file path and database name. Use `--native-baseline r51` for a known standalone r51 installation.

```sh
manifest_sha=6521e2920d59947792a154b00e8ba4944d85df469dc41993a24668b89fcb27a5
python3 upgrade.py plan --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --defaults-file /secure/peq-client.cnf \
  --database peq_full --native-baseline r51
```

When the plan reports `ready`, stop the game, editors, and all other database writers. Verify a restorable backup of the database, server files, quests and configuration. Apply with the same settings:

```sh
python3 upgrade.py apply --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --defaults-file /secure/peq-client.cnf \
  --database peq_full --native-baseline r51 --writers-stopped --backup-confirmed
```

Run the same plan again to confirm `already_applied`. Install the matched r52 runtime before reopening access. This update carries forward the same quest files. Keep your local quest edits. Use the runner to apply the SQL so the content and migration ledger commit together. If an interruption leaves the outcome unclear, rerun the plan before attempting recovery. The package README covers status codes and rollback.

## EverForge 0.3.2 managed upgrade from r51 to r52

Use the published [EverForge 0.3.2 image](https://hub.docker.com/r/nightsta69/everforge-rof2/tags) on Linux amd64. Keep the existing r51 Compose project, database and server-data volumes, private environment, and resource overrides. Use the host helper with the `update` command and the verified r51→r52 bundle above. EverForge 0.3.1’s built-in updater predates this bundle format.

Use the same server image digest as the r50→r51 managed upgrade below. If needed, add this override to the existing Compose file list:

```yaml
services:
  server:
    image: nightsta69/everforge-rof2@sha256:2e94c6e9b398f2f22c0d09cc196f674a1e97d66cf1f72b4cb91acf72751b13e0
```

Confirm the server image in `docker compose config --images`. Verify a restorable backup, keep MariaDB running, and stop external writers and local file edits. From the existing setup directory, run:

```sh
python3 everforge.py update rof2-ci-r52-a1-9bb972073981 \
  --manifest /absolute/path/to/extracted/UPGRADE-MANIFEST.json \
  --manifest-sha256 6521e2920d59947792a154b00e8ba4944d85df469dc41993a24668b89fcb27a5
```

The helper stops Compose writers, verifies a private backup, applies the migration, installs the r52 runtime, and refreshes its caches. The upgrade preserves existing rules and prior mission completion history. The helper restarts services that were running before the update. If only MariaDB was running, start the server after the update succeeds and verify its health.

If a pending upgrade blocks startup, keep writers stopped and rerun the exact same command after resolving the reported failure. To reverse a committed transition, verify the saved backup in a separate recovery project and pair it with the r51 runtime before switching back.

## Standalone MariaDB upgrade from r50 to r51

Use this package for a compatible existing [r50 PEQ database](https://github.com/nightstalker6669/EQEmu-Database/releases/tag/peq-rof2-2026-12-02-battle-for-rivervale). It adds The Return of King Xorbb and Find the Gems… Or Die! while preserving the installed expansion, AA, and custom rules. Completing both missions and The Battle for Rivervale earns the Valley of King Xorbb Hero achievement. The standalone runner checks the starting schema and required content before writing. If the plan reports a conflict, review the named rows and resolve it before applying.

[Upgrade ZIP](https://github.com/nightstalker6669/EQEmu-Database/releases/download/peq-rof2-2026-12-02-xorbb-hero/PEQ-RoF2-upgrade-r50-to-r51.zip) · [ZIP checksum](https://github.com/nightstalker6669/EQEmu-Database/releases/download/peq-rof2-2026-12-02-xorbb-hero/PEQ-RoF2-upgrade-r50-to-r51.zip.sha256)

Verify the ZIP with `sha256sum -c PEQ-RoF2-upgrade-r50-to-r51.zip.sha256`. Extract it and run `sha256sum -c SHA256SUMS` in the extracted directory. Keep the bundled Python runner, manifest, and SQL member together. Use Python 3, the MariaDB client, and a private client options file. Substitute your own options-file path and database name. Use `--native-baseline r50` for a known standalone r50 installation.

```sh
manifest_sha=399e75ce433d9239d14680556397c64c449c763da1274ece1ccf3f91b3610262
python3 upgrade.py plan --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --defaults-file /secure/peq-client.cnf \
  --database peq_full --native-baseline r50
```

When the plan reports `ready`, stop the game, editors, and all other database writers. Verify a restorable backup of the database, server files, quests and configuration. Apply with the same settings:

```sh
python3 upgrade.py apply --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --defaults-file /secure/peq-client.cnf \
  --database peq_full --native-baseline r50 --writers-stopped --backup-confirmed
```

Run the same plan again to confirm `already_applied`. Install the matched r51 runtime and the four Valley of King Xorbb quest overlays from its package. Preserve unrelated quests and local edits, and review conflicts on `quests/xorbb/753036.lua`, `quests/xorbb/753191.lua`, `quests/xorbb/v22/753990.lua`, and `quests/xorbb/v23/753995.lua` before reopening access. Use the runner to apply the SQL so the content and migration ledger commit together. If an interruption leaves the outcome unclear, rerun the plan before attempting recovery. The package README covers status codes and rollback.

## EverForge 0.3.2 managed upgrade from r50 to r51

Use the published [EverForge 0.3.2 image](https://hub.docker.com/r/nightsta69/everforge-rof2/tags) on Linux amd64. Keep the existing r50 Compose project, database and server-data volumes, private environment, and resource overrides. Use the host helper with the `update` command and the verified r50→r51 bundle above. EverForge 0.3.1’s built-in updater predates this bundle format.

Use the same server image digest as the r49→r50 managed upgrade below. If needed, add this override to the existing Compose file list:

```yaml
services:
  server:
    image: nightsta69/everforge-rof2@sha256:2e94c6e9b398f2f22c0d09cc196f674a1e97d66cf1f72b4cb91acf72751b13e0
```

Confirm the server image in `docker compose config --images`. Verify a restorable backup, keep MariaDB running, and stop external writers and local file edits. From the existing setup directory, run:

```sh
python3 everforge.py update rof2-ci-r51-a1-635a2bb15cb1 \
  --manifest /absolute/path/to/extracted/UPGRADE-MANIFEST.json \
  --manifest-sha256 399e75ce433d9239d14680556397c64c449c763da1274ece1ccf3f91b3610262
```

The helper stops Compose writers, verifies a private backup, applies the migration, installs the r51 runtime, and refreshes its caches. The upgrade preserves existing rules and prior mission completion history. The helper restarts services that were running before the update. If only MariaDB was running, start the server after the update succeeds and verify its health.

If a pending upgrade blocks startup, keep writers stopped and rerun the exact same command after resolving the reported failure. To reverse a committed transition, verify the saved backup in a separate recovery project and pair it with the r50 runtime before switching back.

## Standalone MariaDB upgrade from r49 to r50

Use this package for a compatible existing [r49 PEQ database](https://github.com/nightstalker6669/EQEmu-Database/releases/tag/peq-rof2-2026-12-02-zalikors-lair). It adds The Battle for Rivervale while preserving the installed expansion, AA, and custom rules. The standalone runner checks the starting schema and required content before writing. If the plan reports a conflict, review the named rows and resolve it before applying.

[Upgrade ZIP](https://github.com/nightstalker6669/EQEmu-Database/releases/download/peq-rof2-2026-12-02-battle-for-rivervale/PEQ-RoF2-upgrade-r49-to-r50.zip) · [ZIP checksum](https://github.com/nightstalker6669/EQEmu-Database/releases/download/peq-rof2-2026-12-02-battle-for-rivervale/PEQ-RoF2-upgrade-r49-to-r50.zip.sha256)

Verify the ZIP with `sha256sum -c PEQ-RoF2-upgrade-r49-to-r50.zip.sha256`. Extract it and run `sha256sum -c SHA256SUMS` in the extracted directory. Keep the bundled Python runner, manifest, and SQL member together. Use Python 3, the MariaDB client, and a private client options file. Substitute your own options-file path and database name. Use `--native-baseline r49` for a known standalone r49 installation.

```sh
manifest_sha=10dbc9e44f366f64791e785c644b9dece0b7f9654d77a6255885a84106a7015b
python3 upgrade.py plan --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --defaults-file /secure/peq-client.cnf \
  --database peq_full --native-baseline r49
```

When the plan reports `ready`, stop the game, editors, and all other database writers. Verify a restorable backup of the database, server files, quests and configuration. Apply with the same settings:

```sh
python3 upgrade.py apply --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --defaults-file /secure/peq-client.cnf \
  --database peq_full --native-baseline r49 --writers-stopped --backup-confirmed
```

Run the same plan again to confirm `already_applied`. Install the matched r50 runtime and both Valley of King Xorbb quest overlays from its package. Preserve unrelated quests and local edits, and review conflicts on `quests/xorbb/753036.lua` and `quests/xorbb/v21/753985.lua` before reopening access. Use the runner to apply the SQL so the content and migration ledger commit together. If an interruption leaves the outcome unclear, rerun the plan before attempting recovery. The package README covers status codes and rollback.

## EverForge 0.3.2 managed upgrade from r49 to r50

Use the published [EverForge 0.3.2 image](https://hub.docker.com/r/nightsta69/everforge-rof2/tags) on Linux amd64. Keep the existing r49 Compose project, database and server-data volumes, private environment, and resource overrides. Use the host helper with the `update` command and the verified r49→r50 bundle above. EverForge 0.3.1’s built-in updater predates this bundle format.

Use the same server image digest as the r48→r49 managed upgrade below. If needed, add this override to the existing Compose file list:

```yaml
services:
  server:
    image: nightsta69/everforge-rof2@sha256:2e94c6e9b398f2f22c0d09cc196f674a1e97d66cf1f72b4cb91acf72751b13e0
```

Confirm the server image in `docker compose config --images`. Verify a restorable backup, keep MariaDB running, and stop external writers and local file edits. From the existing setup directory, run:

```sh
python3 everforge.py update rof2-ci-r50-a1-9b7e60661fb6 \
  --manifest /absolute/path/to/extracted/UPGRADE-MANIFEST.json \
  --manifest-sha256 10dbc9e44f366f64791e785c644b9dece0b7f9654d77a6255885a84106a7015b
```

The helper stops Compose writers, verifies a private backup, applies the migration, installs the r50 runtime, and refreshes its caches. The upgrade preserves existing rules and prior mission completion history. The helper restarts services that were running before the update. If only MariaDB was running, start the server after the update succeeds and verify its health.

If a pending upgrade blocks startup, keep writers stopped and rerun the exact same command after resolving the reported failure. To reverse a committed transition, verify the saved backup in a separate recovery project and pair it with the r49 runtime before switching back.

## Standalone MariaDB upgrade from r48 to r49

Use this package for a compatible existing [r48 PEQ database](https://github.com/nightstalker6669/EQEmu-Database/releases/tag/peq-rof2-2026-12-02-breeding-ancients). It adds Zalikor’s Lair while preserving the installed expansion, AA, and custom rules. The standalone runner checks the starting schema and required content before writing. If the plan reports a conflict, review the named rows and resolve it before applying.

[Upgrade ZIP](https://github.com/nightstalker6669/EQEmu-Database/releases/download/peq-rof2-2026-12-02-zalikors-lair/PEQ-RoF2-upgrade-r48-to-r49.zip) · [ZIP checksum](https://github.com/nightstalker6669/EQEmu-Database/releases/download/peq-rof2-2026-12-02-zalikors-lair/PEQ-RoF2-upgrade-r48-to-r49.zip.sha256)

Verify the ZIP with `sha256sum -c PEQ-RoF2-upgrade-r48-to-r49.zip.sha256`. Extract it and run `sha256sum -c SHA256SUMS` in the extracted directory. Keep the bundled Python runner, manifest, and SQL member together. Use Python 3, the MariaDB client, and a private client options file. Substitute your own options-file path and database name. Use `--native-baseline r48` for a known standalone r48 installation.

```sh
manifest_sha=d2da36081aa38f5739d5c818ae56c82c5ff44e53186360414e08c5bc685570bd
python3 upgrade.py plan --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --defaults-file /secure/peq-client.cnf \
  --database peq_full --native-baseline r48
```

When the plan reports `ready`, stop the game, editors, and all other database writers. Verify a restorable backup of the database, server files, quests and configuration. Apply with the same settings:

```sh
python3 upgrade.py apply --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --defaults-file /secure/peq-client.cnf \
  --database peq_full --native-baseline r48 --writers-stopped --backup-confirmed
```

Run the same plan again to confirm `already_applied`. Install the matched r49 runtime and both Breeding Grounds quest overlays from its package. Preserve unrelated quests and local edits, and review conflicts on `quests/breedinggrounds/v0/757047.lua` and `quests/breedinggrounds/v22/757985.lua` before reopening access. Use the runner to apply the SQL so the content and migration ledger commit together. If an interruption leaves the outcome unclear, rerun the plan before attempting recovery. The package README covers status codes and rollback.

## EverForge 0.3.2 managed upgrade from r48 to r49

Use the published [EverForge 0.3.2 image](https://hub.docker.com/r/nightsta69/everforge-rof2/tags) on Linux amd64. Keep the existing r48 Compose project, database and server-data volumes, private environment, and resource overrides. Use the host helper with the `update` command and the verified r48→r49 bundle above. EverForge 0.3.1’s built-in updater predates this bundle format.

Use the same server image digest as the r47→r48 managed upgrade below. If needed, add this override to the existing Compose file list:

```yaml
services:
  server:
    image: nightsta69/everforge-rof2@sha256:2e94c6e9b398f2f22c0d09cc196f674a1e97d66cf1f72b4cb91acf72751b13e0
```

Confirm the server image in `docker compose config --images`. Verify a restorable backup, keep MariaDB running, and stop external writers and local file edits. From the existing setup directory, run:

```sh
python3 everforge.py update rof2-ci-r49-a1-60161ec1831d \
  --manifest /absolute/path/to/extracted/UPGRADE-MANIFEST.json \
  --manifest-sha256 d2da36081aa38f5739d5c818ae56c82c5ff44e53186360414e08c5bc685570bd
```

The helper stops Compose writers, verifies a private backup, applies the migration, installs the r49 runtime, and refreshes its caches. The upgrade preserves existing rules and prior Rise completion history. The helper restarts services that were running before the update. If only MariaDB was running, start the server after the update succeeds and verify its health.

If a pending upgrade blocks startup, keep writers stopped and rerun the exact same command after resolving the reported failure. To reverse a committed transition, verify the saved backup in a separate recovery project and pair it with the r48 runtime before switching back.

## Standalone MariaDB upgrade from r47 to r48

Use this package for a compatible existing [r47 PEQ database](https://github.com/nightstalker6669/EQEmu-Database/releases/tag/peq-rof2-2026-11-29-default-era). It adds the Breeding Grounds Partisan chain and The Rise of the Ancients while preserving the installed expansion, AA, and custom rules. The standalone runner checks the starting schema and required content before writing. If the plan reports a conflict, review the named rows and resolve it before applying.

[Upgrade ZIP](https://github.com/nightstalker6669/EQEmu-Database/releases/download/peq-rof2-2026-12-02-breeding-ancients/PEQ-RoF2-upgrade-r47-to-r48.zip) · [ZIP checksum](https://github.com/nightstalker6669/EQEmu-Database/releases/download/peq-rof2-2026-12-02-breeding-ancients/PEQ-RoF2-upgrade-r47-to-r48.zip.sha256)

Verify the ZIP with `sha256sum -c PEQ-RoF2-upgrade-r47-to-r48.zip.sha256`. Extract it and run `sha256sum -c SHA256SUMS` in the extracted directory. Keep the bundled Python runner, manifest, and SQL member together. Use Python 3, the MariaDB client, and a private client options file. Substitute your own options-file path and database name. Use `--native-baseline r47` for a known standalone r47 installation.

```sh
manifest_sha=5a9fa3a26c358645215795885dd232a6adc86d197298fe04c79e4a3c1a7d0c2d
python3 upgrade.py plan --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --defaults-file /secure/peq-client.cnf \
  --database peq_full --native-baseline r47
```

When the plan reports `ready`, stop the game, editors, and all other database writers. Verify a restorable backup of the database, server files, quests and configuration. Apply with the same settings:

```sh
python3 upgrade.py apply --manifest UPGRADE-MANIFEST.json \
  --manifest-sha256 "$manifest_sha" --defaults-file /secure/peq-client.cnf \
  --database peq_full --native-baseline r47 --writers-stopped --backup-confirmed
```

Run the same plan again to confirm `already_applied`. Install the matched r48 runtime and the six Breeding Grounds quest overlays from its package. Preserve unrelated quests and local edits, and review conflicts on the six changed files before reopening access. Use the runner to apply the SQL so the content and migration ledger commit together. If an interruption leaves the outcome unclear, rerun the plan before attempting recovery. The package README covers status codes and rollback.

**EverForge 0.3.1 supports the r46→r47 managed upgrade below. Its built-in update command is incompatible with this r47→r48 bundle. For a managed r47 installation, use the 0.3.2 companion below.**

## EverForge 0.3.2 managed upgrade from r47 to r48

Use the [EverForge 0.3.2 companion image](https://hub.docker.com/r/nightsta69/everforge-rof2/tags) for this upgrade on Linux amd64 with Docker Compose. It was verified with the official r48 Linux runtime and the r47→r48 upgrade ZIP above. The test retained the existing database and server volumes, a character and inventory, custom rules, configuration, and two local quest edits.

Keep the existing r47 Compose project, MariaDB and server-data volumes, private environment, and resource overrides. Use the EverForge host helper with the `update` command from the 0.3.1 setup described below. Keep the verified, extracted r47→r48 upgrade bundle together. Verify a restorable backup of the existing installation and stop external writers and local file edits before proceeding.

Add this override to the end of the existing project's Compose file list, preserving all other files and overrides:

```yaml
services:
  server:
    image: nightsta69/everforge-rof2@sha256:2e94c6e9b398f2f22c0d09cc196f674a1e97d66cf1f72b4cb91acf72751b13e0
```

From the existing setup directory, confirm that `docker compose config --images` lists that digest for the server. Keep MariaDB running and run:

```sh
python3 everforge.py update rof2-ci-r48-a1-7c71fdd3191e \
  --manifest /absolute/path/to/extracted/UPGRADE-MANIFEST.json \
  --manifest-sha256 5a9fa3a26c358645215795885dd232a6adc86d197298fe04c79e4a3c1a7d0c2d
```

The helper stops Compose writers, verifies a private backup, applies the migration while preserving rules, then installs the paired runtime and refreshes its caches. It restarts the services that were running before the update. If only MariaDB was running, start the server after the update succeeds and verify its health.

If startup is blocked by a pending upgrade, keep writers stopped. After resolving the reported error, rerun the same command with the same target, manifest and rule policy. Keep the backup in `/data/admin/upgrade-backup-*` private. To reverse a committed upgrade, restore the backup in a separate recovery project and verify the paired r47 runtime and database before switching back.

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

## EverForge 0.3.1 managed upgrade from r46 to r47

The Linux amd64 Compose upgrade was verified with the default preserve policy, including r47 startup, restoring the pre-upgrade backup into a separate database, and resuming an interrupted cutover. This procedure covers the core server. Use the same r46 Compose project, MariaDB and server-data volumes, private environment, and resource overrides. Keep MariaDB running and stop any external database writers and local file edits during the upgrade.

Use [EverForge `0.3.1`](https://hub.docker.com/r/nightsta69/everforge-rof2/tags) at manifest digest `sha256:1410fe90af253caf65be2576a02f8288bb57e441ce09f351b8ecd98425b9c73e`. From the existing setup directory, save your current helper as a backup and extract the updated helper from the pinned image without starting the game:

```sh
image=nightsta69/everforge-rof2@sha256:1410fe90af253caf65be2576a02f8288bb57e441ce09f351b8ecd98425b9c73e
cp -p everforge.py everforge.py.r46-backup
docker run --rm --entrypoint tar "$image" \
  -C /opt/everforge/setup -cf - ./everforge.py | tar -xf - ./everforge.py
```

Set `BOOTSTRAP_IMAGE_TAG=0.3.1` in your existing private `.env`. Keep your existing project name and Compose overrides. Confirm that `docker compose config --images` lists `nightsta69/everforge-rof2:0.3.1` for the server. Use the verified manifest from the upgrade ZIP above:

```sh
python3 everforge.py update rof2-ci-r47-a1-d7ac36f9b3a6 \
  --manifest /absolute/path/to/UPGRADE-MANIFEST.json \
  --manifest-sha256 b791e91f07592b751f0d2728e626ff5a7310da92e6c6789ee1c87b42eb230fb9
```

The helper stops Compose writers, verifies a private database backup, applies the migration, installs the matched r47 runtime and rebuilds its caches. It restarts the services that were running before the update. If the server was already stopped, start it as usual after the command succeeds.

If the cutover is interrupted after the journal is written, startup stays blocked. Fix the reported issue and rerun the same command with the same manifest and rule policy. Keep the private backup under `/data/admin/upgrade-backup-*`. For rollback, restore the backup into a separate empty database and pair it with the saved r46 files and configuration.

## Historical upgrade from Field of Scale r26 to Rathe r2

This specific managed-volume upgrade was verified on **EverForge 0.3.0 with Linux amd64 Docker Compose**. The workflow backed up the existing installation, stopped all writers and applied the guarded Rathe migration and managed-volume marker. It then installed the matched server and applied the eight Rathe quest files separately, preserving 52 existing managed quest files. Windows verification covered CI build, tests and published packages. The historical contract identifies the supported starting state and prerequisites.

[Rathe upgrade contract](https://github.com/nightstalker6669/EQEmu-Database/blob/507facf847cb110528126a932e013035ca584bf7/migrations/rathe/UPGRADE-CONTRACT.json) · [EverForge verification scope](https://github.com/nightstalker6669/EQEmu/blob/develop/docs/rof2/EVERFORGE.md#validation-and-scope)
