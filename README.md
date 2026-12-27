# BSDfdisk for FreeBSD

This repository contains the standalone source for Webmin’s **Partitions on Local Disks** module. The corresponding Webmin integration is tracked in [webmin/webmin#2983](https://github.com/webmin/webmin/pull/2983).

The module was tested on FreeBSD 15.1 with Webmin 2.690. It requires Webmin’s `mount` and `fdisk` modules. The separate ZFS Manager module is optional.

## Features

- Inspect disk layouts, GEOM details, free space and filesystem signatures.
- Manage GPT, MBR and nested BSD tables with `gpart`. When `gpart` is absent, the legacy FreeBSD `fdisk` backend supports MBR. Nested BSD partitions also require `bsdlabel` or `disklabel`.
- Compare partition table backups and restore supported `gpart` sets.
- Review formatting, partition growth, UFS expansion and ZFS pool and dataset operations.

**Back up files separately before changing a disk.** Table backups contain layout metadata only. Growing a partition may require a separate step to expand the filesystem or pool.

## Test and package

Run these commands from the repository root with Perl, Test::Harness and Archive::Tar installed.

```sh
prove t
perl tools/build-freebsd.pl
```

The tests simulate disk commands. The build script checks the archive contents and reruns the tests on an extracted copy. It produces `bsdfdisk-freebsd-test.tar.gz` containing a top-level `bsdfdisk/` directory.

Before deploying, back up your installed module outside the Webmin program directory. Extract the archive into a staging directory and verify its contents. Replace only the `bsdfdisk/` program directory. Preserve the separate Webmin configuration and partition table backups. Review module permissions before allowing writes.

See the [English help](help/intro.html) or [Hungarian help](help/intro.hu.html) for operation details.
