---
title: chroot-mount for OpenWRT
description: Enabling Debian XFCE4 to run on OpenWrt from an encrypted chroot unlocked by Clevis
date: 2026-11-26 0:00:00 -0600
categories: [Projects]
tags: [Projects]
image:
  path: /assets/img/projects/xfce4.webp
  lqip: data:image/webp;base64,UklGRkQBAABXRUJQVlA4WAoAAAAQAAAAEwAAEwAAQUxQSJ4AAAABcFXbtqrs5+81cCuA1nAyPIVwTgj9twAOCdzuIUJETAC+K04u7ypg1qPucrtd9iL9F1+dXh9fr9MK/4WPTg/GU8h/1E4P5lMVgDF9ECcGkNwotwRq/0Huq/6atvJKe9quWD78I9jQ1p42pg1UdO6UWwpYC8rMBNC6sJ0bACC0LyyXlP+A0Fjcvt0WdQE/zWy42e83o8wEs+qXSr6G71ZQOCCAAAAA8AMAnQEqFAAUAD85jr5XrymmI6gKqeAnCWwAnQAKAtd79XHz96eSgAC7M0v+hOU6Ue96pkRtncW4dxiqOYe8a3L+2yAIB6HaV0FZuLt2nUzKi34Lw4BYeJBVTzllDC8V+OnmWwP5QWbfXNSldOHHvN3RZt2PYtF7s3pNlxYAAAA=
  width: 190
  height: 190
---

# [chroot-mount for OpenWRT](https://github.com/xptsp/openwrt-chroot-mount)

## Running XFCE on OpenWrt with an encrypted chroot

I started this project when I changed the base operating system on my machine from
Ubuntu to OpenWrt. I wanted OpenWrt to handle the system, but I still wanted a
graphical desktop, so I set up XFCE inside a Debian chroot environment.

Keeping the desktop in a chroot gave me a way to run both: OpenWrt as the base OS,
with a separate Linux environment for XFCE and the applications that belong with it. I
placed that environment on an encrypted partition, which is unlocked by Clevis.

That setup introduced a practical startup problem: the chroot’s partition needs to
be unlocked and mounted, and the environment needs access to parts of the host system
such as ```/proc```, ```/sys```, and ```/dev```. The ```chroot-mount``` package grew
out of automating those steps. It waits for configured devices, mounts them into place,
prepares the runtime filesystems, and runs optional commands around startup and shutdown.

The result is a small bridge between the OpenWrt host and the chrooted desktop. OpenWrt
manages the underlying system, while XFCE runs inside its own environment on encrypted
storage. This project exists to make that arrangement easier to bring up and tear down
reliably.

----

## Configuring the chroot mount

 ```chroot-mount``` handles mounting the chroot after its storage device is available. In 
my setup, Clevis unlocks the encrypted partition; the package waits for the resulting block 
device and mounts it. The unlock step is handled separately.

After installing the package, I edited ```/etc/config/chroot_mount```. For example, if 
the unlocked filesystem appears at /dev/mapper/chroot, a basic configuration looks like this:

```
config global
	option target_dir '/chroot'

config mount_root
	option device '/dev/mapper/chroot'
	option target '/chroot'
```

The ```target_dir``` value tells the service where to prepare the chroot’s runtime filesystems. 
The ```mount_root``` section tells it which device to mount there. If the chroot needs a separate 
data filesystem, add a ```mount_point``` section:
```
config mount_point
	option device '/dev/mapper/chroot-data'
	option target '/chroot/var/data'
	option options 'noatime'
```
The service mounts ```mount_root``` entries first, then ```mount_point``` entries. The devices 
need to be unlocked and available for mounting. The worker waits for each configured device, 
so if one never appears, startup can remain waiting there.

Once the configuration is in place, enable and start the service:
```shell
/etc/init.d/chroot_mount enable
/etc/init.d/chroot_mount start
```
Check whether the filesystems are mounted with:
```shell
mount | grep /chroot
```
The service also prepares runtime mounts such as ```/proc```, ```/sys```, and ```/dev```, and 
supports optional commands before and after mounts. This gives the chroot access to runtime 
resources needed by the desktop environment while keeping its main filesystem on separate storage.

For shutdown actions, the ```before_umount``` hook can run a command before the service unmounts 
the chroot. Mount-specific ```before_mount``` and ```after_mount``` hooks are also available. 
Since hooks run as shell commands with router privileges, only use commands you trust.

This setup keeps the responsibilities clear: Clevis unlocks the encrypted storage, and 
 ```chroot-mount``` prepares and tears down the mounted chroot environment.

----

## Installation

You can install the app either through your OpenWrt package repository or from a 
standalone APK file. Installing from the repository lets you use OpenWrt’s package 
manager to find and install it. If you want to download just the APK file, you can 
install it directly on your device. Choose whichever method fits how you manage 
packages on your system.

### Option 1: My Repository

First, add my repository.  This step can be skipped if you've already done so:
```
echo "https://xptsp.github.io/openwrt-repo/apk/all/packages.adb" >> repositories
wget http://xptsp.github.io/openwrt-repo/apk/xptsp.pem -O keys/xptsp.pem
```

Then install the package:
```
apk update
apk add chroot-mount
```

### Option 2: Install via APK
```
wget https://github.com/xptsp/openwrt-chroot-mount/releases/download/v1.0/chroot-mount-1.0-r1.apk
apk add chroot-mount-1.0-r1.apk --allow-untrusted
```
