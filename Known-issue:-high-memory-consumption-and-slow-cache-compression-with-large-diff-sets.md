## Summary

~~In [v0.6.0](https://github.com/snapshotmanager/snapm/releases/tag/v0.6.0) the `snapset diff` and `snapset diffreport` commands may use large amounts of memory and CPU when generating diffs for file systems with many files and many change records: for example, a diff of the full root file system with a snapshot following a `dnf update` operation.~~

This issue was resolved prior to the release of [v0.6.0](https://github.com/snapshotmanager/snapm/releases/tag/v0.6.0). This wiki page is retained for historical reference only.

## Description of problem

`snapm` uses the Python `lzma` module to compress the diffcache when writing it to disk. With large `FsDiffResults` sets (especially when content diffs are enabled, i.e. diff commands without `-C | --no-content-diff`) this can take a long time and use significant amounts of memory. Systems with less than 8GiB of memory and limited or `zram` based swap are most affected.

No progress is reported during the cache writing progress as `snapm` currently writes the cache using a single call to `pickle.dump()`.

This causes the `snapset {diff,diffreport}` command to appear to hang after printing "Found XXX moves in hh:mm:ss.xx":

```
Gathering paths from before-upgrade /: found 260059 paths
Scanned 97796 paths in 0:00:35.809999 (excluded 162263)
Gathering paths from System Root /: found 521663 paths
Scanned 98820 paths in 0:00:31.480503 (excluded 422843)
Found 38455 differences in 0:00:21.991644
Found 695 moves in 0:01:02.827474
<hangs>
```

## Issue link

See issue [#780](../issues/780) for more details.

## Workarounds

There are currently two workarounds for this problem:

* Disable the diffcache with `--cache-mode=never`. This prevents the time-consuming operation from being attempted but loses the run-to-run performance benefits the cache normally provides.
* Limit diff commands to a smaller subtree, for example `/etc`, `/usr`, etc. using the `-s|--start-path` option:
```text
# snapm snapset diff before-upgrade . -x "*lvm*" -x "*.git*" -s /etc
Gathering paths from before-upgrade /etc: found 1850 paths
Scanned 1799 paths in 0:00:00.262954 (excluded 51)
Gathering paths from System Root /etc: found 1855 paths
Scanned 1801 paths in 0:00:00.080419 (excluded 54)
Found 203 differences in 0:00:00.033632
Found 3 moves in 0:00:00.006286
Built tree with 209 nodes
/
└── [*] etc
    ├── [*] NetworkManager
    │   ├── [*] NetworkManager.conf
    │   ├── [*] conf.d
    │   ├── [*] dispatcher.d
    │   │   ├── [*] no-wait.d
    │   │   ├── [*] pre-down.d
    │   │   └── [*] pre-up.d
    │   ├── [*] dnsmasq-shared.d
    │   ├── [*] dnsmasq.d
    │   └── [*] system-connections
    ├── X11
    │   └── xinit
    │       └── xinitrc.d
    │           └── [*] 50-systemd-user.sh
    ├── [*] alternatives
    ├── [*] bash_completion.d
    │   └── [*] cargo
    ├── [*] binfmt.d
    ├── [*] bluetooth
    │   └── [*] main.conf
    ├── [*] credstore
    ├── [*] credstore.encrypted
    ├── [*] crypto-policies
    │   ├── [*] back-ends
    │   │   ├── [*] bind.config
    │   │   ├── [*] gnutls.config
    │   │   ├── [*] java.config
    │   │   ├── [*] krb5.config
    │   │   ├── [*] libreswan.config
    │   │   ├── [*] libssh.config
    │   │   ├── [*] nss.config
    │   │   ├── [*] openssh.config
    │   │   ├── [*] opensshserver.config
    │   │   ├── [*] openssl_fips.config
    │   │   ├── [*] opensslcnf.config
    │   │   ├── [*] rpm-sequoia.config
    │   │   └── [*] sequoia.config
    │   ├── [*] local.d
    │   ├── [*] policies
    │   │   └── [*] modules
    │   └── [*] state
    │       ├── [*] CURRENT.pol
    │       └── [*] current
    ├── [*] cups
    │   └── [*] ssl
    ├── dnf
    │   └── protected.d
    │       ├── [*] selinux-policy-targeted.conf
    │       └── [*] systemd.conf
...
```

## Root cause

The diffcache writes cache files in a single write call without progress notifications. The memory use is higher than necessary because `lzma` is trying to compress the entire `FsDiffResults` object in one go.

## Status

This is resolved in the [v0.6.0](https://github.com/snapshotmanager/snapm/releases/tag/v0.6.0) final release.