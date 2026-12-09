---
description: Install Raspberry Pi OS Lite with Raspberry Pi Imager and connect to the Raspberry Pi over SSH.
hardware: [Raspberry Pi 3 Model B]
software: ["Raspberry Pi Imager v0.2.12", "Raspberry Pi OS Lite (64-bit), Debian Trixie base"]
difficulty: beginner
last_verified: 2026-12-09
status: draft
---

# Install Raspberry Pi OS

> **Tested with:** Raspberry Pi Imager `v0.2.12`, Raspberry Pi OS Lite (64-bit) based on
> Debian Trixie, on a Raspberry Pi 3 Model B.
>
> This guide shows a learning setup. Adapt authentication, backups, networking and
> security to your own environment before you use it for real data.

## Introduction

This guide installs an operating system on a Raspberry Pi. At the end, the Raspberry Pi
starts from a new microSD card. You can connect to it over SSH from your computer.

SSH (Secure Shell) is a protocol that lets you type commands on a remote computer.

This guide uses Raspberry Pi OS Lite, because the Raspberry Pi will run as a server with
no screen.

This guide also sets up login with an SSH key, and turns off login with a password. It
does not explain firewall settings or full security hardening.

## Before you start

Minimal things you need:

- A Raspberry Pi. This guide uses a Raspberry Pi 3 Model B.
- A microSD card of 8 GB or more, and a card reader for your computer.
- The correct power supply for your Raspberry Pi.
- An Ethernet cable to your router or switch.
- A computer with Windows, macOS or Linux.

Some recommendations:

- Match the Raspberry Pi model to the work it must do. Do not buy a more expensive model
  for the sake of it. A modest model is enough for infrastructure monitoring, occasional coding or web browsing.
- Use an Ethernet cable, and not Wi-Fi. A cable gives a stable connection and a stable address.
- Use active cooling if the Raspberry Pi runs 24x7. A case with a fan keeps the processor cool.
- Use a high endurance microSD card. A server writes to the card all the time, for example log files. A high endurance card is more reliable with constant writes.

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

![Raspberry Pi Imager](img/01-imager.png)

## Step 2: Select the device

1. Insert the microSD card into your computer.
2. In Imager, select your Raspberry Pi model. This guide uses Raspberry Pi 3.

![Select the device](img/02-select-device.png)

## Step 3: Select the operating system

1. Open the Raspberry Pi OS (other) list.

   ![Select the operating system](img/03-select-os.png)

2. Select **Raspberry Pi OS Lite (64-bit)**.

   ![Select Raspberry Pi OS Lite](img/04-select-lite.png)

## Step 4: Select the storage

> **Warning:** Imager erases all data on the card that you select. Make sure that you
> select the microSD card and not a different disk.

1. Select the microSD card.

![Select the storage](img/05-select-storage.png)

## Step 5: Customise the operating system

Imager can configure the operating system before the first start. Use this step to enable
SSH. The Raspberry Pi has no screen, so this is the only way to connect to it.

1. **Hostname:** type a name for the Raspberry Pi, for example `<pi-hostname>`.

   ![Customise the hostname](img/06-hostname.png)

2. **Localisation:** select your time zone and keyboard layout.

   ![Customise the localisation](img/07-localisation.png)

3. **User:** type a username and a strong password. Keep the password in a password
   manager.

   ![Customise the user](img/08-username.png)

4. **Wi-Fi:** leave it empty if you use an Ethernet cable.

   ![Customise the Wi-Fi](img/09-wifi.png)

5. **Remote access:** enable SSH. Select password authentication. You need the password
   to copy your SSH key in step 11. Step 13 turns off password login.

   ![Enable SSH](img/10-ssh.png)

6. **Raspberry Pi Connect:** leave it disabled. SSH is sufficient for a server.

   ![Raspberry Pi Connect](img/11-pi-connect.png)

## Step 6: Write the card

1. Make sure that the summary shows the correct device, operating system and storage.
2. Start the write.
3. Wait until Imager writes and verifies the card.
4. Remove the card from your computer.

![Write the card](img/12-summary.png)

## Step 7: Start the Raspberry Pi

1. Put the microSD card into the Raspberry Pi.
2. Connect the Ethernet cable. Or use WiFi depending on your configuration.
3. Connect the power supply. The Raspberry Pi starts.
4. Wait two minutes. The first start takes longer than the next starts.

## Step 8: Give the Raspberry Pi a fixed address

A server needs an address that does not change. Pi-hole needs a fixed address. Use one of
the two options below, not both.

The fixed address must be outside the DHCP pool of your router. If it is inside the pool,
the router can give the same address to another device.

### Option A: a reservation on the router

The router keeps the list of addresses. This option survives a new installation of the
operating system.

1. Open the administration page of your router.
2. Find the list of connected devices, and find the Raspberry Pi by its hostname.
3. Make a DHCP reservation for the Raspberry Pi. Each router uses a different name for
   this function.
4. Write down the address. This guide uses `<pi-ip-address>` for it.

### Option B: a static address on the Raspberry Pi

The Raspberry Pi keeps the address itself. The address does not depend on the router.

These commands run on the Raspberry Pi. Connect over SSH first, as in step 9, and then
come back to this option.

Raspberry Pi OS Trixie manages the network with NetworkManager. The command `nmcli`
configures NetworkManager from the command line.

1. List the connections, and find the name of the connection that you use:

   ```bash
   nmcli connection show
   ```

