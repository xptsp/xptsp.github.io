---
title: UGREEN kernel modules and programs
description: Bringing UGREEN NAS LEDs and Hardware Monitoring to OpenWrt
date: 2026-12-10 9:00:00 -0600
categories: [Projects]
tags: [Projects]
image:
  path: /assets/img/projects/ugreen.webp
  lqip: data:image/webp;base64,UklGRqgAAABXRUJQVlA4WAoAAAAQAAAAEwAAEwAAQUxQSDQAAAABN0CYbeQzzoO+16YREZGXBTO1bfxPBrsIUkiggP41/NUc0f8JGMOZHZDrqvBKVxVqx65sVlA4IE4AAADwAwCdASoUABQAPzmEvVavJ6YjsBgIAeAnCWMAuwU36CLhN2V4XjgAANLeJcmcTdu3K1SHCyD69aWzZmpekjp5KOwOT0bLbk9owyk0AAA=
  width: 190
  height: 190
---

# [openwrt-ugreen](https://github.com/xptsp/openwrt-ugreen)

## Bringing UGREEN NAS LEDs and hardware monitoring to OpenWrt

OpenWrt gives you a flexible base for a home server or network appliance, but getting the most
out of NAS hardware can take a little extra work. This feed collects a set of packages for
compatible UGREEN NAS systems: front panel LED support, disk activity and health indicators, a
LuCI configuration page, and a patched hardware monitoring driver.

## LEDs that report what the disks are doing

The `kmod-led-ugreen` package builds a kernel module for the UGREEN front panel LED controller.
When the hardware and kernel expose the expected LED devices, the HDD LED monitor can use those
sysfs nodes to show disk activity.

The `hdd-led-monitor` daemon tracks read and write counters in `/proc/diskstats`.  When a
configured disk's counters change, it briefly switches the corresponding LED to an activity color,
then returns it to the configured idle color.  It also periodically runs `smartctl` and uses a
separate fault color when SMART reports a failing status.

Each drive is configured independently.  For example, one instance can connect `/dev/sda` activity
to the first bay's LED, while another instance watches `/dev/sdb` and controls the second bay.  The
polling interval, idle and activity colors, fault color, and SMART check interval can be set for each
instance.

## Configuration in LuCI

The optional `luci-app-hdd-led-monitor` package adds a LuCI page for managing monitor instances.
It depends on the daemon package and provides controls for selecting a disk, setting its LED sysfs
path, and choosing the timing and colors. The same settings can be edited directly in `/etc/config/hdd_led`.

## Additional hardware monitoring

The feed also includes `kmod-hwmon-it87-patched`, a patched ITE IT87xx driver that adds support for the
IT8613E found in some systems, including the UGREEN DXP2800. This kernel package is restricted to x86_64
OpenWrt targets.

----

## LED Module Installation

You can install the app either through your OpenWrt package repository or from a 
standalone APK file. Installing from the repository lets you use OpenWrt’s package 
manager to find and install it. If you want to download just the APK file, you can 
install it directly on your device. Choose whichever method fits how you manage 
packages on your system.

### Option 1: LED via My Repository

First, add my repository.  This step can be skipped if you've already done so.  Note that
these APK packages are maintained only for ```x86_64``` architecture on OpenWRT 25.12.5 and above:
```
echo "https://xptsp.github.io/openwrt-repo/apk/x86_64/packages.adb" >> repositories
wget http://xptsp.github.io/openwrt-repo/apk/xptsp.pem -O keys/xptsp.pem
```

Then install the package:
```
apk update
apk add kmod-led-ugreen
```

### Option 2: LED Install via APK
```
wget https://github.com/xptsp/openwrt-bootsplash/releases/download/v3.0/bootsplash-3.0-r1.apk
apk add bootsplash-3.0-r1.apk --allow-untrusted
```

## Post-Install

On my UGREEN DXP2800 NAS, I needed to add lines before the ```exit 0``` line in 
```/etc/rc.local``` to order to populate the ```/sys/class/leds``` directory upon reboot:
```shell
FILE=/etc/rc.local
sed -i '/^exit 0$/i sleep 3\necho led-ugreen 0x3a > /sys/bus/i2c/devices/i2c-0/new_device' ${FILE}
chmod +x ${FILE}
echo "${FILE}" >> /etc/sysupgrade.conf
```
