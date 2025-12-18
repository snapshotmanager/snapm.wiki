## Summary

In [v0.6.0](https://github.com/snapshotmanager/snapm/releases/tag/v0.6.0) the `snapset diff` and `snapset diffreport` commands may use large amounts of memory and CPU when generating diffs for file systems with many files and many change records: for example, a diff of the full root file system with a snapshot following a `dnf update` operation.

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
    ├── [*] firewalld
    │   ├── [*] firewalld-server.conf
    │   ├── [*] firewalld-standard.conf
    │   ├── [*] firewalld-workstation.conf
    │   ├── [*] helpers
    │   ├── [*] icmptypes
    │   ├── [*] ipsets
    │   ├── [*] policies
    │   ├── [*] services
    │   └── [*] zones
    ├── fonts
    │   └── conf.d
    │       ├── [*] 56-google-noto-sans-mono-vf.conf
    │       ├── [*] 56-google-noto-sans-vf.conf
    │       └── [*] 56-google-noto-serif-vf.conf
    ├── [*] fstab
    ├── [*] fwupd
    │   ├── [*] bios-settings.d
    │   │   └── [*] README.md
    │   ├── [*] fwupd.conf
    │   └── [*] remotes.d
    │       ├── [*] lvfs-testing.conf
    │       ├── [*] lvfs.conf
    │       └── [*] vendor-directory.conf
    ├── [*] groff
    │   ├── [*] site-font
    │   └── [*] site-tmac
    │       ├── [*] man.local
    │       └── [*] mdoc.local
    ├── [*] grub.d
    │   └── [*] 35_fwupd
    ├── [*] inittab
    ├── [*] kernel
    │   └── [*] install.d
    ├── [*] ld.so.cache
    ├── [*] ld.so.conf
    ├── [*] ld.so.conf.d
    ├── [*] libnl
    │   ├── [*] classid
    │   └── [*] pktloc
    ├── [*] logrotate.d
    │   ├── [*] firewalld
    │   └── [*] samba
    ├── [*] modprobe.d
    │   └── [*] firewalld-sysctls.conf
    ├── [*] modules-load.d
    ├── [*] mtab
    ├── pam.d
    │   ├── [<] chfn -> /etc/pam.d/chsh
    │   ├── [>] chsh <- /etc/pam.d/chfn
    │   ├── [*] login
    │   ├── [*] remote
    │   ├── [*] runuser
    │   ├── [*] runuser-l
    │   ├── [*] sshd
    │   ├── [*] su
    │   └── [*] su-l
    ├── pki
    │   ├── [*] fwupd
    │   │   ├── [*] GPG-KEY-Linux-Foundation-Firmware
    │   │   ├── [<] GPG-KEY-Linux-Vendor-Firmware-Service -> /etc/pki/fwupd-metadata/GPG-KEY-Linux-Vendor-Firmware-Service
    │   │   ├── [+] LVFS-CA-2025PQ.pem
    │   │   └── [<] LVFS-CA.pem -> /etc/pki/fwupd-metadata/LVFS-CA.pem
    │   ├── [*] fwupd-metadata
    │   │   ├── [*] GPG-KEY-Linux-Foundation-Metadata
    │   │   ├── [>] GPG-KEY-Linux-Vendor-Firmware-Service <- /etc/pki/fwupd/GPG-KEY-Linux-Vendor-Firmware-Service
    │   │   ├── [+] LVFS-CA-2025PQ.pem
    │   │   └── [>] LVFS-CA.pem <- /etc/pki/fwupd/LVFS-CA.pem
    │   └── [*] nssdb
    │       └── [*] pkcs11.txt
    ├── [*] profile.d
    │   ├── [*] 70-systemd-shell-extra.sh
    │   ├── [*] 80-systemd-osc-context.sh
    │   ├── [*] colorxzgrep.csh
    │   └── [*] colorxzgrep.sh
    ├── [*] rc.d
    │   └── [*] init.d
    │       └── [*] README
    ├── [*] rpc
    ├── [*] samba
    │   ├── [*] lmhosts
    │   ├── [*] smb.conf
    │   └── [*] smb.conf.example
    ├── [*] selinux
    │   ├── [*] .config_backup
    │   └── [*] targeted
    │       ├── [*] .policy.sha512
    │       ├── [*] booleans.subs_dist
    │       ├── [*] contexts
    │       │   ├── [*] customizable_types
    │       │   ├── [*] dbus_contexts
    │       │   ├── [*] default_contexts
    │       │   ├── [*] default_type
    │       │   ├── [*] failsafe_context
    │       │   ├── [*] files
    │       │   │   ├── [*] file_contexts
    │       │   │   ├── [*] file_contexts.bin
    │       │   │   ├── [*] file_contexts.homedirs
    │       │   │   ├── [*] file_contexts.homedirs.bin
    │       │   │   ├── [*] file_contexts.local
    │       │   │   ├── [*] file_contexts.subs
    │       │   │   ├── [*] file_contexts.subs_dist
    │       │   │   └── [*] media
    │       │   ├── [*] initrc_context
    │       │   ├── [*] lxc_contexts
    │       │   ├── [*] openssh_contexts
    │       │   ├── [*] removable_context
    │       │   ├── [*] securetty_types
    │       │   ├── [*] sepgsql_contexts
    │       │   ├── [*] snapperd_contexts
    │       │   ├── [*] systemd_contexts
    │       │   ├── [*] userhelper_context
    │       │   ├── [*] users
    │       │   │   ├── [*] guest_u
    │       │   │   ├── [*] root
    │       │   │   ├── [*] staff_u
    │       │   │   ├── [*] sysadm_u
    │       │   │   ├── [*] unconfined_u
    │       │   │   ├── [*] user_u
    │       │   │   └── [*] xguest_u
    │       │   ├── [*] virtual_domain_context
    │       │   ├── [*] virtual_image_context
    │       │   └── [*] x_contexts
    │       ├── [*] logins
    │       ├── [*] policy
    │       │   └── [*] policy.35
    │       ├── [*] setrans.conf
    │       └── [*] seusers
    ├── [*] ssh
    │   ├── [*] moduli
    │   ├── [*] ssh_config
    │   ├── [*] ssh_config.d
    │   │   ├── [*] 20-systemd-ssh-proxy.conf
    │   │   └── [*] 50-redhat.conf
    │   ├── [*] sshd_config
    │   └── [*] sshd_config.d
    │       ├── [*] 40-redhat-crypto-policies.conf
    │       └── [*] 50-redhat.conf
    ├── sysconfig
    │   ├── [*] firewalld
    │   ├── [*] samba
    │   └── [*] sshd
    ├── [*] sysctl.conf
    ├── [*] sysctl.d
    │   └── [*] 99-sysctl.conf
    ├── [*] systemd
    │   ├── [*] network
    │   ├── [*] system
    │   └── [*] user
    ├── [*] tmpfiles.d
    ├── [*] udev
    │   ├── [*] hwdb.bin
    │   ├── [*] hwdb.d
    │   └── [*] rules.d
    ├── [*] udisks2
    │   ├── [*] modules.conf.d
    │   ├── [*] mount_options.conf.example
    │   └── [*] udisks2.conf
    ├── [*] userdb
    ├── [*] vimrc
    ├── [*] virc
    └── xdg
        └── [*] systemd
            └── [*] user
```

## Root cause

The diffcache writes cache files in a single write call without progress notifications. The memory use is higher than necessary because `lzma` is trying to compress the entire `FsDiffResults` object in one go.

## Status

A future release will include optimization for this case and improved progress reporting.