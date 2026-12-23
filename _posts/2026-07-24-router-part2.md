---
title: My Router - Part 2
description: Adding Adblocking, plus other OpenWrt customization for my Router!
date: 2026-07-24 22:56:00 -0600
categories: [Router]
tags: [Router]
image:
  path: /assets/img/router/e8450_side.webp
  lqip: data:image/webp;base64,UklGRhYBAABXRUJQVlA4WAoAAAAQAAAAFwAAFwAAQUxQSMQAAAAJuS5E9D80lBLZlm1bvCfg8f37/PxWfQsN8QUMZn+RYiImYAJ+/cMPg7/87e76k5qfzO9s7z3P/OZ01ZXeRq+H1RRaqJbFzmC9QtpR9IGbe3XmQxGZdq/bTfq4o3u123KfqGC3bjdDHKJbt9zOx4Q26OZ8XVtncNiHsJg+fHO4EaFPxplBKJ/eWG7YicScZWtqp4T/53Xrhp0+0m63MU3ro1rrXt0eXKp0tlVvTbaDW6uinnaiWoLQZo0RFoLC2JaZbcYAVlA4ICwAAADwAgCdASoYABgAP3Gszl20rSokqAqqkC4JaQAAO30RAAD+5hLzFFTzMvgAAA==
  width: 190
  height: 190
---

We created an acceptable factory-equivant router in [the first part of this journey](/posts/router-part1/), but I know we can do better!
So let's add some essential services to our router!

---------

## Customize LUCI

> Note that all packages in my repo are compiled for the **aarch64_cortex-a53** architechiture, with exception of themes
> and config apps.  They may or may not work on other architechitures.  You have been warned!
{: .prompt-warning }

First, we need to add the XPtsp OpenWrt repo to the mix.
```shell
echo "https://xptsp.github.io/openwrt-repo/apk/all/packages.adb" >> /etc/apk/repositories.d/xptsp.list
echo "https://xptsp.github.io/openwrt-repo/apk/aarch64_cortex-a53/packages.adb" >> /etc/apk/repositories.d/xptsp.list
wget http://xptsp.github.io/openwrt-repo/apk/aarch64_cortex-a53/xptsp.pem -O /etc/apk/keys/xptsp.pem
```

I frankly think the default theme for LUCI is terrible, so I'm installing a new theme.
I'm also configuring the wallpaper to use the on-device background present in the
theme package, as well as forcing dark mode:
```shell
apk add luci-theme-footstrap
uci set luci.main.mediaurlbase='/luci-static/footstrap'
uci commit
```

Let's configure the FootStrap theme:
```shell
uci set footstrap.settings=footstrap
uci set footstrap.settings.layout='top'
uci set footstrap.settings.darkmode='auto'
uci set footstrap.settings.palette='hicontrast'
uci set footstrap.settings.wallpaper='file'
uci set footstrap.settings.tint='0'
uci set footstrap.settings.accent='0'
uci set footstrap.settings.good='0'
uci set footstrap.settings.warn='0'
uci set footstrap.settings.danger='0'
uci set footstrap.settings.card='0'
uci set footstrap.settings.control='0'
uci set footstrap.settings.bar='0'
uci set footstrap.settings.line='0'
uci set footstrap.settings.rounding='12'
uci set footstrap.settings.autocollapse='on'
uci set footstrap.settings.tint_strength='100'
uci set footstrap.settings.density='normal'
uci set footstrap.settings.photo_dim='0'
uci set footstrap.settings.pattern_size='440'
uci set footstrap.settings.pattern_strength='20'
uci set footstrap.settings.pattern_ink='theme'
uci set footstrap.settings.login_bg='11e50a2794c1a02551b7a331063dc84e'
uci set footstrap.settings.content_width='1280'
uci commit
```

I'm also replacing the default login wallpaper:
```shell
FILE=/etc/footstrap/login-bg
wget https://xptsp.github.io/assets/img/nas/splash.webp -O ${FILE}
echo "${FILE}" >> /etc/sysupgrade.conf
```
> All Images used are property of their respective trademark and/or copyright holders.
{: .prompt-tip }

![Wallpaper](/assets/img/nas/splash.webp){: lqip="data:image/webp;base64,UklGRjIAAABXRUJQVlA4ICYAAACwAgCdASoUAAsAPzmGuVQvKSWkMAgB4CcJaQAAeyAA/u7Yu+pAAA=="}

OpenWrt Login screenshot:
![Login Screen](/assets/img/router/login.webp){: lqip="data:image/webp;base64,UklGRj4AAABXRUJQVlA4IDIAAABQAwCdASoUAA8APzmGuVOvKSWisAgB4CcJZwAAW+vfI+x/gAD+6MvlRGwqvpLeD+AAAA=="}

OpenWrt Status page screenshot using Footstrap theme:
![Login Screen](/assets/img/router/status.webp){: lqip="data:image/webp;base64,UklGRkIAAABXRUJQVlA4IDYAAAAwAwCdASoUAA8APzmGuVOvKSWisAgB4CcJZwAAg/sWz4AAAP7toMwysJCin2sjqKMZpaP8AAA="}

---------

## Network-wide Ad Blocking

We need to install and configure AdGuardHome.  I am sharing my AGH configuration file,
slighty modified to change the password held within.
```shell
apk add adguardhome luci-app-adguardhome
wget https://xptsp.github.io/assets/files/adguardhome.yaml -O /etc/adguardhome/adguardhome.yaml
```

