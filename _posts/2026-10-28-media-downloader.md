---
title: Media Downloader for OpenWRT
description: A Small Home Server for Keeping Up with Shows Automatically
date: 2026-10-28 9:00:00 -0600
categories: [Projects]
tags: [Projects, Docker]
image:
  path: /assets/img/projects/media-downloader.webp
  lqip: data:image/webp;base64,UklGRtIAAABXRUJQVlA4WAoAAAAQAAAAEwAAEwAAQUxQSEsAAAABR0AmYJm0FpxSCCYiQnmHAWpqbcfO1+BDBnYtzCKYvggC/L3Bfe9mj+i/QICggAztFwBmlnrwaGnAWZanHY/hC1klK2c32CFyTQAAVlA4IGAAAACQAwCdASoUABQAPzmOuVavKaUjqA1R4CcJbACsL2uAVu1CwUAAAOcy1on9mxw06EpwWdu/9TMj5p9mCMOYx3Pzr8kqCd4562cpVmfmU6E4NHwSEDojXT7odjkXAChAAAA=
  width: 190
  height: 190
---

# [Media Downloader](https://github.com/xptsp/openwrt-media-downloader/)

## A Small Home Server for Keeping Up With Shows

I built Media Downloader to handle a familiar home-lab chore: checking for new episodes, fetching 
them, and keeping the files organized. It runs as a small self-hosted service, designed for OpenWrt 
routers and NAS devices where memory and storage are limited.

The dashboard brings the main jobs together. I can track series and movies, browse a watchlist, see 
what’s in the download queue, and choose between poster and table views. The service periodically 
checks configured sources, follows supported file-host links, and saves TV episodes and movies to 
separate folders. It can also scan existing storage and sync recognized episodes back into its state.

One feature that makes it feel at home on a phone is the installable web app and share target. When 
I find a show while browsing, I can share its link to Media Downloader and start adding it without 
retyping the title or URL. Push notifications can report completed downloads and watchlist matches, 
through either browser notifications or ntfy.

Under the hood, the app uses a compact Python server and stores its settings in OpenWrt’s UCI 
configuration format. Direct media links can download with curl; HLS streams can use ffmpeg when it’s 
installed. The service also includes queue controls, domain allowlisting, and optional login protection.

Media Downloader is meant for a home server that quietly handles the repetitive parts of following a 
show. Set up the sources and storage paths, let scheduled syncs check for updates, and use the dashboard
when you want to see what’s happening.

----

## Desktop Screenshots

