## Summary

In [v0.6.0](https://github.com/snapshotmanager/snapm/releases/tag/v0.6.0) there is a potential interaction between `snapm` file system mounts and `podman` `netfs`/`nsfs` mounts for running containers using `netavark` networking. This problem also affects `umount -R` from `util-linux`.

This issue was resolved via a targeted workaround in [v0.7.0](https://github.com/snapshotmanager/snapm/releases/tag/v0.7.0) ([#900](https://github.com/snapshotmanager/snapm/pulls/900)).

## Description of problem

When `podman` containers using `netavark` are in use at the time a snapset is mounted the `snapm snapset umount` command will fail with:

```text
# snapm snapset umount before-upgrade
WARNING - Missing snapshot set submounts for System Root:
WARNING -   Missing: /var/lib/containers/storage/overlay (fedora-var)
ERROR - Command failed: Failed to unmount /run/snapm/mounts/before-upgrade/run/netns/netns-e5d268e0-d43c-b734-3c5f-6bec556c056a (status=32): umount: /run/snapm/mounts/before-upgrade/run/netns/netns-e5d268e0-d43c-b734-3c5f-6bec556c056a: not mounted.
```

The `snapm snapset mount` command also produces a confusing warning message:
```text
# snapm snapset mount before-upgrade
WARNING - Missing snapshot set submounts for System Root:
WARNING -   Missing: /var/lib/containers/storage/overlay (fedora-var)
```

## Issue link

See issue [#586](../issues/586) for more details.

## Workarounds

There are currently two workarounds for this problem:

* Stop all podman containers before running `snapm snapset mount <snapset_name>`. This prevents the problematic mounts from being bound into `snapm`'s mount tree under `/run/snapm/mounts`.

* If that is not possible the mounts can be manually removed using the following commands:

```text
# umount /run/snapm/mounts/before-upgrade/run/netns/netns-e5d268e0-d43c-b734-3c5f-6bec556c056a
# umount /run/snapm/mounts/before-upgrade/run/netns/
# umount /run/snapm/mounts/before-upgrade/run/netns/netns-e5d268e0-d43c-b734-3c5f-6bec556c056a
```

Replacing the example UUIDs with the appropriate values for the running system. The values can be found by examining the output of the `findmnt` command:

```text
# findmnt -R /run/snapm/mounts/before-upgrade/
TARGET                                                                SOURCE                                FSTYPE      OPTIONS
...
│ ├─/run/snapm/mounts/before-upgrade/run/netns                        tmpfs[/netns]                         tmpfs       rw,nosuid,nodev,seclabel,size=799424k,nr_inodes=819200,mode=755,inode6
│ │ └─/run/snapm/mounts/before-upgrade/run/netns/netns-e5d268e0-d43c-b734-3c5f-6bec556c056a
│ │                                                                   nsfs[net:[4026532924]]                nsfs        rw
│ └─/run/snapm/mounts/before-upgrade/run/netns/netns-e5d268e0-d43c-b734-3c5f-6bec556c056a
...
```
The `snapm snapset umount` command can then be used as normal.

## Root cause

The `podman` command mounts the `netns` instance twice. This does not appear to serve a useful purpose and may reflect a bug in `podman` or `netavark`.

## Status

This is resolved in the [v0.7.0](https://github.com/snapshotmanager/snapm/releases/tag/v0.7.0) final release.