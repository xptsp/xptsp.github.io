---
title: luci-mod-listening-ports
description: LuCI status page that lists IPv4 and IPv6 sockets listening on your OpenWrt router.
date: 2024-06-01 9:00:00 -0600
categories: [Projects]
tags: [Projects]
image:
  path: /assets/img/projects/generic.webp
  lqip: data:image/webp;base64,UklGRtoAAABXRUJQVlA4WAoAAAAQAAAAEwAAEwAAQUxQSEsAAAABYFpr25Ifh8oMXpmLwxo09oAV3CXpIg7xj9+XyBExASGFRgIhJShT/linMQjfZCHQ2cQICMZmI7yjgTA6qlSBrmXxE4oYewdsdwEAVlA4IGgAAABwBACdASoUABQAPzmUwFmvKiajqAgB4CcJZQAALl4LPrhT+Om4dF9QKcjnHAD+s7cK6ygHKRFa20HOtYgVTd3AXZu5NpoVTf/4uERygHG1hQpFYNp6xhLUygeGD/5yA0u6MpGcYAAAAA==
  width: 190
  height: 190
---

# [luci-mod-listening-ports](https://github.com/xptsp/luci-mod-listening-ports)

## See What’s Listening on Your OpenWrt Router

When troubleshooting a router, it helps to know which services are waiting for connections 
and where they are listening. The LuCI Listening Ports app puts that information in a small
status page, so you can check it from the router’s web interface.

After installation, open **Status → Listening Ports** in LuCI. The page reads the router’s 
`netstat -peanut` output, keeps sockets in the `LISTEN` state, and displays them in separate 
IPv4 and IPv6 tables. Each row shows the protocol, local and foreign addresses, connection 
state, and PID or program name. Entries are sorted by port number to make the list easier to scan.

That gives you a quick view of the services accepting connections on the device. It can be 
useful when checking a service after configuration changes, investigating a port conflict, or 
reviewing what is exposed on the router. The page reports the listening sockets it finds; it 
does not change firewall rules or manage the services themselves.

The app is packaged for OpenWrt and integrates with LuCI’s menu and access control. It requires 
`luci-base`, `bash`, and `netstat` at `/bin/netstat`. The package installs the LuCI page and 
grants it permission to run the required `netstat -peanut` command.

If you build your own OpenWrt image, add this repository as a package feed, select 
`luci-mod-listening-ports` in the build configuration, and install the resulting package on 
your router. Once installed, refresh LuCI and look under **Status**.

![LuCI Listening Ports page](https://github.com/xptsp/luci-mod-network-ports/raw/main/.github/images/screenshot.png?raw=true)

The source is available in the [luci-mod-listening-ports repository](https://github.com/xptsp/luci-mod-listening-ports) 
and is released under the Apache License 2.0.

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
apk add luci-mod-listening-ports
```

### Option 2: Install via APK
```
wget https://github.com/xptsp/luci-mod-listening-ports/releases/download/v1.1-r5/luci-mod-listening-ports-1.1-r5.apk
apk add luci-mod-listening-ports-1.1-r5.apk --allow-untrusted
```

----