<table>
  <tr>
    <td><a href="https://github.com/xptsp/openwrt-media-downloader/blob/main/screenshots/screenshot_0.webp?raw=true" class="popup img-link"><img alt="screenshot_01.webp" data-src="https://github.com/xptsp/openwrt-media-downloader/blob/main/screenshots/screenshot_0.webp?raw=true" height="341" width="256" data-lqip="true" src="data:image/webp;base64,UklGRn4AAABXRUJQVlA4IHIAAACwBACdASoUABEAPzmUwVmvKicjqAgB4CcJbACdMoR00AklXSiJ2u7wvVa7zQgAAOyNrOik0Vj1OueoPheBVpjewrn0g5wN5rrPi+Gqj8VB0nxEDT2wD6SBLvc0I2u6tOSjnQTAm3lMjgKH+NStlStUAAA="></a></td>
    <td><a href="https://github.com/xptsp/openwrt-media-downloader/blob/main/screenshots/screenshot_1.webp?raw=true" class="popup img-link"><img alt="screenshot_01.webp" data-src="https://github.com/xptsp/openwrt-media-downloader/blob/main/screenshots/screenshot_1.webp?raw=true" height="341" width="256" data-lqip="true" src="data:image/webp;base64,UklGRnYAAABXRUJQVlA4IGoAAAAQBACdASoUABMAPzmQu1ivKaWlKAqp4CcJZQAAKdlsjvq+4qvudVEHwAD+zGHPus67CUqgqhoGBPSVQt3jIcb1JLfEqh+GJiQZaU/8zXTRT5URFSJwbW6B9JXp+enTBY2N6qYDKV8wAAAA"></a></td>
    <td><a href="https://github.com/xptsp/openwrt-media-downloader/blob/main/screenshots/screenshot_1b.webp?raw=true" class="popup img-link"><img alt="screenshot_01b.webp" data-src="https://github.com/xptsp/openwrt-media-downloader/blob/main/screenshots/screenshot_1b.webp?raw=true" height="341" width="256" data-lqip="true" src="data:image/webp;base64,UklGRqAAAABXRUJQVlA4IJQAAADQBACdASoUABMAPzmUwFmvKiajqAgB4CcJYgDGfBEvMn2MZxbtHwgWVvDCzno8AAD+1JzDebNdr19Yt0LGG37GDGY8Sgl1q1DIUT2SdwnH0K/2cjEPwkCkjA56sIROL6dHUy6BBOC4BW1QzTJR4LsqGmTM+YSs0hvfsLrjDwySalv+aAZQHPuRDVc0noHPZ3QCAAAA"></a></td>
  </tr>
  <tr>
    <td><a href="https://github.com/xptsp/openwrt-media-downloader/blob/main/screenshots/screenshot_2.webp?raw=true" class="popup img-link"><img alt="screenshot_2.webp" data-src="https://github.com/xptsp/openwrt-media-downloader/blob/main/screenshots/screenshot_2.webp?raw=true" height="341" width="256" data-lqip="true" src="data:image/webp;base64,UklGRlQAAABXRUJQVlA4IEgAAAAwAwCdASoUABIAPzmGvFavMCWjsBgIAgAnCWMAxzAWqEbwAP7sdnKUsbauyYdwAc3Wbquh5C//C7CyQJj0VMkPChL856x/KAA="></a></td>
    <td><a href="https://github.com/xptsp/openwrt-media-downloader/blob/main/screenshots/screenshot_3.webp?raw=true" class="popup img-link"><img alt="screenshot_3.webp" data-src="https://github.com/xptsp/openwrt-media-downloader/blob/main/screenshots/screenshot_3.webp?raw=true" height="341" width="256" data-lqip="true" src="data:image/webp;base64,UklGRkoAAABXRUJQVlA4ID4AAACwAwCdASoUABIAPzmKulOvKaWisAgB4CcJZwDO7CHf4NvEyQ3NAAD+6M01lBrhZ00vsJ2vG1PrhIEYDccAAA=="></a></td>
    <td><a href="https://github.com/xptsp/openwrt-media-downloader/blob/main/screenshots/screenshot_4.webp?raw=true" class="popup img-link"><img alt="screenshot_4.webp" data-src="https://github.com/xptsp/openwrt-media-downloader/blob/main/screenshots/screenshot_4.webp?raw=true" height="341" width="256" data-lqip="true" src="data:image/webp;base64,UklGRj4AAABXRUJQVlA4IDIAAADwAgCdASoUABIAPzmUwVovKickKAgB4CcJZwAAPa39wAD+7q2q4j/jjKMCmYp+9FYAAA=="></a></td>
  </tr>
  <tr>
    <td><a href="https://github.com/xptsp/openwrt-media-downloader/blob/main/screenshots/screenshot_5.webp?raw=true" class="popup img-link"><img alt="screenshot_5.webp" data-src="https://github.com/xptsp/openwrt-media-downloader/blob/main/screenshots/screenshot_5.webp?raw=true" height="341" width="256" data-lqip="true" src="data:image/webp;base64,UklGRk4AAABXRUJQVlA4IEIAAAAwAwCdASoUABIAPzmUwVmvKiclKAgB4CcJZQDDNBdyWNdgAP7sfPGPsRSgrH6znNoIPmSDQY04dXFkOlokCzIAAAA="></a></td>
    <td><a href="https://github.com/xptsp/openwrt-media-downloader/blob/main/screenshots/screenshot_6.webp?raw=true" class="popup img-link"><img alt="screenshot_6.webp" data-src="https://github.com/xptsp/openwrt-media-downloader/blob/main/screenshots/screenshot_6.webp?raw=true" height="341" width="256" data-lqip="true" src="data:image/webp;base64,UklGRkgAAABXRUJQVlA4IDwAAAAwAwCdASoUABIAPzmUwVmvKiclKAgB4CcJZQDGQBeKZ7KYAP7sfPF/lyLnX4CZkGTuJXrAbxZ3S0Qo8AA="></a></td>
    <td><a href="https://github.com/xptsp/openwrt-media-downloader/blob/main/screenshots/screenshot_7.webp?raw=true" class="popup img-link"><img alt="screenshot_7.webp" data-src="https://github.com/xptsp/openwrt-media-downloader/blob/main/screenshots/screenshot_7.webp?raw=true" height="341" width="256" data-lqip="true" src="data:image/webp;base64,UklGRkYAAABXRUJQVlA4IDoAAAAQAwCdASoUABIAPzmWwlmvKqclKAgB4CcJZQDMWBeKmwAA/uwsfhpBiT3rOuIOWe4qw6+4To2mTwAA"></a></td>
  </tr>
  <tr>
    <td><a href="https://github.com/xptsp/openwrt-media-downloader/blob/main/screenshots/screenshot_8.webp?raw=true" class="popup img-link"><img alt="screenshot_8.webp" data-src="https://github.com/xptsp/openwrt-media-downloader/blob/main/screenshots/screenshot_8.webp?raw=true" height="341" width="256" data-lqip="true" src="data:image/webp;base64,UklGRkwAAABXRUJQVlA4IEAAAABwAwCdASoUABAAPzmGuVOvKSWisAgB4CcJYwDIuDZEf/AR04AA/uupvHEHmTDssWzwzo7BsTWh9Is3JXkqalAA"></a></td>
    <td><a href="https://github.com/xptsp/openwrt-media-downloader/blob/main/screenshots/screenshot_8b.webp?raw=true" class="popup img-link"><img alt="screenshot_8b.webp" data-src="https://github.com/xptsp/openwrt-media-downloader/blob/main/screenshots/screenshot_8b.webp?raw=true" height="341" width="256" data-lqip="true" src="data:image/webp;base64,UklGRlYAAABXRUJQVlA4IEoAAACQAwCdASoUABAAPzmGuVOvKSWisAgB4CcJY2fkWU8jvf8C1WgAAP7rmVn7r8d7aXqRzSLjEGxkS7rR3pyZLYv5II6c3vxb12AAAA=="></a></td>
    <td><a href="https://github.com/xptsp/openwrt-media-downloader/blob/main/screenshots/screenshot_8c.webp?raw=true" class="popup img-link"><img alt="screenshot_8c.webp" data-src="https://github.com/xptsp/openwrt-media-downloader/blob/main/screenshots/screenshot_8c.webp?raw=true" height="341" width="256" data-lqip="true" src="data:image/webp;base64,UklGRk4AAABXRUJQVlA4IEIAAABwAwCdASoUABAAPzmEuVOvKKWisAgB4CcJYwDIuDZEAuoYg0wA/uvlCZ5ftdMmXcpeHrSDHIYrQBDZK6Helx6qAAA="></a></td>
  </tr>