2. Set the address on that connection. Use the name from the list:

   ```bash
   sudo nmcli connection modify "netplan-wlan0-<wifi-connection-name>" \
     ipv4.method manual \
     ipv4.addresses <pi-ip-address>/24 \
     ipv4.gateway <router-ip-address> \
     ipv4.dns "<dns-server-1> <dns-server-2>" \
     connection.autoconnect yes
   ```

   | Line | What it does |
   | --- | --- |
   | `ipv4.method manual` | Use a static address, and not DHCP |
   | `ipv4.addresses` | The address of the Raspberry Pi, with the size of the network |
   | `ipv4.gateway` | The address of the router |
   | `ipv4.dns` | The DNS servers to use, between quotation marks and separated by a space |
   | `connection.autoconnect yes` | Connect with these settings at every start |

   > **Warning:** The next command restarts the connection. An SSH session on that
   > connection stops. Connect again at the new address.

3. Apply the settings:

   ```bash
   sudo nmcli connection up "netplan-wlan0-<wifi-connection-name>"
   ```

4. The connection stops. Connect again at the new address:

   ```bash
   ssh <your-username>@<pi-ip-address>
   ```

## Step 9: Connect over SSH

1. Open a terminal on your computer.
2. Type this command. Use your username and the address of the Raspberry Pi.

   ```bash
   ssh <your-username>@<pi-ip-address>
   ```

3. The first time, SSH asks you to trust the Raspberry Pi. Type `yes`.
4. Type your password.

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

## Step 11: Connect with an SSH key

An SSH key is a pair of files. The private key stays on your computer. The public key
goes to the Raspberry Pi. With a key, SSH does not ask for the password of the Raspberry Pi.

Do these steps on your computer, not on the Raspberry Pi.

1. Create a key:

   ```bash
   ssh-keygen -t ed25519 -C "<key-comment>"
   ```

2. Push Enter to keep the default file, `~/.ssh/id_ed25519`.
3. Type a passphrase for the key. Keep it in a password manager.
4. Copy the public key to the Raspberry Pi. Type your password when SSH asks for it.

   ```bash
   ssh-copy-id -i ~/.ssh/id_ed25519.pub <your-username>@<pi-hostname>.local
   ```

   If `<pi-hostname>.local` does not work, use `<pi-ip-address>`.

5. Connect again:

   ```bash
   ssh <your-username>@<pi-hostname>.local
   ```

   SSH does not ask for the password of the Raspberry Pi. It can ask for the passphrase
   of the key.

## Step 12: Add a host alias

A host alias is a short name for the connection. SSH reads it from the file
`~/.ssh/config` on your computer.

1. Open `~/.ssh/config` in a text editor. Create the file if it does not exist.
2. Add these lines:

   ```text
   Host <pi-hostname>
       HostName <pi-hostname>.local
       User <your-username>
       IdentityFile ~/.ssh/id_ed25519
       IdentitiesOnly yes
       AddKeysToAgent yes
       UseKeychain yes
   ```

   | Line | What it does |
   | --- | --- |
   | `Host` | The short name that you type after `ssh` |
   | `HostName` | The real name or address of the Raspberry Pi |
   | `User` | The username on the Raspberry Pi |
   | `IdentityFile` | The private key to use |
   | `IdentitiesOnly` | Use only this key, not all the keys in the agent |
   | `AddKeysToAgent` | Keep the key in the SSH agent after the first use |
   | `UseKeychain` | Keep the passphrase in the macOS keychain. macOS only: remove this line on Linux and Windows |

3. Save the file.
4. Connect with the alias:

   ```bash
   ssh <pi-hostname>
   ```

## Step 13: Turn off password login

With password login off, only a computer with your private key can connect.

> **Warning:** If key login does not work, this step locks you out of the Raspberry Pi.
> Do step 11 first. Keep one SSH connection open until you complete the check at the end
> of this step.

Do these steps on the Raspberry Pi, in an SSH connection.

1. Create a configuration file:

   ```bash
   sudo vim /etc/ssh/sshd_config.d/00-hardening.conf
   ```

2. Add these lines, then save the file:

   ```text
   PubkeyAuthentication yes
   PasswordAuthentication no
   KbdInteractiveAuthentication no
   PermitRootLogin no
   ```

   | Line | What it does |
   | --- | --- |
   | `PubkeyAuthentication yes` | Accept login with an SSH key |
   | `PasswordAuthentication no` | Refuse login with a password |
   | `KbdInteractiveAuthentication no` | Refuse the other form of password prompt |
   | `PermitRootLogin no` | Refuse login as the `root` user |

3. Check the configuration for errors. No output means that it is correct.

   ```bash
   sudo sshd -t
   ```

4. Restart the SSH service:

   ```bash
   sudo systemctl restart ssh
   ```

5. On your computer, open a new terminal and connect:

   ```bash
   ssh <pi-hostname>
   ```

   The connection works with no password. Now you can close the old connection.

## Verify it works

1. Connect over SSH with the alias from step 12:

   ```bash
   ssh <pi-hostname>
   ```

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

## How to undo this

To remove a static address from step 8, option B, give the connection back to DHCP:

```bash
sudo nmcli connection modify "netplan-wlan0-<wifi-connection-name>" \
  ipv4.method auto \
  ipv4.addresses "" \
  ipv4.gateway "" \
  ipv4.dns ""
```

```bash
sudo nmcli connection up "netplan-wlan0-<wifi-connection-name>"
```

The Raspberry Pi takes its address from the router again. The address can change.

## Video tutorial in Youtube

Some of this setup is also recorded on my YouTube channel, [@AbianEngineeringLab](https://www.youtube.com/@AbianEngineeringLab).
