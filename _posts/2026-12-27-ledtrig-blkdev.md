---
title: Block Device LED Triggers & LuCI App
description: Giving Every Disk Its Own Activity LED in OpenWrt
date: 2026-12-27 0:00:00 -0600
categories: [Projects]
tags: [Projects]
image:
  path: /assets/img/projects/hdd.webp
  lqip: data:image/webp;base64,UklGRvYAAABXRUJQVlA4WAoAAAAQAAAAEwAAEwAAQUxQSE4AAAABcFvbthJd3DJvhoh2iB0iiwhpgcjGC5GGfG46aURMAABBpQV8DQ8X8hR9yx90863m+j9IHrhR/rBnbm9/GBO3WB+Ib1fynuCr5gesAQBWUDggggAAABAEAJ0BKhQAFAA/OZTAWa8qJqOoCAHgJwlAGUAA3f6HBAvuFJeym4XwAPc55OXmfjHmNJaswOTBRs1LhLTyGWuIvggSNACEdwCNqIVb8JuxnK9t2cPiPstNuYOrBhK5xm2KVFeOUesMXrMLcVObooWf68Hatbl2jUmPMZQl4EAAAAA=
  width: 190
  height: 190
---

# Giving Every Disk Its Own Activity LED in OpenWrt

A blinking storage LED is a simple way to see what a device is doing. On a router with multiple 
drives, however, a single activity indicator leaves an obvious question unanswered. Which drive is 
actually busy?

The [openwrt-ledtrig-blkdev](https://github.com/xptsp/openwrt-ledtrig-blkdev) project brings 
per-disk activity indicators to OpenWrt. It dynamically creates an LED trigger for each supported 
block device, making it possible to assign a separate LED to each drive.

## How it works

The project consists of two packages.

- **`kmod-ledtrig-blkdev`** provides the kernel module and block-device hotplug handler.
- **`luci-app-ledtrig-blkdev`** integrates the triggers into LuCI and adds color configuration for compatible LEDs.

When the kernel module loads, it scans for existing disks and registers triggers with names such 
as `blkdev-sda` and `blkdev-nvme0n1`.

The module polls each disk's statistics in `/sys/block` at 50 ms intervals. When the read or write 
I/O count changes, it requests a one-shot LED blink. This makes activity visible even when individual 
I/O operations happen too quickly to observe directly.

## Handling drives as they come and go

External storage doesn't always stay connected. USB drives are unplugged, and other storage devices may 
appear after boot.

The package includes an OpenWrt hotplug script that responds to supported block-device add and remove 
events. It writes the device name to the appropriate sysfs attribute:
```text
/sys/kernel/ledtrig_blkdev/add
/sys/kernel/ledtrig_blkdev/remove
```

The script also restarts the OpenWrt LED service after a short delay. A temporary lock directory 
prevents multiple hotplug events from launching overlapping restarts.

The startup scan recognizes `sd`, `hd`, `vd`, and NVMe disk names. The hotplug script currently 
handles `sd` and NVMe names matching its shell patterns.

## Configuring an LED

Once the kernel module is loaded, you can inspect the available triggers from the command line.

```sh
ls /sys/class/leds
cat /sys/class/leds/LED_NAME/trigger
```

Replace `LED_NAME` with the name of an LED on your device. To assign it to activity on `/dev/sda`, 
write the trigger name to its `trigger` attribute.
```sh
echo blkdev-sda > /sys/class/leds/LED_NAME/trigger
```

You can repeat this for other LEDs and disks. Each trigger represents a whole disk, so activity 
on its partitions contributes to the same indicator.

## Adding LuCI support

The optional LuCI package makes the triggers available through the web interface.

Its helper script discovers `blkdev-*` triggers advertised by the first LED in `/sys/class/leds` 
and generates the corresponding LuCI JavaScript definitions. It also provides a color picker for
compatible LEDs.

Color settings are read from the `led` sections of `/etc/config/system` and applied where the LED 
exposes a writable `color` attribute. Hardware support therefore depends on the LED driver.

To regenerate the LuCI definitions and reapply configured colors manually, run:

```sh
/etc/init.d/ledtrig-blkdev-color restart
```

## Screenshot

![front-led-screenshot.webp](/assets/img/projects/front-led-screenshot.webp){:% lqip="data:image/webp;base64,UklGRmQAAABXRUJQVlA4IFgAAADQAwCdASoUAA0APzmIulOvKSWisAgB4CcJYgDG9CHf27cnf4ilZCAA/uK2waj2risaLq7SdmH8lApTr7or5SZxhcaIBFCVY7z5/p4AB+I9D0ZclhRqAAAA" }

## Building for OpenWrt

The repository can be added to an OpenWrt build tree as a local feed. Add the following line 
to `feeds.conf`, using the absolute path to your checkout.

```text
src-link blkdev /absolute/path/to/openwrt-ledtrig-blkdev
```

Then update and install the feed packages.

```sh
./scripts/feeds update blkdev
./scripts/feeds install -p blkdev -a
make menuconfig
```

Select `kmod-ledtrig-blkdev` under **Kernel modules → LED modules**. If you want the web interface, 
also select `luci-app-ledtrig-blkdev` under **LuCI → Applications** and ensure the LuCI feed is available.

Build the packages for your target using the OpenWrt build system. The kernel module must match 
the kernel version and build configuration on the device where you install it.

## Why per-disk triggers?

Separate activity indicators can be useful for storage-heavy routers, small home servers, and 
embedded systems with several drives. They provide a quick visual indication of which disk is active 
without requiring a terminal session.

The project connects Linux block-device statistics with OpenWrt's LED infrastructure. The kernel module
handles activity detection, hotplug manages changing devices, and LuCI provides a familiar place to 
configure the result.

For hardware with spare LEDs, this creates a practical storage activity display built directly into the device.