We need to move dnsmasq to port 54 so AdGuardHome can use port 53:
```shell
NET_ADDR=$(uci get network.lan.ipaddr | cut -d\/ -f 1)
uci set dhcp.@dnsmasq[0].noresolv='0'
uci set dhcp.@dnsmasq[0].cachesize='1000'
uci set dhcp.@dnsmasq[0].rebind_protection='0'
uci set dhcp.@dnsmasq[0].port='54'
uci set dhcp.@dnsmasq[0].nonwildcard='0'
uci -q delete dhcp.@dnsmasq[0].server
uci set dhcp.lan.leasetime='24h'
uci -q delete dhcp.lan.dhcp_option
uci -q delete dhcp.lan.dns
uci add_list dhcp.lan.dhcp_option='3,'"${NET_ADDR}"
uci add_list dhcp.lan.dhcp_option='6,'"${NET_ADDR}"
```

We need to set up the firewall rule to redirect all DNS requests (port 53) to
the router.  This way, devices can't access other DNS services, bypassing AGH.
```shell
uci -q del firewall.dns_int
uci set firewall.dns_int='redirect'
uci set firewall.dns_int.family='any'
uci set firewall.dns_int.name='DNS to AdGuardHome'
uci set firewall.dns_int.src='lan'
uci set firewall.dns_int.src_dport='53'
uci set firewall.dns_int.proto='tcp udp'
uci set firewall.dns_int.target='DNAT'
uci set firewall.dns_int.dest_port='53'
```

Now restart services so we can enjoy far less ads on our network!
```shell
uci commit
service firewall restart
service dnsmasq restart
service adguardhome restart
```

The web address for the AGH on your router is ```http://openwrt.lan:3000/```
(unless you've changed the hostname).  Username is **root**, password is **admin**.

I highly recommend changing the username/password credentials.  I recommend reading the page at
[https://github.com/AdguardTeam/AdGuardHome/wiki/Configuration#password-reset](https://github.com/AdguardTeam/AdGuardHome/wiki/Configuration#password-reset)
for advice on how to do this.

Restarting the **adguardhome** service after making changes to **/etc/adguardhome/adguardhome.yml** is
necessary.

---------

## Network-wide Network Time

Let's enable the built-in NTP server for OpenWrt.  I'm in the **America/Chicago** timezone,
so these settings are appropriate for me.
```shell
uci set system.ntp.enable_server='1'
uci set system.@system[0].zonename='America/Chicago'
uci set system.@system[0].timezone='CST6CDT,M3.2.0,M11.1.0'
```

We need to add a DHCP option for clients to use the NTP server on the router:
```shell
NET_ADDR=$(uci get network.lan.ipaddr | cut -d\/ -f 1)
uci add_list dhcp.lan.dhcp_option="42,${NET_ADDR}"
```

Let's configure firewall to force clients to use our NTP server.  According to Google,
```Redirecting NTP requests through a firewall is essential to ensure that internal devices
synchronize their time with a designated NTP server, rather than relying on potentially
unreliable external servers. This helps maintain network security and time accuracy across devices.```
```shell
uci set firewall.ntp="redirect"
uci set firewall.ntp.family='any'
uci set firewall.ntp.name='Redirect NTP'
uci set firewall.ntp.target='DNAT'
uci set firewall.ntp.src='lan'
uci set firewall.ntp.src_dport='123'
uci set firewall.ntp.proto='udp'
uci set firewall.ntp.dest_port='123'
```

Finally, we need to commit changes and restart services:
```shell
uci commit
service sysntpd restart
service dnsmasq restart
```

----

## Wake-On-LAN

I need this so I can power on a machine if I need to access it remotely:
```shell
apk add luci-app-wol
uci set etherwake.setup.interface='br-lan'
uci commit
```

Let's add some targets so we can easily wake my machines over the network:
```shell
uci add luci-wol.moe_pc=target
uci set luci-wol.moe_pc.name='Moe'
uci set luci-wol.moe_pc.mac='F2:B0:C4:87:4A:13'
uci set luci-wol.moe_pc.iface='br-lan'
uci set luci-wol.moe_pc.broadcast='1'

uci add luci-wol.larry_pc=target
uci set luci-wol.larry_pc.name='Larry'
uci set luci-wol.larry_pc.mac='12:BE:29:E0:97:CC'
uci set luci-wol.larry_pc.iface='br-lan'
uci set luci-wol.larry_pc.broadcast='1'

uci add luci-wol.curly_pc=target
uci set luci-wol.curly_pc.name='Curly'
uci set luci-wol.curly_pc.mac='CA:70:26:36:EF:31'
uci set luci-wol.curly_pc.iface='br-lan'
uci set luci-wol.curly_pc.broadcast='1'

uci add luci-wol.shemp_pc=target
uci set luci-wol.shemp_pc.name='Shemp'
uci set luci-wol.shemp_pc.mac='66:1C:C8:CC:AD:43'
uci set luci-wol.shemp_pc.iface='br-lan'
uci set luci-wol.shemp_pc.broadcast='1'
```
----

## Summary

Now that we are done instaling some additional services on our router, let's install
USB support, as well as file sharing programs and a PXE Boot server.
[Onwards to Part 3!](https://xptsp.github.io/posts/router-part3/)

What else can we do?  Let's find out in ({% post_url 2026-07-25-router-part3 %})

### Additional Information

- [OpenWrt Wiki: AdGuard Home](https://openwrt.org/docs/guide-user/services/dns/adguard-home)
- [OpenWrt Wiki: NTP Client / NTP Server](https://openwrt.org/docs/guide-user/services/ntp/client-server)
- [OpenWrt Wiki: Wake-On-Lan](https://openwrt.org/docs/guide-user/services/w_o_l/wol)
