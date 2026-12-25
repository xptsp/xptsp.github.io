---
title: Raspberry Pi 4 Bluetooth on OpenWRT
description: Bringing onboard Bluetooth to OpenWrt on the Raspberry Pi 4
date: 2026-12-24 0:00:00 -0600
categories: [Projects]
tags: [Projects]
image:
  path: /assets/img/projects/bluetooth.webp
  lqip: data:image/webp;base64,UklGRmgBAABXRUJQVlA4WAoAAAAQAAAAEwAAEwAAQUxQSKkAAAABgGRt2/Hmj23b5jCZGttIlsCpk7rzrqFjd+Z25i7AthG+3/m6g4hQ4LaN4mOGZxD/CKJkvlnJ+ahIoZX3Tqfzd9ESIjh3O8PhdwRWSdMdGG7CgPYYodMAIq8oi8xh2Q7KoWJYGenEMqyCdOnGg9fAm4Kz0QIT56/q8E+nEK7DBAiuPfj3YzSY0TM73wOPMwYKxFBEx+Y2VmfzQRFEkGg8pcXjNsnYQ4kAAFZQOCCYAAAAEAQAnQEqFAAUAD85lMBZryomo6gIAeAnCWwAnQAHnZwQpqNbTsVJv6AA08o87Mgy50cWENnLorMoS8+bZiFdrhAMyUY/cjNN48cM5n+e4F1YZrrsh03O1l0WUjdAZEmeTNdzRE6Hi5XwQPzqhEMtJkvb5A9o4nKxpZ7Uz6u7TVpuoEl3p7/o5N7/QDeFoTKengGAaowAAAA=
  width: 190
  height: 190
---

# Bringing onboard Bluetooth to OpenWrt on the Raspberry Pi 4

The Raspberry Pi 4 Model B has onboard Bluetooth, but getting the controller
working in an OpenWrt image takes several pieces: the kernel UART transport,
controller firmware, and BlueZ userspace tools. This repository brings them
together as OpenWrt packages, with an optional LuCI interface for managing
devices and Bluetooth audio.

## What’s in the repository?

The main entry point is `rpi4-bluetooth`, a metapackage for the Pi 4B. It
pulls in the kernel modules, firmware and BlueZ components. It also installs a
`btattach` service and creates the board-specific firmware symlink.

- **`kmod-bt-bcm-uart`** builds `btbcm` and `hci_uart` out of tree with
  Broadcom UART and serdev support.
- **`brcm-bt-firmware-4345c0`** installs `BCM4345C0.hcd` under
  `/lib/firmware/brcm/`.
- **`bluez-alsa`** provides the ALSA backend for A2DP audio and a utilities package.
- **`expect`** supplies interaction automation for the LuCI pairing workflow.
- **`luci-app-bluetooth`** adds a web interface for adapter controls, discovery,
  pairing, connections and audio management.

The last three are Git submodules. The Pi-specific packages live directly
in this repository.

## How to build it

The source is available at [xptsp/openwrt-pi4](https://github.com/xptsp/openwrt-pi4).
For prebuilt OpenWrt packages, see the [XPtsp OpenWrt package repository](https://github.com/xptsp/openwrt-repo)
and its [feed setup instructions](https://github.com/xptsp/openwrt-repo#readme).
Check the architecture and OpenWrt release compatibility before using a feed,
especially for kernel modules.

Start with an OpenWrt build tree configured for the Pi 4B
(`bcm27xx` / `bcm2711`), with the feeds and toolchain ready. Include the LuCI
feed if you want the web interface. Clone the package source and copy it
into the build tree:

```sh
git clone --recurse-submodules https://github.com/xptsp/openwrt-pi4.git
OPENWRT=/path/to/openwrt
cd openwrt-pi4
cp -a kmod-bt-bcm-uart brcm-bt-firmware-4345c0 rpi4-bluetooth \
  bluez-alsa expect luci-app-bluetooth "$OPENWRT/package/"
```

Check for existing copies in your feeds to avoid duplicate definitions.
Supply a legally obtained `BCM4345C0.hcd` in `$OPENWRT/dl/` before building.
The firmware is not included, and the package skips hash verification, so
verify its provenance and integrity yourself.

Select `rpi4-bluetooth` in menuconfig. Select `luci-app-bluetooth` as well
if you want the web interface.

```sh
cd "$OPENWRT"
make menuconfig
make package/rpi4-bluetooth/compile V=s
# Optional web interface
make package/luci-app-bluetooth/compile V=s
```

The UART package needs `curl` and network access to download driver sources.
It tries the target Linux version first and falls back per file to
`linux-6.12.y`. The fallback can mix revisions or be incompatible with the
target kernel. Build the modules for the same kernel used by the device.

## Checking the controller

Install the metapackage and its dependencies on the device, or include them
in the image. On a running device, the metapackage enables and starts D-Bus,
Bluetooth and `btattach`.

The init script looks for a `ttyAMA` UART and falls back to
`/dev/ttyAMA1`. It invokes `/usr/bin/btattach` using the Broadcom protocol at
3,000,000 baud. Make sure the utility is installed and the device tree assigns
the correct UART to Bluetooth. If detection picks the wrong port, adjust
`rpi4-bluetooth/files/btattach.init` before building.

```sh
/etc/init.d/btattach status
logread | grep -i -E 'bluetooth|hci|brcm|btattach'
bluetoothctl list
```

If no controller appears, check the selected UART, firmware loading messages
and kernel module compatibility first.

## Managing devices

With the LuCI package installed, you can scan for nearby devices, pair and
connect them, and manage the adapter from the web interface. The ALSA backend
adds A2DP audio support with SBC and AAC configuration in the package build.

UART selection and kernel compatibility depend on the OpenWrt image and
device-tree configuration, so verify them on your own build.
