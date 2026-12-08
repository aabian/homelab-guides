---
description: Install Raspberry Pi OS Lite with Raspberry Pi Imager and connect to the Raspberry Pi over SSH.
hardware: [Raspberry Pi 3 Model B]
software: ["Raspberry Pi Imager <version>", "Raspberry Pi OS Lite (64-bit), Debian Trixie base"]
difficulty: beginner
last_verified: 2026-12-08    # skeleton date; replace after a full run of the steps
status: draft
---

# Install Raspberry Pi OS

<!-- Optional. Add this line only when the video and this guide are both published.
     Never a placeholder, and never an episode ID:
Watch: [<video title>](<url>)
-->

> **Tested with:** Raspberry Pi Imager `<version>`, Raspberry Pi OS Lite (64-bit) based on
> Debian Trixie, on a Raspberry Pi 3 Model B.
>
> **Last verified:** not yet. This guide is a draft.
>
> This guide shows a learning setup. Adapt authentication, backups, networking and
> security to your own environment before you use it for real data.

<!-- verify: Imager version, menu names and screen order in a full run before status: published -->

## Introduction

This guide installs an operating system on a Raspberry Pi. At the end, the Raspberry Pi
starts from a new microSD card. You can connect to it over SSH from your computer.

SSH (Secure Shell) is a protocol that lets you type commands on a remote computer.

This guide uses Raspberry Pi OS Lite, because the Raspberry Pi will run as a server with
no screen. The next guide installs Pi-hole on this Raspberry Pi.

This guide does not explain SSH keys, firewall settings or security hardening.

## Before you start

You need:

- A Raspberry Pi. This guide uses a Raspberry Pi 3 Model B.
- A microSD card of 8 GB or more, and a card reader for your computer.
- The correct power supply for your Raspberry Pi.
- An Ethernet cable to your router or switch. Wi-Fi also works, but a cable is better for
  a server.
- A computer with Windows, macOS or Linux.

Time: about 30 minutes.

## About Raspberry Pi OS and the other operating systems

Raspberry Pi Imager is the official tool to install an operating system on a microSD
card. Download it from <https://www.raspberrypi.com/software/>. Imager can install many
operating systems, not only Raspberry Pi OS.

### Raspberry Pi OS

Raspberry Pi OS is the official operating system. It is based on Debian Linux. It has
three editions:

| Edition | What it contains | Use it for |
|---|---|---|
| Raspberry Pi OS | A desktop and basic software | A small desktop computer with a screen |
| Raspberry Pi OS Full | A desktop, basic software and recommended applications | Learning and education |
| Raspberry Pi OS Lite | A command line only, with no desktop | A server with no screen, such as Pi-hole |

Each edition has a 64-bit and a 32-bit version. Use the 64-bit version on a Raspberry Pi
3, 4 or 5. Use the 32-bit version on older models with a 32-bit processor.

### Other operating systems in Imager

Imager also lists operating systems for specific uses:

<!-- verify: exact category names and the operating systems in each, in the current Imager -->

| Category | Examples | Use it for |
|---|---|---|
| Other general-purpose OS | Ubuntu | A different Linux distribution |
| Media player OS | LibreELEC, OSMC (Kodi) | A media centre for a TV |
| Emulation and game OS | RetroPie, Batocera, Lakka, Recalbox | Retro games with a controller |
| Other specific-purpose OS | Home Assistant OS | Home automation |
| Misc utility images | Bootloader | Repair or update the Raspberry Pi firmware |

### The edition that this guide uses

This guide uses **Raspberry Pi OS Lite (64-bit)**. The Raspberry Pi 3 Model B has 1 GB of
memory. A desktop uses memory that a server does not need. You will control the Raspberry
Pi over SSH.

## Step 1: Install Raspberry Pi Imager

1. Go to <https://www.raspberrypi.com/software/>.
2. Download Imager for your operating system.
3. Install Imager and start it.

<!-- ![The Raspberry Pi software page](img/01-download-imager.png) -->

## Step 2: Select the device

1. Insert the microSD card into your computer.
2. In Imager, select your Raspberry Pi model. This guide uses Raspberry Pi 3.

<!-- ![Select the device](img/02-select-device.png) -->

## Step 3: Select the operating system

