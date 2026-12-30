---
title: Restore Partitions in OpenWrt
description: Snapshots and Restores partitions after sysupgrades without formatting data.
date: 2026-12-29 0:00:00 -0600
categories: [Projects]
tags: [Projects]
image:
  path: /assets/img/projects/hdd.webp
  lqip: data:image/webp;base64,UklGRvYAAABXRUJQVlA4WAoAAAAQAAAAEwAAEwAAQUxQSE4AAAABcFvbthJd3DJvhoh2iB0iiwhpgcjGC5GGfG46aURMAABBpQV8DQ8X8hR9yx90863m+j9IHrhR/rBnbm9/GBO3WB+Ib1fynuCr5gesAQBWUDggggAAABAEAJ0BKhQAFAA/OZTAWa8qJqOoCAHgJwlAGUAA3f6HBAvuFJeym4XwAPc55OXmfjHmNJaswOTBRs1LhLTyGWuIvggSNACEdwCNqIVb8JuxnK9t2cPiPstNuYOrBhK5xm2KVFeOUesMXrMLcVObooWf68Hatbl2jUmPMZQl4EAAAAA=
  width: 190
  height: 190
---

# Preserving Data Partitions Across OpenWrt Upgrades

OpenWrt sysupgrades make firmware updates straightforward, but devices with custom disk layouts can 
present a challenge. Extra partitions may still contain useful data even when their partition-table 
entries disappear during an upgrade.

**restore-partitions** is a small OpenWrt package designed to address that problem.  It snapshots 
extra partition entries and recreates missing entries on first boot, without formatting the underlying 
filesystems.

## How It Works

The package uses three shell scripts to manage the process.

### 1. Snapshot the partition table

The `generate-partitions-conf` utility reads the disk's partition table using `sfdisk`. It saves 
entries to `/etc/partitions.conf`, excluding partitions numbered 1, 2, and 128.

The utility attempts to detect the boot disk automatically. You can also specify a disk and output path:
```sh
generate-partitions-conf /dev/mmcblk0 /tmp/partitions.conf
```

### 2. Refresh the snapshot before upgrading

The sysupgrade hook, `00-snapshot-partitions.sh`, regenerates the snapshot when `SAVE_CONFIG=1`.

This keeps the saved entries aligned with the current disk layout when configuration preservation is enabled.

### 3. Restore missing entries on first boot

The `90-restore-partitions` script runs through OpenWrt's UCI defaults mechanism.

For each saved entry, it checks whether the partition already exists. If the entry is missing, the script 
attempts to append it using `sfdisk`. It then requests a kernel partition-table update using `partx`, with 
`partprobe` as a fallback.

## Installing the Package

Add the package to an OpenWrt feed and select `restore-partitions` under **Utilities** in `make menuconfig`.

Once the feed is installed, you can build the package with:

```sh
make package/restore-partitions/compile
```

The package declares dependencies on `sfdisk` and `partx-utils`.

## Checking Your Snapshot

After installation, inspect the saved entries on the device:

```sh
cat /etc/partitions.conf
```

To regenerate the snapshot manually:

```sh
generate-partitions-conf
```

Review the saved entries before running a sysupgrade, especially if your disk layout has changed.

## Important Safety Considerations

This package preserves partition-table entries. It does not back up filesystem contents.

Restoration modifies the disk's partition table and assumes that the saved device names and partition 
layout remain appropriate for the target disk. The scripts do not validate the GPT layout, and restoration 
errors from `sfdisk` are suppressed.

Keep an independent backup of important data and verify the disk layout before relying on automated restoration.

## A Small, Focused Package

The implementation uses OpenWrt's existing installation, sysupgrade, and first-boot hooks. Its shell scripts 
make the workflow easy to inspect and adapt.

For OpenWrt devices with additional data partitions, `restore-partitions` provides a focused way to preserve 
the information needed to recreate missing partition entries after a firmware upgrade.
