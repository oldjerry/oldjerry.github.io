
---
title: "Upgrading OpenWrt with Attended Sysupgrade: Security, Packages, and Recovery"
date: 2026-12-23
draft: false
tags:
  - OpenWrt
  - Attended Sysupgrade
  - ASU
  - Linux
  - Router
  - Security
  - Firmware Upgrade
  - Home Lab
categories:
  - Home Lab
---

## A Security Update Worth Paying Attention To

OpenWrt 25.12.7 was released on December 20, 2026, as the seventh service release of the OpenWrt 25.12 stable series.

This release addresses several security issues, including a critical vulnerability in the default web server, uhttpd.

The most serious issue has a CVSS score of 9.8. An attacker who can reach the router's web management interface may be able to execute commands as root without authentication.

The vulnerability was demonstrated on OpenWrt 25.12.6.

This is not a normal password-related issue. The vulnerable code is reached before authentication, so changing the administrator password does not fix the problem.

OpenWrt's default firewall blocks access to the management web server from the WAN. However, this does not eliminate the risk from devices on the LAN or other networks allowed to access the management interface.

For a home network, this is an important reminder: a router is not just a device providing Internet access. It is also a critical system that protects and manages the rest of the network.

Keeping its firmware and software components updated is part of maintaining the security of the entire home lab.

Official release information:
https://lists.openwrt.org/pipermail/openwrt-announce/2026-December/000092.html

Security advisory:
https://github.com/openwrt/uhttpd/security/advisories/GHSA-788h-w5m4-j5xv

## What Was Fixed in OpenWrt 25.12.7?

The critical uhttpd vulnerability is the main reason this release deserves immediate attention, but it is not the only security fix.

The release also addresses:

- A uhttpd vulnerability with a CVSS score of 7.5 that could cause LuCI and other script handlers to become unavailable.
- Another uhttpd issue with a CVSS score of 3.7 involving a heap buffer over-read.
- DNS and DHCP-related vulnerabilities in dnsmasq.
- DHCPv6 and router advertisement issues in odhcpd.
- Security issues affecting hostapd, wpa_supplicant, and other components.
- Two sandbox escape issues in procd, which could allow processes running with restricted privileges to execute commands as root under certain conditions.

Some issues only affect optional packages or specific configurations. For example, certain dnsmasq vulnerabilities are relevant only when optional DNSSEC or DHCPv6 functionality is enabled.

The important point is that upgrading the firmware addresses multiple vulnerabilities in the system, rather than just the single critical issue.

Official release notes:
https://openwrt.org/releases/25.12/changelog-25.12.7

## Why Firmware Upgrades Can Be More Complicated Than They Look

For a relatively simple OpenWrt installation, upgrading may be straightforward.

However, my home network is not a completely standard configuration.

I have two OpenWrt routers, with one acting as the main router and the other serving as a secondary AP and bypass router. The secondary router runs services such as AdGuard Home and sing-box, and its configuration has evolved through many rounds of testing and optimization.

A firmware upgrade is therefore more than replacing the operating system.

There are several things I want to preserve:

- Network configuration, including interfaces, VLANs, and routing.
- Firewall rules and DHCP settings.
- Installed packages and their dependencies.
- DNS and proxy service configurations.
- Additional scripts and custom settings.
- The overall behavior of the system after reboot.

Traditional sysupgrade can preserve configuration files, but installed packages may need to be reinstalled separately.

This can become inconvenient when a router has accumulated many additional packages over time.

It is also important to remember that keeping configuration files does not automatically guarantee that every third-party package or custom service will work after an upgrade.

This is where Attended Sysupgrade becomes useful.

## What Is Attended Sysupgrade?

Attended Sysupgrade, usually abbreviated as ASU, is a feature that simplifies the OpenWrt firmware upgrade process.

Instead of manually downloading a generic firmware image and reinstalling additional packages afterward, ASU can request a custom firmware image from an upgrade server.

The request includes information such as the device's hardware target and its installed package set.

The server then builds a firmware image for that device, including the requested packages.

This means the resulting image can contain many of the packages already installed on the router, rather than requiring the user to reinstall them individually after flashing.

ASU can also preserve the system configuration during the upgrade.

The process can be summarized as:

1. The router checks for a newer firmware version.
2. It identifies the device target and installed packages.
3. It sends a build request to the Attended Sysupgrade server.
4. The server builds a custom firmware image.
5. The router downloads the generated image.
6. The firmware is installed, with configuration preservation handled by the upgrade process.

The result is a more convenient upgrade workflow, especially for routers with a customized package set.

Official documentation:
https://openwrt.org/docs/guide-user/installation/attended.sysupgrade

ASU project:
https://github.com/openwrt/asu

## Using Attended Sysupgrade Through LuCI

For most users, the LuCI interface is the easiest way to use ASU.

On OpenWrt 25.12, the Attended Sysupgrade application is included by default in fresh installations.

If it is not installed on an existing system, it can be installed using:

```sh
apk -U add luci-app-attendedsysupgrade
```

After installation, open the router's LuCI web interface.

Navigate to:

**System → Attended Sysupgrade**

The general workflow is:

