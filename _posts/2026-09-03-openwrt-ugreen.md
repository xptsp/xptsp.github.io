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

# [openwrt-ugreen-kmods](https://github.com/xptsp/openwrt-ugreen-kmods)

## Bringing UGREEN NAS LEDs and hardware monitoring to OpenWrt

OpenWrt provides a flexible base for a NAS or home server. On UGREEN NAS
hardware, some features need additional kernel modules and utilities to
work properly.

This feed brings together packages for the front-panel LEDs, disk activity
indicators, SMART health monitoring, and hardware sensors. I developed and
tested these tools around my UGREEN DXP2800, with support for other compatible
hardware depending on the available drivers.

## What's included

| Package | Purpose |
| --- | --- |
| `kmod-led-ugreen` | Supports the UGREEN front-panel LED controller. |
| `kmod-ledtrig-blkdev` | Creates a separate LED activity trigger for each supported disk. |
| `hdd-led-monitor` | Monitors disk activity and SMART health using configurable LED colors. |
| `luci-app-hdd-led-monitor` | Adds a LuCI interface for the HDD LED monitor. |
| `kmod-hwmon-it87-patched` | Provides a patched ITE IT87xx hardware monitoring driver with IT8613E support. |

## Front-panel LEDs

The `kmod-led-ugreen` package builds the UGREEN front-panel LED controller
driver. On compatible systems, the driver exposes LED devices under
`/sys/class/leds/`.

These devices can be controlled through sysfs. The HDD LED monitor uses
the color interface to display disk activity and health information.

## Disk activity and SMART health

The `hdd-led-monitor` daemon tracks read and write counters in
`/proc/diskstats`. When a configured disk's counters change, the daemon
briefly switches its LED to the activity color before returning it to
the idle color.

The daemon also runs `smartctl -H` at startup and at a configurable
interval. If SMART reports a failing health status, the LED uses the
configured fault color as its idle color.

Each disk can have its own monitor instance. For example, the first bay
can monitor `sda` while the second bay monitors `sdb`.

The sample configuration uses the following colors.

| State | Color |
| --- | --- |
| Idle | Deep blue (`#000028`) |
| Activity | Green (`#00FF00`) |
| SMART fault | Red (`#FF0000`) |

The polling interval, colors, LED path, and SMART check interval can all
be configured independently for each bay.

## Native block-device LED triggers

The feed also includes `kmod-ledtrig-blkdev`, a kernel module that creates
LED triggers for individual disks.

The module scans for existing disks when it loads and uses kernel probes
to detect disk additions, removals, and I/O completions. This makes triggers
such as `blkdev-sda` and `blkdev-nvme0n1` available on supported systems.

To use a trigger, first inspect the available triggers for your LED.

```sh
led=your-led-name
cat "/sys/class/leds/$led/trigger"
```

If `blkdev-sda` is listed, you can select it with the following command.

```sh
echo blkdev-sda > "/sys/class/leds/$led/trigger"
```

The package also installs a block hotplug script that restarts the OpenWrt
LED service after matching disk add or remove events.

This provides a kernel-driven option for activity indication. The HDD LED
monitor provides additional color and SMART health handling. The monitor
clears the LED's trigger when it starts, so avoid assigning both methods
to the same LED.

## Configuration in LuCI

The optional `luci-app-hdd-led-monitor` package adds a page under
**Services → HDD LED Monitor**. Installing it also installs the daemon.

The interface provides controls for disk selection, LED paths, polling
intervals, and colors.

The current LuCI view uses `drive` sections, while the service reads
`hdd_led` sections. Until those section types are aligned, configure the
service directly in `/etc/config/hdd_led`.

For example, the first bay can be configured as follows.

```uci
config hdd_led 'bay1'
    option enabled '1'
    option device 'sda'
    option led_file '/sys/class/leds/ugreen_disk1/color'
    option interval '100'
    option idle_color '#000028'
    option act_color '#00FF00'
    option fault_color '#FF0000'
    option smart_interval '600'
```