</table>

----

## Mobile Screenshots

<table>
  <tr>
    <td><a href="https://github.com/xptsp/openwrt-media-downloader/blob/main/screenshots/mobile_1.webp?raw=true" class="popup img-link"><img alt="mobile_1.webp" data-src="https://github.com/xptsp/openwrt-media-downloader/blob/main/screenshots/mobile_1.webp?raw=true" height="366" width="165" data-lqip="true" src="data:image/webp;base64,UklGRmAAAABXRUJQVlA4IFQAAACwAwCdASoJABQAPzmGulQvKSWjMAgB4CcJZQDKAB5sU7j6lm32AAD+zGHO2Zlblx5+9pMnP68H+cZZ+zoUeFZ5fUlCPq9hM+3OcNPSUamX/+pAAAA="></a></td>
    <td><a href="https://github.com/xptsp/openwrt-media-downloader/blob/main/screenshots/mobile_1b.webp?raw=true" class="popup img-link"><img alt="mobile_1b.webp" data-src="https://github.com/xptsp/openwrt-media-downloader/blob/main/screenshots/mobile_1b.webp?raw=true" height="366" width="165" data-lqip="true" src="data:image/webp;base64,UklGRnAAAABXRUJQVlA4IGQAAADQAwCdASoJABQAPzmEuVOvKKWisAgB4CcJQADg+z9CDeaG2QVDuHAA/lv2dhhEt6+SnQybNfc/I2UFmrpx8fUffk5NXG/rl5JjlI7rAAyOP8aCNnuIBdJ2hSYmR9Ri5CcL9UAA"></a></td>
    <td><a href="https://github.com/xptsp/openwrt-media-downloader/blob/main/screenshots/mobile_2.webp?raw=true" class="popup img-link"><img alt="mobile_2.webp" data-src="https://github.com/xptsp/openwrt-media-downloader/blob/main/screenshots/mobile_2.webp?raw=true" height="366" width="165" data-lqip="true" src="data:image/webp;base64,UklGRkIAAABXRUJQVlA4IDYAAAAwAwCdASoJABQAPzmEuVOvKKWisAgB4CcJYwAAewgXPOPoAP7r4HQno3hPQ+EFC7B9eAAAAAA="></a></td>
    <td><a href="https://github.com/xptsp/openwrt-media-downloader/blob/main/screenshots/mobile_3.webp?raw=true" class="popup img-link"><img alt="mobile_3.webp" data-src="https://github.com/xptsp/openwrt-media-downloader/blob/main/screenshots/mobile_3.webp?raw=true" height="366" width="165" data-lqip="true" src="data:image/webp;base64,UklGRj4AAABXRUJQVlA4IDIAAAAwAwCdASoJABQAPzmEuVOvKKWisAgB4CcJZwAAeuRa9voAAP7sNeM1jJYl6zSUk14gAA=="></a></td>
  </tr>
  <tr>
    <td><a href="https://github.com/xptsp/openwrt-media-downloader/blob/main/screenshots/mobile_4.webp?raw=true" class="popup img-link"><img alt="mobile_4.webp" data-src="https://github.com/xptsp/openwrt-media-downloader/blob/main/screenshots/mobile_4.webp?raw=true" height="366" width="165" data-lqip="true" src="data:image/webp;base64,UklGRkQAAABXRUJQVlA4IDgAAADwAgCdASoJABQAPzmGulQvKSWjMAgB4CcJaWWRADdYAAD+7hPPGPfcgU3kkxSvaKoWuBoFcRAAAA=="></a></td>
    <td><a href="https://github.com/xptsp/openwrt-media-downloader/blob/main/screenshots/mobile_5.webp?raw=true" class="popup img-link"><img alt="mobile_5.webp" data-src="https://github.com/xptsp/openwrt-media-downloader/blob/main/screenshots/mobile_5.webp?raw=true" height="366" width="165" data-lqip="true" src="data:image/webp;base64,UklGRjwAAABXRUJQVlA4IDAAAAAQAwCdASoJABQAPzmGulQvKSWjMAgB4CcJZwAAetFF6wAA/uzHGgKxtxf0Bx+AAAA="></a></td>
    <td><a href="https://github.com/xptsp/openwrt-media-downloader/blob/main/screenshots/mobile_6.webp?raw=true" class="popup img-link"><img alt="mobile_6.webp" data-src="https://github.com/xptsp/openwrt-media-downloader/blob/main/screenshots/mobile_6.webp?raw=true" height="366" width="165" data-lqip="true" src="data:image/webp;base64,UklGRkAAAABXRUJQVlA4IDQAAAAQAwCdASoJABQAPzmEulOvKKWisAgB4CcJZwAAetGJiaAA/uzHGhHy+px4in3gPmPX4AAA"></a></td>
    <td><a href="https://github.com/xptsp/openwrt-media-downloader/blob/main/screenshots/mobile_7.webp?raw=true" class="popup img-link"><img alt="mobile_7.webp" data-src="https://github.com/xptsp/openwrt-media-downloader/blob/main/screenshots/mobile_7.webp?raw=true" height="366" width="165" data-lqip="true" src="data:image/webp;base64,UklGRj4AAABXRUJQVlA4IDIAAAAQAwCdASoJABQAPzmGulQvKSWjMAgB4CcJZwAAetFF6wAA/ux5tS+1n8oSUAHQALwAAA=="></a></td>
  </tr>
  <tr>
    <td><a href="https://github.com/xptsp/openwrt-media-downloader/blob/main/screenshots/mobile_8.webp?raw=true" class="popup img-link"><img alt="mobile_8.webp" data-src="https://github.com/xptsp/openwrt-media-downloader/blob/main/screenshots/mobile_8.webp?raw=true" height="366" width="165" data-lqip="true" src="data:image/webp;base64,UklGRkIAAABXRUJQVlA4IDYAAAAQAwCdASoJABQAPzmGulOvKKWisAgB4CcJZwAAetFoQQAA/uv3KFNjBIHdLra0vjtqg0swAAA="></a></td>
    <td><a href="https://github.com/xptsp/openwrt-media-downloader/blob/main/screenshots/mobile_8b.webp?raw=true" class="popup img-link"><img alt="mobile_8b.webp" data-src="https://github.com/xptsp/openwrt-media-downloader/blob/main/screenshots/mobile_8b.webp?raw=true" height="366" width="165" data-lqip="true" src="data:image/webp;base64,UklGRkIAAABXRUJQVlA4IDYAAAAQAwCdASoJABQAPzmEuVOvKKWisAgB4CcJZwAAetGJiaAA/uvvcJrUE8AaaE+W0pTjMmNLMAA="></a></td>
    <td><a href="https://github.com/xptsp/openwrt-media-downloader/blob/main/screenshots/mobile_8c.webp?raw=true" class="popup img-link"><img alt="mobile_8c.webp" data-src="https://github.com/xptsp/openwrt-media-downloader/blob/main/screenshots/mobile_8c.webp?raw=true" height="366" width="165" data-lqip="true" src="data:image/webp;base64,UklGRlYAAABXRUJQVlA4IEoAAABQAwCdASoJABQAPzmGvFQvKSYjMAgB4CcJZwAAUrVbxOqiIAD+y/sf9wxZNEY3VbBuifVdlokC6vy0VJjGoxxQQyOUtvSJ0swAAA=="></a></td>
    <td></td>
  </tr>
