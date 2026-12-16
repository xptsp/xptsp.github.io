---
title: BootSplash for OpenWRT
description: A lightweight OpenWrt boot splash with a countdown bar that says, “Hey... I’m working here!”
date: 2026-12-10 9:00:00 -0600
categories: [Projects]
tags: [Projects, Docker]
image:
  path: /assets/img/projects/bootsplash.webp
  lqip: data:image/webp;base64,UklGRkwAAABXRUJQVlA4IEAAAABQAwCdASoUAAsAPzmEuVOvKKWisAgB4CcJZACsACFTJ01hqAD9ENjo7nvq6t5mtKD/and9SRYf6kpGNjzyAAAA
  width: 190
  height: 190
---

# “Hey...  I’m working here!”

This little app started with a change of direction: I moved from Ubuntu to
OpenWrt as the base operating system for my machine. I still wanted a desktop,
so I added XFCE in a chroot environment. That gave me the setup I wanted, but
it also made the moments between power-on and the desktop feel a little more
like the system was simply sitting there.

I wanted the screen to say otherwise.

The result is a small boot splash for OpenWrt. It draws an image directly to
the framebuffer while the system gets ready, then gets out of the way when the
desktop is running. There’s also a countdown bar. As it drains, it gives the
boot process a visual voice: “Hey... I’m working here!”

That’s the whole idea. The bar isn’t meant to claim that every step of startup
can be measured precisely. It makes the wait visible and gives the machine a
bit of personality while OpenWrt and the rest of the setup do their work.

Once the countdown ends—or a key is pressed—the splash clears and the system
returns to its normal screen. It’s a small touch, but it makes this unusual
combination of OpenWrt underneath and XFCE in a chroot feel more like a
finished desktop from the moment it starts up.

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
apk add bootsplash
```

### Option 2: Install via APK
```
wget https://github.com/xptsp/openwrt-bootsplash/releases/download/v3.0/bootsplash-3.0-r1.apk
apk add bootsplash-3.0-r1.apk --allow-untrusted
```

----

