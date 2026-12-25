---
title: Early Sysupgrade on OpenWRT
description: OpenWRT Package to Tackle Difficult OpenWrt Upgrades
date: 2026-12-25 0:00:00 -0600
categories: [Projects]
tags: [Projects]
image:
  path: /assets/img/projects/openwrt.webp
  lqip: data:image/webp;base64,UklGRuIBAABXRUJQVlA4WAoAAAAQAAAAEwAAEwAAQUxQSEgBAAABBrm2bR17dmKrs21bpZPWZu0u6dTb1psqne1cgm07+XmKD9ewn4iYAADQCGnYfvoHsdMQoknyPdpv+N/LhcA/vm33kFFP3+fbwUxfG/hkDN7yfro6wWn3j+SvbhmbD2Gp7i/92XUmqGVX67s2Hf9hiOMmV73qbDUCVJBywM/LvVh+5oMUFZCMWebNRKiOFkTIxE2WqRzHldJAY7e6KdS7GweWrjjI1LKkYb7FfwW2zTUkriHAZOd3Mqnl9SQl9kCNkn9vGxM8H3fNCKrGxTBWJZjtPngSIn/W9AhI/hEgQG/tJ5IQ+rljSEDgLgQBhjufoQS7sytXAlQdoEqA69WZIGhNchkpKXhSi4DUX/t+ivzEr1QCoDfCWyEqMirBWzyiJwPbOT5vjLF3iGk45zlbkm/V/sqfFwL82mFFirWTpMu/4hJJ2iQLVlA4IHQAAABQBACdASoUABQAPzmKu1WvKSYjKA1R4CcJbACxH1AEKmFBSd5shNX07pyAAOY7e0kMRrXTIEqpjLpwdYSl4rqyldVA/TD3ZfvWxLo9e/WI9T1ma73ZYfkfW3+/SL74mTqf28Rs/8GaUD5Fk9gGk8+XVPAAAA==
  width: 190
  height: 190
---

# Early Sysupgrade: Tackling Difficult OpenWrt Upgrades

Firmware upgrades on OpenWrt are usually straightforward.  Occasionally, however, a device
or upgrade scenario calls for a different approach....

For example, a NAS that decrypts a LUKS partition, mounts filesystems from the LUKS partitions, 
and launches a chroot environment won't like an attempt to upgrade the OS while everything is 
running.  It will probably fail, as I have seen multiple times...

**early-sysupgrade** is an OpenWrt package designed to tackle difficult upgrades by staging
firmware and performing the flash during preinit, before normal services start.

## How It Works

The package intercepts calls to `/sbin/sysupgrade` through a lightweight shell wrapper.
When an upgrade is requested, it validates the firmware image using OpenWrt's original
sysupgrade utility.

The wrapper then stages the image, upgrade flags, and any supplied configuration backup
in persistent storage under `/overlay/.early-sysupgrade`.

After staging is complete, the router reboots.

During the next boot, a preinit hook detects the staged image, copies it into RAM, and
removes the staging directory.  The image is validated again before the original sysupgrade
utility performs the flash.

## Why Flash During Preinit?

The main motivation is to provide an alternative upgrade path for devices that are difficult
to upgrade during normal operation.

By launching the flash during preinit, the package reduces interaction with services that
would otherwise be running on the router.

It also retains OpenWrt's existing sysupgrade validation and flashing mechanisms, keeping
the implementation small and easy to inspect.

## Integration with OpenWrt

The package includes several components:

- **Sysupgrade wrapper** — validates and stages firmware upgrades.
- **Preinit hook** — loads the staged image and launches the flash.
- **UCI defaults script** — redirects the standard sysupgrade command to the wrapper.
- **Standalone installer** — provides an alternative installation method for existing devices.

The wrapper also supports configuration backups through the `-f` option and passes
non-flashing operations directly to the original sysupgrade utility.

## Getting Started

After installing the package, verify that the wrapper is active:

```sh
ls -l /sbin/sysupgrade /sbin/sysupgrade.real
```

Test a compatible firmware image:

```sh
sysupgrade -T /tmp/firmware.bin
```

To stage the image and reboot into the upgrade process:

```sh
sysupgrade /tmp/firmware.bin
```

## Before You Try It

This approach requires persistent overlay storage accessible during preinit and enough
RAM to hold the firmware image and optional backup.

As with any firmware upgrade, verify image compatibility, back up your configuration,
and ensure you have a recovery method available.

## A Different Upgrade Path

Early-sysupgrade offers a compact way to experiment with firmware upgrades during OpenWrt's
early boot sequence.  By combining persistent staging, preinit hooks, and the original
sysupgrade utility, it provides another option when conventional upgrade workflows prove difficult.