1. Open the Attended Sysupgrade page.
2. Check whether a newer firmware version is available.
3. Review the proposed upgrade and package information.
4. Request a new firmware image.
5. Wait for the server to build the image.
6. Review the generated image and upgrade options.
7. Confirm the upgrade and allow the router to reboot.

The interface provides an option to keep the configuration during the upgrade.

Before proceeding, I would still recommend downloading a separate configuration backup and making sure you have a way to reconnect to the router if something goes wrong.

For a router providing important network services, I would not treat the upgrade as a completely unattended operation.

## Using Attended Sysupgrade from the Command Line

For users who prefer SSH, OpenWrt also provides a command-line tool called `owut`, the OpenWrt Upgrade Tool.

On OpenWrt 25.12, it can be installed with:

```sh
apk -U add owut
```

The first step should be checking the current system and available upgrade:

```sh
owut check
```

This command checks the system and evaluates the proposed upgrade.

Before proceeding, review the output carefully, including:

- Current firmware version.
- Proposed firmware version.
- Device target and profile.
- Package architecture.
- Package updates and compatibility.
- Whether the upgrade image can be built successfully.

If the result indicates that the upgrade is safe to proceed, the next step is:

```sh
owut upgrade
```

This initiates the upgrade workflow through the ASU server.

The exact behavior and available options can depend on the installed owut version, so it is worth reviewing the current documentation before using it in a production router.

owut documentation:
https://openwrt.org/docs/guide-user/installation/sysupgrade.owut

Project repository:
https://github.com/efahl/owut

## Important Things to Check Before Upgrading

ASU makes firmware upgrades easier, but it does not remove the risks associated with flashing a router.

Before upgrading, I would recommend the following checklist.

### 1. Confirm the device and firmware target

Make sure the generated image matches the exact router model and hardware target.

Never assume that firmware images for different devices with similar names are interchangeable.

### 2. Download a configuration backup

Even when configuration preservation is enabled, keep a separate backup.

In LuCI, this is available under:

**System → Backup / Flash Firmware**

The backup should be stored somewhere other than the router itself.

### 3. Review custom packages and services

If the router uses third-party packages, custom scripts, or unusual configurations, check whether they are included in the generated image and whether they are compatible with the target firmware.

This is especially important for routers running DNS, proxy, VPN, or policy-routing services.

### 4. Avoid upgrading multiple critical routers simultaneously

If the main router and secondary router both provide important services, upgrading them one at a time is a safer approach.

This allows you to verify the network after the first upgrade before moving to the next device.

### 5. Plan for possible recovery

Make sure you know how to reconnect to the router if its network configuration changes or it fails to boot.

Depending on the hardware, recovery may require a failsafe mode, serial console, recovery firmware, or another supported procedure.

ASU does not guarantee that every upgrade can be recovered remotely.

## Is Attended Sysupgrade the Same as a Full Backup?

No.

ASU helps rebuild and install firmware with selected packages and preserve configuration. It is not a complete backup of the router's runtime state, nor is it a substitute for maintaining a separate recovery plan.

For example, it may not preserve every manually installed file, custom script, package data directory, or external service configuration unless those items are explicitly managed.

For a customized router, I would still keep:

- A configuration backup.
- A record of additional packages.
- Copies of custom scripts and configuration files.
- Notes about important network and service dependencies.
- A recovery procedure that can be followed if the normal upgrade fails.

The more customized the router becomes, the more important it is to know exactly what needs to be restored.

## My Approach to OpenWrt Maintenance

For my own home lab, I see ASU as a useful improvement to the firmware maintenance process.

It reduces the amount of manual work involved in rebuilding firmware with the installed package set, while making upgrades within the same stable series more convenient.

However, I still prefer to review the upgrade before applying it.

The routers in my home network are not isolated test devices. They provide connectivity and services to other systems, including my Raspberry Pi, NAS, and other clients.

A failed upgrade could affect much more than the router itself.

My preferred approach is therefore:

- Check for security updates regularly.
- Review the release notes and upgrade compatibility.
- Generate a custom firmware image through ASU.
- Back up the configuration before flashing.
- Upgrade one device at a time.
- Verify networking and services after reboot.
- Keep a recovery path available.

## Final Thoughts

OpenWrt 25.12.7 is an important security release, and the critical uhttpd vulnerability is a good reminder that even a router's management interface can become a serious attack surface.

At the same time, Attended Sysupgrade provides a practical way to simplify firmware upgrades for customized OpenWrt installations.

For a home lab, it is a useful balance between convenience and control.

I still want to understand what is being installed, what configuration is being preserved, and how to recover if the upgrade fails.

Automation should make maintenance easier, but it should also make the system more predictable and recoverable.

That is the approach I want to take with my own home network.

---

### References

- OpenWrt 25.12.7 Release Notes  
  https://lists.openwrt.org/pipermail/openwrt-announce/2026-December/000092.html

- OpenWrt uhttpd Security Advisory  
  https://github.com/openwrt/uhttpd/security/advisories/GHSA-788h-w5m4-j5xv

- Attended Sysupgrade Documentation  
  https://openwrt.org/docs/guide-user/installation/attended.sysupgrade

- OpenWrt Upgrade Tool (owut)  
  https://openwrt.org/docs/guide-user/installation/sysupgrade.owut

- Attended Sysupgrade Server  
  https://sysupgrade.openwrt.org/