1. Open the Raspberry Pi OS (other) list. <!-- verify: menu name -->
2. Select **Raspberry Pi OS Lite (64-bit)**.

<!-- ![Select the operating system](img/03-select-os.png) -->

## Step 4: Select the storage

> **Warning:** Imager erases all data on the card that you select. Make sure that you
> select the microSD card and not a different disk.

1. Select the microSD card.

<!-- ![Select the storage](img/04-select-storage.png) -->

## Step 5: Customise the operating system

Imager can configure the operating system before the first start. Use this step to enable
SSH. The Raspberry Pi has no screen, so this is the only way to connect to it.

1. **Hostname:** type a name for the Raspberry Pi, for example `<pi-hostname>`.
2. **Localisation:** select your time zone and keyboard layout.
3. **User:** type a username and a strong password. Keep the password in a password
   manager.
4. **Wi-Fi:** leave it empty if you use an Ethernet cable.
5. **Remote access:** enable SSH. Select password authentication.

<!-- verify: tab names Hostname, Localisation, User, Wi-Fi, Remote access in the current Imager -->

<!-- ![Customise the hostname](img/05-customise-hostname.png) -->
<!-- ![Customise the user](img/06-customise-user.png) -->
<!-- ![Enable SSH](img/07-enable-ssh.png) -->

## Step 6: Write the card

1. Make sure that the summary shows the correct device, operating system and storage.
2. Start the write.
3. Wait until Imager writes and verifies the card.
4. Remove the card from your computer.

<!-- ![Write the card](img/08-write.png) -->

## Step 7: Start the Raspberry Pi

1. Put the microSD card into the Raspberry Pi.
2. Connect the Ethernet cable.
3. Connect the power supply. The Raspberry Pi starts.
4. Wait two minutes. The first start takes longer than the next starts.

## Step 8: Give the Raspberry Pi a fixed address

A server needs an address that does not change. Pi-hole needs a fixed address.

1. Open the administration page of your router.
2. Find the list of connected devices, and find the Raspberry Pi by its hostname.
3. Make a DHCP reservation for the Raspberry Pi. Each router uses a different name for
   this function.
4. Write down the address. This guide uses `<pi-ip-address>` for it.

<!-- ![DHCP reservation on the router (redact all addresses)](img/09-dhcp-reservation.png) -->

## Step 9: Connect over SSH

1. Open a terminal on your computer.
2. Type this command. Use your username and the address of the Raspberry Pi.

   ```bash
   ssh <your-username>@<pi-ip-address>
   ```

3. The first time, SSH asks you to trust the Raspberry Pi. Type `yes`.
4. Type your password.

<!-- ![First SSH connection](img/10-ssh-connect.png) -->

## Step 10: Update the operating system

Install the latest updates:

```bash
sudo apt update
```

```bash
sudo apt full-upgrade -y
```

Restart the Raspberry Pi:

```bash
sudo reboot
```

Wait one minute, then connect again with SSH.

## Verify it works

1. Connect over SSH with the command from step 9.
2. Show the operating system version:

   ```bash
   cat /etc/os-release
   ```

   The output shows Raspberry Pi OS or Debian, and the version name.

3. Show the processor architecture:

   ```bash
   uname -m
   ```

   The output is `aarch64` for a 64-bit system.

## If something goes wrong

### The Raspberry Pi does not appear in the router list

The Raspberry Pi did not start, or the cable is not connected. Make sure that the green
light on the Raspberry Pi flashes during the start. Make sure that the Ethernet lights
are on. Write the card again if the green light does not flash.

### SSH shows "Connection refused"

SSH is not enabled. Write the card again, and enable SSH in step 5.

### SSH shows "Permission denied"

The username or the password is not correct. Write the card again with a new user.

### SSH shows "REMOTE HOST IDENTIFICATION HAS CHANGED"

You installed a new operating system on the same address. Remove the old key from your
computer, then connect again:

```bash
ssh-keygen -R <pi-ip-address>
```

## How to undo this

1. Remove the DHCP reservation from your router.
2. Write a different operating system to the microSD card with Imager, or erase the card.

## Next steps

- [Install Pi-hole on a Raspberry Pi](../pi-hole-on-raspberry-pi/README.md)

Some of this setup is also recorded on my YouTube channel, @AbianEngineeringLab.
