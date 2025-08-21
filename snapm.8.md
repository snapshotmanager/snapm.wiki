# SNAPM(8) - Linux Snapshot Manager

## Table of Contents

1. [Name](#name)
2. [Synopsis](#synopsis)
3. [Description](#description)
4. [Options](#options)
5. [Snapshot Sets and Snapshots](#snapshot-sets-and-snapshots)
6. [Commands](#commands)
   - [Snapshot Set Commands](#snapshot-set-commands)
   - [Snapshot Commands](#snapshot-commands)
   - [Plugin Commands](#plugin-commands)
   - [Schedule Commands](#schedule-commands)
7. [Scheduling and Garbage Collection](#scheduling-and-garbage-collection)
8. [Booting and Rolling Back Snapshot Sets](#booting-and-rolling-back-snapshot-sets)
9. [Reporting Commands](#reporting-commands)
10. [Report Fields](#report-fields)
    - [Snapshot Sets](#snapshot-sets-1)
    - [Snapshots](#snapshots-1)
    - [JSON Output](#json-output)
11. [Examples](#examples)
12. [Authors](#authors)
13. [See Also](#see-also)

---

## Name

**Snapm** â€” Linux snapshot manager

## Synopsis

```bash
snapm [global_args] snapset [create | delete | rename | revert | resize | split | activate | deactivate | autoactivate | list | show]

snapm [global_args] snapshot [activate | deactivate | autoactivate | list | show]

snapm [global_args] plugin [list]

snapm [global_args] schedule [create | delete | enable | disable | list | show | gc]
```

### Detailed Command Syntax

```bash
# Snapset commands
snapm snapset create [-b | --bootable] [-r | --revert] [-s | --size-policy policy] [-a | --autoindex] name source[size_policy] ...

snapm snapset delete [name | uuid] [--name name] [--uuid uuid]

snapm snapset rename old_name new_name

snapm snapset revert [name | uuid] [--name name] [--uuid uuid]

snapm snapset resize [name | uuid] [--name name] [--uuid uuid] [-s | --size-policy policy] source[size_policy] ...

snapm snapset split name new_name source ...

snapm snapset activate [name | uuid] [--name name] [--uuid uuid]

snapm snapset deactivate [name | uuid] [--name name] [--uuid uuid]

snapm snapset autoactivate [--yes | --no] [name | uuid] [--name name] [--uuid uuid]

snapm snapset list [name | uuid] [--name name] [--uuid uuid] [--nameprefixes] [--noheadings] [--options fields] [--sort fields] [--rows | --json] [--separator separator]

snapm snapset show [name | uuid] [--members] [--name name] [--uuid uuid] [--json]

# Snapshot commands
snapm snapshot activate [name | uuid] [--name name] [--uuid uuid] [--snapshot-name name] [--snapshot-uuid uuid]

snapm snapshot deactivate [name | uuid] [--name name] [--uuid uuid] [--snapshot-name name] [--snapshot-uuid uuid]

snapm snapshot autoactivate [--yes | --no] [name | uuid] [--name name] [--uuid uuid] [--snapshot-name name] [--snapshot-uuid uuid]

snapm snapshot list [name | uuid] [--name name] [--uuid uuid] [--snapshot-name name] [--snapshot-uuid uuid] [--nameprefixes] [--noheadings] [--options fields] [--sort fields] [--rows | --json] [--separator separator]

snapm snapshot show [name | uuid] [--name name] [--uuid uuid] [--snapshot-name name] [--snapshot-uuid uuid] [--json]

# Plugin commands
snapm plugin list [--nameprefixes] [--noheadings] [--options fields] [--sort fields] [--rows] [--separator separator] [--json]

# Schedule commands
snapm schedule create [-b | --bootable] [-C | --calendarspec calendarspec] [-r | --revert] [-s | --size-policy policy] [-p | --policy-type policy_type] [--keep-count count] [--keep-years years] [--keep-months months] [--keep-weeks weeks] [--keep-days days] [--keep-yearly yearly] [--keep-quarterly quarterly] [--keep-monthly monthly] [--keep-weekly weekly] [--keep-daily daily] [--keep-hourly hourly] schedule_name source[size_policy] ...

snapm schedule delete name

snapm schedule enable name

snapm schedule disable name

snapm schedule list [--nameprefixes] [--noheadings] [--options fields] [--sort fields] [--rows | --json] [--separator separator]

snapm schedule show name

snapm schedule gc name
```

## Description

Snapm is a **snapshot manager** for Linux systems. It manages snapshots taken at a common moment in time as a **snapshot set** ("snapset").

## Options

### Global Options

| Option | Description |
|--------|-------------|
| `-d, --debug debug_flags` | A comma-separated list of subsystem names to enable debugging output for, or 'all' to enable all debugging. Available debug classes: manager, command, plugins, report. |
| `-h, --help` | Display usage information and exit. |
| `-v, --verbose` | Increase verbosity level. Specify multiple times, or set additional debug classes with `--debug` to enable more verbose messages. |
| `-V, --version` | Display the version of snapm and exit. |

### Snapset Creation Options

| Option | Description |
|--------|-------------|
| `-a, --autoindex` | When creating snapshot sets treat **name** as a common basename and generate and append a new, non-negative index value, to create a unique instance name. |
| `-b, --bootable` | When creating snapshot sets automatically create a snapshot boot entry for the set. |
| `-r, --revert` | When creating snapshot sets automatically create a snapshot revert entry for the set. |
| `-s, --size-policy policy` | Specify a default size policy when creating snapshot sets. |

### Selection Options

| Option | Description |
|--------|-------------|
| `-n, --name name` | Specify a snapset name to operate on. |
| `-N, --snapshot-name name` | Specify a snapshot name to operate on. |
| `-u, --uuid uuid` | Specify a snapset uuid to operate on. |
| `-U, --snapshot-uuid uuid` | Specify a snapshot uuid to operate on. |

### Report Options

| Option | Description |
|--------|-------------|
| `--members` | Include individual snapshots in the output of `snapset show` commands. |
| `--name-prefixes, --nameprefixes` | Add a 'SNAPM_' prefix plus the field name to the output. Useful with `--noheadings` to produce a list of field=value pairs. |
| `--no-headings, --noheadings` | Suppress output of report headings. |
| `-o, --options fields` | Specify which fields to display. |
| `-O, --sort sort_fields` | Specify which fields to sort by. |
| `--rows` | Output report columns as rows |
| `--json` | Produce show or list output in JSON notation |
| `--separator separator` | Report field separator |

### Garbage Collection Options

| Option | Description |
|--------|-------------|
| `--keep-count count` | Retain **count** snapshot sets when applying the COUNT garbage collection policy. |
| `--keep-years number_years` | Retain **number_years** snapshot sets when applying the AGE garbage collection policy. |
| `--keep-months number_months` | Retain **number_months** snapshot sets when applying the AGE garbage collection policy. |
| `--keep-weeks number_weeks` | Retain **number_weeks** snapshot sets when applying the AGE garbage collection policy. |
| `--keep-days number_days` | Retain **number_days** snapshot sets when applying the AGE garbage collection policy. |
| `--keep-yearly number_yearly` | Retain **number_yearly** yearly snapshot sets when applying the TIMELINE garbage collection policy. |
| `--keep-quarterly number_quarterly` | Retain **number_quarterly** quarterly snapshot sets when applying the TIMELINE garbage collection policy. |
| `--keep-monthly number_monthly` | Retain **number_monthly** monthly snapshot sets when applying the TIMELINE garbage collection policy. |
| `--keep-weekly number_weekly` | Retain **number_weekly** weekly snapshot sets when applying the TIMELINE garbage collection policy. |
| `--keep-daily number_daily` | Retain **number_daily** daily snapshot sets when applying the TIMELINE garbage collection policy. |
| `--keep-hourly number_hourly` | Retain **number_hourly** hourly snapshot sets when applying the TIMELINE garbage collection policy. |

## Snapshot Sets and Snapshots

Snapm manages named collections of snapshots taken at a common point in time as **snapshot sets**. A snapshot set is created from a list of sources (mount point or block device paths) and allows the state of the system to be captured spanning over several volumes.

### Valid Characters for Snapset Names
- `a-z`, `A-Z`, `0-9`
- `+`, `.`, `-`

Snapshot sets and snapshots are also identified by a unique UUID value. The terms **snapshot set** and **snapset** are used interchangeably in this manual page.

### Plugin Model
A plugin model is used to map mount points or devices onto possible snapshot **providers**. A provider plugin must exist for each source path specified when creating a snapshot set. The current plugins support:
- LVM2 copy-on-write snapshots
- LVM2 thin provisioned snapshots  
- Stratis snapshots

### Snapshot Set and Snapshot Status

Snapshots from different providers may exist in several possible states:
- **Active** or **Inactive** state (some providers allow this control)
- **Invalid** state (when snapshot data store space is completely consumed)
- **Reverting** state (when a revert is executed for a currently mounted snapshot set)

The status of a snapset is an aggregation of the status of the individual snapshots it contains:
- If any snapshots are **Inactive** then the overall status is **Inactive**
- If any snapshots are **Invalid** then the overall status is **Invalid**

### Snapshot Size Policies

An optional size policy hint can be specified when creating a snapshot set, either as a global default or individually for each source path. The policy is used at creation time to check that sufficient space is present.

For snapshot providers that require a fixed space to be allocated for the snapshot, the policy is used to determine the size of the snapshot backing store.

#### Available Size Policy Types

| Policy | Description |
|--------|-------------|
| `FIXED` | A fixed size with optional unit suffix (MiB, GiB, TiB, etc.) |
| `%FREE` | A percentage of the free space available from 0 to 100% |
| `%USED` | A percentage of the space currently consumed on the mount point, as reported by `df`. Values greater than 100% can be used to allow the existing content to be completely overwritten without running out of space. This policy can only be applied to snapshot sources that correspond to mounted file systems. |
| `%SIZE` | A percentage of the size of the origin volume from 0 to 100% |

#### Default Size Policies
- **Mounted volumes** (if none specified): `200%USED`
- **Unmounted block devices**: `25%SIZE`

## Commands

Snapshot manager commands consist of a **type** (`snapset`, `snapshot`, `plugin`, `schedule`), followed by a type-specific subcommand.

### Snapshot Set Commands

#### `snapm snapset create`

Create a new snapshot set using the specified list of mount points and block devices.

The newly created snapset is displayed on the terminal on success:

```bash
# snapm snapset create backup / /home /var /opt /srv
SnapsetName:      backup
Sources:          /, /home, /var, /opt, /srv
NrSnapshots:      5
Time:             2024-12-05 17:46:12
UUID:             87c89914-51a5-5043-8513-667100213243
Status:           Inactive
Autoactivate:     no
Bootable:         no
```

When creating snapshot sets `--bootable` and `--revert` can optionally be used to automatically create snapshot boot and revert boot entries respectively.

A size policy can be specified on the create command line, either as a global default or individually for each source path. To specify a default policy use the `--size-policy` argument. To specify a per-source path size policy append the policy to the source path separated by the `:` character:

```bash
# snapm snapset create backup --size-policy 25%FREE /:4G /home /var
SnapsetName:      backup
Sources:          /, /home, /var
NrSnapshots:      3
Time:             2024-12-05 17:47:19
UUID:             4106d5b5-b521-504d-8822-8826594debb5
Status:           Inactive
Autoactivate:     no
Bootable:         no
```

Snapshot providers that do not allocate a fixed size for snapshot data will check for available space according to the policy at creation time but do not enforce a fixed size for individual snapshots: space is allocated from the available pool on an as-needed basis.

If the `--autoindex` argument is given the **name** given on the command line is treated as a basename and a new, non-negative integer index will be generated and appended to the **name** to construct a new, unique instance name. This can be used to group a series of snapshot sets of the same set of sources that are taken on a recurring schedule.

```bash
# snapm snapset create hourly --autoindex /:5%SIZE /var:5%SIZE
SnapsetName:      hourly.3
Sources:          /, /var
NrSnapshots:      2
Time:             2025-03-26 14:17:18
UUID:             ae082452-7995-5316-ac65-388eadd9879c
Status:           Active
Autoactivate:     yes
Bootable:         no
```

#### `snapm snapset delete`

Delete the specified snapset. The snapset to delete may be specified either by its **name** or **uuid**.

#### `snapm snapset rename`

Rename an existing snapset. The snapset to be renamed is specified as **old_name** and the new name is given as **new_name**.

#### `snapm snapset revert`

Revert an existing snapset, re-setting the content of the origin volumes to the state they were in at the time the snapset was created. The snapset to be reverted may be specified either by its **name** or **uuid**.

Rolling back a snapshot set with mounted and in-use origin volumes will schedule the revert to take place the next time that the volumes are activated, for example by booting into a configured revert boot entry for the snapshot set.

#### `snapm snapset resize`

Resize the members of an existing snapshot set, re-applying size policies to one or more of the snapshots making up the set. The snapshot set to resize may be specified by either its **name** or **uuid**.

For snapshot providers that require a fixed space to be allocated to the snapshot this command will physically resize the corresponding snapshot according to the given size policy (lvm2cow). For snapshot providers that dynamically allocate space the command will check that the requested space is available at the time of the resize command. An error is returned if the specified size policies cannot be satisfied.

Size policies may be specified on a per-source basis using the same syntax as the `snapset create` command. A default size policy can be set using the `--size-policy` argument. If no source paths are specified the command applies the default size policy to each member of the snapshot set.

#### `snapm snapset split`

Split snapshots from an existing snapshot set into a new snapshot set.

Split the snapshot set named **name** into a new snapshot set named **new_name**. Each listed source from **name** is split into the new snapshot set. Sources that are not listed on the command line remain part of the original snapshot set. It is an error to split *all* sources from a snapshot set: in this case use `snapm snapset rename` instead.

#### `snapm snapset activate`

Attempt to activate snapshots making up snapsets. If no argument is given the command will attempt to activate all snapshots of all snapsets present on the system. If a **name** or **uuid** is specified then only that snapset will be activated.

Not all snapshot providers support optional activation for snapshot volumes: for these providers activate and deactivate have no effect on volume availability.

#### `snapm snapset deactivate`

Attempt to deactivate snapshots making up snapsets. If no argument is given the command will attempt to deactivate all snapshots of all snapsets present on the system. If a **name** or **uuid** is specified then only that snapset will be deactivated.

Not all snapshot providers support optional activation for snapshot volumes: for these providers activate and deactivate have no effect on volume availability.

#### `snapm snapset autoactivate`

Enable or disable snapshot autoactivation for snapsets matching selection criteria. Some snapshot providers (lvm2-thin) support optional snapshot volume activation when activating resources for e.g. at boot time. The `snapset autoactivate` subcommand allows control of this behaviour for snapshot sets managed by `snapm`.

#### `snapm snapset list`

Output a tabular report of snapsets.

Displays a report with one snapset per line, containing fields describing the properties of the configured snapshot sets.

The list of fields to display is given with `-o|--options` as a comma separated list of field names. To obtain a list of available fields run `snapm snapset list -o help`. If the list of fields begins with the `+` character the specified fields are appended to the default field list. Otherwise the given list of fields replaces the default set of report fields.

The `--rows`, `--noheadings`, and `--nameprefixes` options can be used to generate output in a machine readable form, suitable for setting shell or environment variables.

Report output may be sorted by multiple user-defined keys using the `--sort` option. The option expects a comma separated list of keys, with optional `+` and `-` prefixes indicating ascending and descending sort for that field respectively.

#### `snapm snapset show`

Display snapsets matching selection criteria on standard out. If the `--members` option is given individual snapshots are included in the output.

### Snapshot Commands

#### `snapm snapshot activate`

Attempt to activate individual snapshots matching selection criteria. If no argument is given the command will attempt to activate all snapshots of all snapsets present on the system. If a snapshot or snapset **name** or **uuid** is specified then only matching volumes will be activated.

Not all snapshot providers support optional activation for snapshot volumes: for these providers activate and deactivate have no effect on volume availability.

#### `snapm snapshot deactivate`

Attempt to deactivate individual snapshots matching selection criteria. If no argument is given the command will attempt to deactivate all snapshots of all snapsets present on the system. If a snapshot or snapset **name** or **uuid** is specified then only matching volumes will be deactivated.

Not all snapshot providers support optional activation for snapshot volumes: for these providers activate and deactivate have no effect on volume availability.

#### `snapm snapshot autoactivate`

Enable or disable snapshot autoactivation for individual snapshots matching selection criteria. Some snapshot providers (lvm2-thin) support optional snapshot volume activation when activating resources for e.g. at boot time. The `snapshot autoactivate` subcommand allows control of this behaviour for individual snapshots managed by `snapm`.

#### `snapm snapshot list`

Output a tabular report of snapshots.

Displays a report with one snapshot per line, containing fields describing the properties of the configured snapshots.

The list of fields to display is given with `--options` as a comma separated list of field names. To obtain a list of available fields run `snapm snapshot list -o help`. If the list of fields begins with the `+` character the specified fields are appended to the default field list. Otherwise the given list of fields replaces the default set of report fields.

The `--rows`, `--noheadings`, and `--nameprefixes` options can be used to generate output in a machine readable form, suitable for setting shell or environment variables.

Report output may be sorted by multiple user-defined keys using the `--sort` option. The option expects a comma separated list of keys, with optional `+` and `-` prefixes indicating ascending and descending sort for that field respectively.

#### `snapm snapshot show`

Display snapshots matching selection criteria on standard out.

### Plugin Commands

#### `snapm plugin list`

Output a tabular report of plugins.

Displays a report with one plugin per line, containing fields describing the properties of the available plugins.

The list of fields to display is given with `--options` as a comma separated list of field names. To obtain a list of available fields run `snapm plugin list -o help`. If the list of fields begins with the `+` character the specified fields are appended to the default field list. Otherwise the given list of fields replaces the default set of report fields.

The `--rows`, `--noheadings`, and `--nameprefixes` options can be used to generate output in a machine readable form, suitable for setting shell or environment variables.

Report output may be sorted by multiple user-defined keys using the `--sort` option. The option expects a comma separated list of keys, with optional `+` and `-` prefixes indicating ascending and descending sort for that field respectively.

### Schedule Commands

#### `snapm schedule create`

Create a new snapshot set schedule.

Create a persistent schedule to automatically create snapshot sets according to the name and arguments given to the `snapm schedule create` command.

New snapshot sets will be automatically created as configured by the specified calendar event expression (`--calendarspec`).

The `snapm schedule create` command accepts the same set of arguments as the `snapm snapset create` command and these are passed on to the snapshot sets created by the schedule.

A garbage collection policy specified by the `--policy-type` and configured by the corresponding `--keep-*` arguments is applied to automatically delete snapshot sets that are no longer required.

Newly created schedules are automatically enabled and will begin creating snapshot sets at the first expiry of the configured calendar expression.

```bash
# snapm schedule create --policy-type count --keep-count 2 --bootable --revert --size-policy 25%SIZE --calendarspec hourly hourly / /var
Name: hourly
SourceSpecs: /, /var
DefaultSizePolicy: 25%SIZE

Autoindex: False
Calendarspec: hourly
Boot: yes
Revert: yes
GcPolicy:
    Name: hourly
    Type: Count
    Params: keep_count=2
Enabled: yes
Running: yes
```

#### `snapm schedule delete`

Delete snapshot set schedule.

Delete an existing snapshot set schedule by name. The specified schedule is disabled and removed from the system. Existing snapshot sets created by the schedule before its deletion remain and continue to be available until deleted by the user.

#### `snapm schedule enable`

Enable existing snapshot set schedule.

Enable an existing snapshot set schedule by name. The specified schedule is enabled and will be started on subsequent reboots. To start the schedule immediately use the `--start` argument.

#### `snapm schedule disable`

Disable existing snapshot set schedule.

Disable an existing snapshot set schedule by name. The specified schedule is stopped and disabled, and will no longer automatically start on subsequent reboots.

#### `snapm schedule list`

Output a tabular report of schedules.

Displays a report with one schedule per line, containing fields describing the properties of the configured schedules.

The list of fields to display is given with `-o|--options` as a comma separated list of field names. To obtain a list of available fields run `snapm schedule list -o help`. If the list of fields begins with the `+` character the specified fields are appended to the default field list. Otherwise the given list of fields replaces the default set of report fields.

The `--rows`, `--noheadings`, and `--nameprefixes` options can be used to generate output in a machine readable form, suitable for setting shell or environment variables.

Report output may be sorted by multiple user-defined keys using the `--sort` option. The option expects a comma separated list of keys, with optional `+` and `-` prefixes indicating ascending and descending sort for that field respectively.

```bash
# snapm schedule list
ScheduleName ScheduleSources         SizePolicy Autoindex OnCalendar     Enabled
custom       /, /home:100%SIZE, /var 50%SIZE    yes       *-*-1 01:00:00 yes
hourly       /, /var                 25%SIZE    no        hourly         yes
```

#### `snapm schedule show`

Display schedule matching selection criteria on standard out.

#### `snapm schedule gc`

Run garbage collection for snapshot set schedule.

Run the configured garbage collection policy for the schedule named **name**. Cleans up snapshot sets created by **name**, applying the configured cleanup policy and parameters given to `snapm schedule create`.

## Scheduling and Garbage Collection

Snapshot manager supports automatically creating snapshot sets according to a user-defined schedule. A **garbage collection policy** provides for automatically cleaning up snapshot sets that are no longer required according to a user defined policy and retention parameters.

Snapshot set schedules are created with the `snapm schedule create` command. The command accepts the same set of arguments as `snapm snapset create` allowing the properties of scheduled snapshot sets to be controlled by the user.

### Garbage Collection Policies

| Policy | Description |
|--------|-------------|
| `ALL` | Retain all snapshot sets. This policy accepts no parameters and never deletes snapshot sets automatically. |
| `COUNT` | Retain a fixed number of snapshot sets. This policy accepts a single parameter, `--keep-count=count` and retains up to *count* snapshot sets. |
| `AGE` | Retain snapshot sets younger than specified age. This policy accepts up to four parameters (`--keep-years=years`, `--keep-months=months`, `--keep-weeks=weeks`, `--keep-days=days`) and retains snapshot sets that were created more recently than the specified age limit. The limit applied is the sum of the parameters given. |
| `TIMELINE` | Retain snapshot sets according to classification. Each snapshot set is classified as *hourly*, *daily*, *weekly*, *monthly*, *quarterly*, or *yearly* according to its creation time: the first snapshot set taken at the beginning of each hour is classified as *hourly*, the first taken after midnight each day as *daily*, the first taken after midnight each Monday as *weekly*, and so on. A fixed number of snapshot sets is retained for each classification according to the value of the `--keep-hourly`, `--keep-daily`, `--keep-monthly`, `--keep-quarterly`, and `--keep-yearly` parameters. |

## Booting and Rolling Back Snapshot Sets

Snapshot manager integrates with the `boom(8)` boot manager to facilitate booting and rolling back snapshot sets. Specifying the `-b|--bootable` or `-r|--revert` arguments when creating a snapshot set will cause `snapm` to create a snapshot boot or revert boot entry respectively. In order for a snapshot set to be made with boot or revert support it must include a snapshot of the root filesystem.

The snapshot boot entry allows the system to boot into the state of the system at the time the snapshot was created. This can be used to inspect the previous state of the system or to quickly recover from a failed update or reconfiguration.

In order to reset the system back to the state at the time the snapshot set was created the revert boot entry is used *after* issuing a `snapm snapset revert` command. After running the `revert` command the system should be rebooted into the revert boot entry. This will start the revert operation on all affected volumes.

**Note:** Rolling back a snapshot set will also destroy the snapshot set since the snapshot volumes are folded back into the origin devices. Following the revert the snapshot set will no longer appear in the output of `snapm snapset list` or `snapm snapset show` commands.

## Reporting Commands

Both the `snapset list` and `snapshot list` commands use a common reporting system to display the results of the query. The selection of fields, and the order in which they are displayed may be controlled to produce custom report formats using the `-o`/`--options` argument. The report output can also be optionally sorted by one or more field values using the `-O`/`--sort` argument.

To display the available fields for a given report type use the special field name *help*:

```bash
# snapm snapset list -o help
Snapshot set Fields
-------------------
  name         - Snapshot set name [str]
  uuid         - Snapshot set UUID [uuid]
  timestamp    - Snapshot set creation time as a UNIX epoch value [num]
  time         - Snapshot set creation time [time]
  nr_snapshots - Number of snapshots [num]
  sources      - Snapshot set sources [strlist]
  mountpoints  - Snapshot set mount points [strlist]
  devices      - Snapshot set devices [strlist]
  status       - Snapshot set status [str]
  autoactivate - Autoactivation status [str]
  bootable     - Configured for snapshot boot [str]
  bootentry    - Snapshot set boot entry [sha]
  revertentry  - Snapshot set revert boot entry [sha]
```

## Report Fields

The `snapm` reports provide several types of field that may be added to the default field set for either snapset or snapshot reports, or used to create custom reports.

### Snapshot Sets

Snapshot set fields provide information about snapsets as a whole, including the name, number of snapshots, mount points, status and UUID.

| Field | Description |
|-------|-------------|
| `name` | The name of this snapshot set. |
| `uuid` | The UUID of this snapshot set. |
| `basename` | The basename of this snapshot set. |
| `index` | The index of this snapshot set, or the special value '-' if this snapshot set does not have recurring instances. |
| `timestamp` | The snapshot set creation time as a UNIX epoch value. |
| `time` | The snapshot set creation time as a human readable string. |
| `nr_snapshots` | The number of snapshots contained in this snapshot set. |
| `sources` | The list of sources (devices or mount points) contained in this snapshot set. |
| `mountpoints` | The list of mount points contained in this snapshot set. |
| `devices` | The list of block devices contained in this snapshot set. |
| `status` | The current status of this snapshot set. Possible values are *Active*, *Inactive*, and *Invalid*. |
| `autoactivate` | The autoactivation setting for this snapshot set. |
| `bootentry` | The **boot identifier** of the boot loader entry configured to boot this snapshot set, or the empty string if no boot entry has been created. |
| `revertentry` | The **boot identifier** of the boot loader entry configured to revert this snapshot set following a merge operation, or the empty string if no revert boot entry has been created. |

### Snapshot Sets

Snapshot set fields provide information about snapsets as a whole, including the name, number of snapshots, mount points, status and UUID.

| Field | Description |
|-------|-------------|
| `name` | The name of this snapshot set. |
| `uuid` | The UUID of this snapshot set. |
| `basename` | The basename of this snapshot set. |
| `index` | The index of this snapshot set, or the special value '-' if this snapshot set does not have recurring instances. |
| `timestamp` | The snapshot set creation time as a UNIX epoch value. |
| `time` | The snapshot set creation time as a human readable string. |
| `nr_snapshots` | The number of snapshots contained in this snapshot set. |
| `sources` | The list of sources (devices or mount points) contained in this snapshot set. |
| `mountpoints` | The list of mount points contained in this snapshot set. |
| `devices` | The list of block devices contained in this snapshot set. |
| `status` | The current status of this snapshot set. Possible values are *Active*, *Inactive*, and *Invalid*. |
| `autoactivate` | The autoactivation setting for this snapshot set. |
| `bootentry` | The **boot identifier** of the boot loader entry configured to boot this snapshot set, or the empty string if no boot entry has been created. |
| `revertentry` | The **boot identifier** of the boot loader entry configured to revert this snapshot set following a merge operation, or the empty string if no revert boot entry has been created. |

### Snapshots

Snapshot fields provide information about the snapshots that make up snapsets, including the fields available in the snapset report as well as fields specific to individual snapshots.

| Field | Description |
|-------|-------------|
| `snapshot_name` | The provider-specific name used to refer to the snapshot. |
| `snapshot_uuid` | The snapshot UUID. |
| `origin` | The origin volume that this snapshot refers to. |
| `mountpoint` | The path to the mount point where this snapshot was taken from. |
| `devpath` | The provider-specific path to the device used to mount this snapshot. |
| `provider` | A string representing the snapshot provider plugin used to create this snapshot. |
| `status` | The current status of this snapshot. Possible values are *Active*, *Inactive*, and *Invalid*. |
| `size` | The size of the snapshot as a human readable string. |
| `free` | The amount of free space available to the snapshot as a human readable string. |
| `size_bytes` | The size of the snapshot in bytes. |
| `free_bytes` | The amount of free space available to the snapshot in bytes. |
| `autoactivate` | Whether this snapshot is configured for autoactivation. |

### JSON Output

Reports can optionally be output in JSON notation by using the `--json` argument.

## Examples

### List the available snapshot sets
```bash
# snapm snapset list
SnapsetName  Time                 NrSnapshots Status   Sources
backup       2024-12-05 17:53:10            4 Active   /, /opt, /srv, /var
userdata     2024-12-05 17:53:22            2 Inactive /data, /home
```

### List the available snapshots
```bash
# snapm snapshot list
SnapsetName  Name                                          Origin              Source  Status   Size     Free     Autoactivate Provider
backup       fedora/root-snapset_backup_1733421190_-       /dev/fedora/root    /       Active     8.8GiB   8.8GiB yes          lvm2-cow
backup       fedora/var-snapset_backup_1733421190_-var     /dev/fedora/var     /var    Active     6.4GiB   6.4GiB yes          lvm2-cow
backup       p1/fs2-snapset_backup_1733421190_-srv         /dev/stratis/p1/fs2 /srv    Active     2.0GiB   3.2GiB yes          stratis
backup       p1/fs1-snapset_backup_1733421190_-opt         /dev/stratis/p1/fs1 /opt    Active     1.0GiB   3.2GiB yes          stratis
```

### List the available snapshots, displaying the basename and index for each
```bash
# snapm snapset list -o+basename,index
SnapsetName  Time                 NrSnapshots Status  Sources  Basename     Index
backup       2025-03-25 18:12:54            2 Invalid /, /var  backup           -
hourly.0     2025-03-26 14:00:00            2 Invalid /, /var  hourly           0
hourly.1     2025-03-26 15:00:00            2 Active  /, /var  hourly           1
hourly.2     2025-03-26 16:00:00            2 Active  /, /var  hourly           2
hourly.3     2025-03-26 17:00:00            2 Active  /, /var  hourly           3
```

### Create a new snapshot set from the mount points /, /home, and /var
```bash
# snapm snapset create backup / /home /var
SnapsetName:      backup
Sources:          /, /home, /var
NrSnapshots:      3
Time:             2024-12-05 17:57:05
UUID:             b9b4cd96-75a5-5826-a26b-b617c06bd877
Status:           Active
Autoactivate:     no
Bootable:         no
```

### Create a bootable snapshot set from the mount points /, /home, and /var
```bash
# snapm snapset create -br upgrade / /home /var
SnapsetName:      upgrade
Sources:          /, /home, /var
NrSnapshots:      3
Time:             2024-12-05 17:58:37
UUID:             1a2b5bc4-e123-5553-a4a3-6ba798baa945
Status:           Active
Autoactivate:     yes
Bootable:         yes
BootEntries:
  SnapshotEntry:  f3a98eb
  RevertEntry:    79bfab1
```

### Delete the snapset named 'backup'
```bash
# snapm snapset delete backup
```

### Activate all snapshot sets with verbose output
```bash
# snapm -v snapset activate
INFO - Activated 2 snapshot sets
```

### Rename the snapset 'backup' to 'oldbackup'
```bash
# snapm snapset rename backup oldbackup
```

### Display the snapset named 'upgrade'
```bash
# snapm snapset show upgrade
SnapsetName:      upgrade
Sources:          /, /var, /home
NrSnapshots:      3
Time:             2024-12-05 17:58:37
UUID:             b5752dfa-b3a0-5a1d-ab1d-0cab2c41e0c9
Status:           Active
Autoactivate:     yes
Bootable:         no
```

### Display the snapshot with UUID b201bdba-89b7-5014-a80d-f5d4b9a690ed
```bash
# snapm snapshot show -U b201bdba-89b7-5014-a80d-f5d4b9a690ed
Name:           fedora/home-snapset_upgrade_1733421517_-home
SnapsetName:    upgrade
Origin:         /dev/fedora/home
Time:           2024-12-05 17:58:37
Source:         /home
MountPoint:     /home
Provider:       lvm2-thin
UUID:           b201bdba-89b7-5014-a80d-f5d4b9a690ed
Status:         Active
Size:           1.0GiB
Free:           1.9GiB
Autoactivate:   yes
DevicePath:     /dev/fedora/home-snapset_upgrade_1733421517_-home
VolumeGroup:    fedora
LogicalVolume:  home-snapset_upgrade_1733421517_-home
```

## Authors

Bryn M. Reeves <bmr@redhat.com>

## See Also

- [systemd.time(7)](https://www.freedesktop.org/software/systemd/man/systemd.time.html)
- [boom(8)](https://github.com/snapshotmanager/boom)
- [Snapm project page](https://github.com/snapshotmanager/snapm)
- [Boom project page](https://github.com/snapshotmanager/boom)
- [LVM2 resource page](https://www.sourceware.org/lvm2/)
- [Stratis resource page](https://stratis-storage.github.io/)

---

*This document was generated from the snapm(8) manual page dated Jun 18 2025.*