The polling interval is in milliseconds and the SMART interval is in
seconds. After changing the configuration, restart the service.

```sh
/etc/init.d/hdd_led restart
```

## Hardware monitoring

The `kmod-hwmon-it87-patched` package builds a patched ITE IT87xx driver
with support for the IT8613E found on systems including the UGREEN DXP2800.

This package is restricted to x86_64 OpenWrt targets. Sensor availability
depends on the hardware and the driver successfully detecting the chip.

## Installation

### Option 1 — Install from my package repository

If you use my OpenWrt package repository, add it to your device first.
You can skip this step if the repository is already configured.

The repository packages are maintained for x86_64 on OpenWrt 25.12.5 and
later. Kernel modules must also match the kernel build installed on your
device.

Add the repository and its signing key using the appropriate repository
configuration file for your OpenWrt installation.

```sh
echo "https://xptsp.github.io/openwrt-repo/apk/x86_64/packages.adb" >> repositories
wget https://xptsp.github.io/openwrt-repo/apk/xptsp.pem -O keys/xptsp.pem
```

Refresh the package index and install the LED controller driver.

```sh
apk update
apk add kmod-led-ugreen
```

To install the HDD LED monitor and its LuCI interface, run the following.

```sh
apk add hdd-led-monitor luci-app-hdd-led-monitor
```

The block-device trigger and hardware monitoring packages can be installed
separately when available for your kernel.

```sh
apk add kmod-ledtrig-blkdev kmod-hwmon-it87-patched
```

### Option 2 — Install a standalone APK

Download the appropriate APK from the package repository or release
location and copy it to your OpenWrt device.

For a locally downloaded package, use its actual filename.

```sh
apk add ./package-name.apk
```

If the package is unsigned or its signing key is unavailable, verify its
origin and integrity before deciding whether to install it with
`--allow-untrusted`.

### Option 3 — Build from the OpenWrt source tree

To build the packages yourself, add the feed to `feeds.conf.default` or
`feeds.conf` in your OpenWrt source checkout.

```text
src-git ugreen_kmods https://github.com/xptsp/openwrt-ugreen-kmods.git
```

Update and install the feed definitions.

```sh
./scripts/feeds update ugreen_kmods
./scripts/feeds install -a -p ugreen_kmods
make menuconfig
```

Select the desired packages under Kernel modules, Utilities, and LuCI
Applications, then build using your usual OpenWrt build process.

## Post-installation on the DXP2800

On my UGREEN DXP2800, I needed to register the LED controller as an I²C
device after boot to populate `/sys/class/leds/`.

The controller was on I²C bus 0 at address `0x3a`. If your system already
exposes the LEDs, this step is unnecessary. Verify the bus and address
on your own hardware before using the following command.

```sh
echo led-ugreen 0x3a > /sys/bus/i2c/devices/i2c-0/new_device
```

If manual registration is required after every reboot, add the following
lines to `/etc/rc.local` before `exit 0`.

```sh
sleep 3
echo led-ugreen 0x3a > /sys/bus/i2c/devices/i2c-0/new_device
```

Ensure the startup script is executable and preserve it across upgrades.

```sh
chmod +x /etc/rc.local
grep -qxF '/etc/rc.local' /etc/sysupgrade.conf || \
    echo '/etc/rc.local' >> /etc/sysupgrade.conf
```

After rebooting, check that the LED devices are present.

```sh
ls /sys/class/leds/
```

Once the LED nodes are available, configure the monitor for your disks
and restart the service.

## Source code

The packages and source code are available in the
[UGREEN OpenWrt kernel modules repository](https://github.com/xptsp/openwrt-ugreen-kmods).

The feed uses the following upstream drivers.

- [UGREEN LED controller driver](https://github.com/miskcoo/ugreen_leds_controller)
- [Patched IT87 driver](https://github.com/shauno8/it87)
