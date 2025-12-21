## Summary

~~In [v0.6.0](https://github.com/snapshotmanager/snapm/releases/tag/v0.6.0) test builds the fsdiff move detector may mis-identify identical files as having been moved (swapped).~~

This issue was resolved prior to the release of [v0.6.0](https://github.com/snapshotmanager/snapm/releases/tag/v0.6.0). This wiki page is retained for historical reference only.

## Description of problem

`snapm snapset diff --output-format=tree` output:

```text
├── [<] chfn -> /etc/pam.d/chsh
├── [>] chsh <- /etc/pam.d/chfn
```

`snapm snapset diffreport` output:
```text
Path                                                            Type     SizeDelta Content Metadata FileType
/etc/pam.d/chfn                                                 modified        0B no      yes      file
/etc/pam.d/chsh                                                 modified        0B no      yes      file
/etc/pam.d/chfn                                                 moved           0B no      yes      file
```

This records `chfn` as moving to `chsh` and vice versa. In reality the two files are simply identical.

## Issue link

See issue [#783](../issues/783) for more details.

## Workarounds

There are currently no workarounds for this problem: users should be aware of it and ignore the misleading move results.

## Root cause

The move detector relies on content hashes to detect moves. It currently fails to recognise different paths containing identical content have not been moved.

## Status

This is resolved in the [v0.6.0](https://github.com/snapshotmanager/snapm/releases/tag/v0.6.0) final release.