</table>

----

## Installation

You can install the app either through your OpenWrt package repository or from a 
standalone APK file. Installing from the repository lets you use OpenWrt’s package 
manager to find and install it. If you want to download just the APK file, you can 
install it directly on your device. You can even install the app as a Docker
container!  Choose whichever method fits how you manage packages on your system.

Once installed, your media downloader will be available at 
[http://localhost:8080](http://localhost:8080).  Start adding series and enjoy!

### Option 1: My Repository

First, add my repository.  This step can be skipped if you've already done so:
```shell
echo "https://xptsp.github.io/openwrt-repo/apk/all/packages.adb" >> repositories
wget http://xptsp.github.io/openwrt-repo/apk/xptsp.pem -O keys/xptsp.pem
```

Then install the package:
```shell
apk update
apk add media-downloader
```

### Option 2: Install via APK
```shell
wget https://github.com/xptsp/openwrt-media-downloader/releases/download/v3.2/media-downloader-3.2-r1.apk
apk add media-downloader-3.2-r1.apk --allow-untrusted
```
 
### Option 3: Via Docker

Once you have Docker Engine and Docker Compose installed, start the service:
```shell
docker build -t media-downloader .
docker run -d --name xptsp/media-downloader:latest \
  -p 8080:8080 \
  -v media-downloader-config:/etc/config \
  -v /path/to/media:/mnt/sda1 \
  media-downloader
```

