---
title: "Bluetooth Keeps Disconnecting on Linux: How to Fix RTL8761BU Dongles Like the TP-Link UB500"
date: 2026-12-30T00:59:23+00:00
draft: false
tags: ["linux", "ubuntu", "bluetooth", "xbox-controller", "realtek", "rtl8761bu", "firmware", "linux-gaming", "how-to", "guide"]
author: ["darren horrocks"]
description: "Xbox controller or Bluetooth mouse randomly disconnecting on Ubuntu or another Linux distro? How to check and downgrade the firmware on Realtek RTL8761BU dongles like the TP-Link UB500."
---

My Xbox Series X|S controller kept randomly disconnecting from Bluetooth on my Ubuntu PC while I was using it. It wasn't going to sleep or out of range, and updating the controller's own firmware made no difference.

The cause was the firmware that Linux loads into my USB Bluetooth dongle, a TP-Link UB5A with a Realtek RTL8761BU chip. That firmware comes from the linux-firmware project, so you can hit the same problem on Debian, Fedora, Arch, Linux Mint and other distros. Downgrading it to the previous version fixed it for me.

<!--more-->

## Why RTL8761BU dongles disconnect on Linux

A lot of cheap USB Bluetooth 5.x adapters use the RTL8761BU, including the TP-Link UB500 and plenty from other brands.

These dongles don't hold a complete firmware of their own. Linux loads one into the dongle each time it's plugged in, and since May 2023 linux-firmware has supplied version `0xdfc6d922`. On some setups, that version randomly drops Bluetooth Low Energy (BLE) devices.

There's a [kernel bug report from 2024](https://bugzilla.kernel.org/show_bug.cgi?id=219234) about Xbox controllers, and [xpadneo](https://github.com/atar-axis/xpadneo/blob/master/docs/BT_DONGLES.md), the Linux driver for Xbox controllers, lists this version as known bad.

## Symptoms

- An Xbox controller, mouse or other BLE device disconnects while you're using it, then usually reconnects a few seconds later.
- There's no obvious trigger.
- Other Bluetooth devices can be fine. My headset kept playing on the same dongle while the controller dropped.

If you record the Bluetooth traffic with `btmon`, the disconnect reason is `0x22`, "LL Response Timeout". That means one side stopped answering the other. My controller had been sending input normally until 13 ms before it dropped.

## Check your Bluetooth dongle's firmware version

First, look for the dongle:

```bash
lsusb
```

The common IDs are `2357:0604` (TP-Link) and `0bda:8771` (various brands). Yours may be different, as other brands use their own.

Unplug the dongle, plug it back in, then check which firmware was loaded:

```bash
sudo dmesg | grep "RTL: fw version"
```

If you have an RTL8761BU dongle and it says `0xdfc6d922`, you have the version with the problem. Not everyone with it gets disconnects, so if yours works, leave it alone.

## How to downgrade the RTL8761BU firmware

The version you want is `0x09a98a6b`, which linux-firmware shipped from December 2021 until May 2023.

I tested these steps on Ubuntu 26.04. They put the older file in `/lib/firmware/updates`, which Linux checks before the normal firmware folder. Nothing from your distro is overwritten, and package updates won't undo it. If your distro has a read-only system folder, such as an immutable distro or NixOS, you'll need to use its own way of adding firmware.

**1. Download the older firmware** from the linux-firmware repository:

```bash
curl -L -o rtl8761bu_fw.bin https://gitlab.com/kernel-firmware/linux-firmware/-/raw/45dc5f0b8e2f/rtl_bt/rtl8761bu_fw.bin
```

**2. Check that you have the right file:**

```bash
sha256sum rtl8761bu_fw.bin
```

It must print this. If it doesn't, stop here:

```text
148baa25c3db17148047e2ca970b62b0a7a75b960b4762ea20f045b7977cff76  rtl8761bu_fw.bin
```

**3. Install it:**

```bash
sudo install -D -m 644 rtl8761bu_fw.bin /lib/firmware/updates/rtl_bt/rtl8761bu_fw.bin
```

**4. Unplug the dongle, wait a few seconds, and plug it back in.** The firmware only loads when the dongle powers up, so restarting Bluetooth isn't enough. A reboot might not be either, because some PCs keep the USB ports powered.

**5. Check the version again:**

```bash
sudo dmesg | grep "RTL: fw version"
```

The last line should now say `0x09a98a6b`.

If your controller now connects and drops every few seconds, remove it from your Bluetooth settings and pair it again. I had to do that once, and it has been fine since.

## How to undo the downgrade

Delete the file, then unplug the dongle and plug it back in:

```bash
sudo rm /lib/firmware/updates/rtl_bt/rtl8761bu_fw.bin
```

You'll be back on your distro's version. None of this makes a permanent change to the dongle.

## Before you rely on it

This is a workaround. I've been using the older firmware since 27 December 2026 without a disconnect, but that's only a few days.

The older firmware is from 2021, so it's missing whatever Realtek has changed since, and that could include security fixes. I couldn't find a list of changes.

The file you installed will also hide any newer version your distro ships, so remember to remove it when a fixed one comes out.
