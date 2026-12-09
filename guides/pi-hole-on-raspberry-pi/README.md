---
description: Install Pi-hole natively on a Raspberry Pi and use it as the DNS server for your network.
hardware: [Raspberry Pi 3 Model B]
software: ["Pi-hole Core 6.6", "Pi-hole FTL 6.9", "Pi-hole Web 6.6.1", "Raspberry Pi OS Lite (64-bit), Debian Trixie base"]
difficulty: beginner
last_verified: 2026-12-09
status: draft
---

# Install Pi-hole on a Raspberry Pi

> **Tested with:** Pi-hole Core v6.6, FTL v6.9 and web interface v6.6.1, on Raspberry Pi
> OS Lite (64-bit), on a Raspberry Pi 3 Model B.
>
> **Last verified:** 2026-12-09
>
> This guide shows a learning setup. Adapt authentication, backups, networking and
> security to your own environment before you use it for real data.

## Introduction

This guide installs Pi-hole directly on Raspberry Pi OS, with no Docker container. Then it
makes Pi-hole the DNS server for one device, and after that for your full network.

At the end, Pi-hole blocks advertisement and tracker domains for every device that uses
it. You can see each DNS query in the Pi-hole web interface.

This guide does not explain SSH, addresses or the installation of the operating system.
The previous guide does these steps.

## Before you start

You need:

- A Raspberry Pi with Raspberry Pi OS Lite. Follow
  [Install Raspberry Pi OS](../raspberry-pi-os-installation/README.md) first.
- An SSH connection to the Raspberry Pi.
- A fixed address for the Raspberry Pi. This guide uses `<pi-ip-address>` for it.
- Access to the administration page of your router.

Pi-hole needs 512 MB of RAM and 2 GB of free disk space. A Raspberry Pi 3 Model B is
sufficient.

Time: about 30 minutes.

## What Pi-hole does

DNS (Domain Name System) changes a name, such as `example.com`, into an IP address. Your
device sends a DNS query each time it opens a site or an application connects.

Usually your router answers these queries. Pi-hole replaces the router in this path. When
a name is on a blocklist, Pi-hole sends back an empty answer. The device then cannot
load the advertisement. Pi-hole sends all other queries to an upstream DNS server.

```mermaid
flowchart LR
  D[Device] -->|DNS query| P[Pi-hole on Raspberry Pi]
  P -->|name on blocklist| B[Empty answer]
  P -->|other names| U[Upstream DNS server]
  U -->|IP address| P
  P -->|IP address| D
```

Pi-hole works for all devices that use it, also for TVs and phones with no ad blocker.

> **Warning:** Devices that use Pi-hole cannot find any site when the Raspberry Pi is off.
> Test Pi-hole on one device before you change the router.

## Step 1: Update the operating system

1. Connect to the Raspberry Pi over SSH.
2. Install the latest updates:

   ```bash
   sudo apt update
   ```

   ```bash
   sudo apt full-upgrade -y
   ```

## Step 2: Download the installer

Pi-hole gives a one-line install command that sends a script directly to `bash`. Read a
script before you run it with administrator rights. This guide downloads the script
first.

1. Download the installer:

   ```bash
   wget -O basic-install.sh https://install.pi-hole.net
   ```

2. Read the script. Press `q` to exit:

   ```bash
   less basic-install.sh
   ```

## Step 3: Run the installer

The installer shows one screen for each question. Use the arrow keys to move. Press the
space bar to select an item in a list. Press `Enter` to confirm the screen.

1. Start the installer:

   ```bash
   sudo bash basic-install.sh
   ```

   The installer checks the system. Then it installs the packages that Pi-hole needs.

   ![The installer starts](img/01-initial.png)

2. Read the welcome screen. Select **OK**.

   ![The welcome screen of the installer](img/02-welcome.png)

3. Read the donation notice. Select **OK**.

   ![The donation notice](img/03-donation.png)

4. Read the notice about the static address. Select **Continue**. The previous guide made
   a DHCP reservation for the Raspberry Pi.

   ![The notice about the static address](img/04-static-ip.png)

5. Select the network interface that the Raspberry Pi uses. Select `eth0` for an Ethernet
   cable. Select `wlan0` for Wi-Fi.

   ![Select the network interface](img/05-network-device.png)

6. Select an upstream DNS provider that you trust, for example Quad9 or Cloudflare.

   ![Select the upstream DNS provider](img/06-upstream-dns.png)

7. Select **Yes** to use the default blocklist. The default list is StevenBlack's Unified
   Hosts List.

   ![Use the default blocklist](img/07-blocklist.png)

8. Select **Yes** to enable query logging. The Query Log then shows each DNS query.

   ![Enable query logging](img/08-query-logging.png)

9. Select privacy mode `0`, **Show everything**. This guide is a learning setup, so the
   Query Log shows the full data. A higher mode hides the domains or the clients.

   ![Select the privacy mode](img/09-privacy-mode.png)

10. At the end, the installer shows the address of the web interface and a password. Write
    down both.

## Step 4: Set the web interface password

1. Set a new password. Keep it in a password manager:

   ```bash
   sudo pihole setpassword
   ```

   <!-- verify: v6 command name -->

2. Open `http://<pi-ip-address>/admin` in a browser on your computer.

   ![The login page of the Pi-hole web interface](img/10-login.png)

3. Log in with the new password. The dashboard opens. It shows no queries yet.

   ![The dashboard after the first login](img/11-dashboard.png)

You can change the upstream DNS provider later. Open **Settings > DNS** in the web
interface. Select a different provider. Then select **Save & Apply**. You do not run the
installer again.

![The DNS settings of the web interface](img/12-web-upstream-dns.png)

## Step 5: Test Pi-hole from your computer

Do this test before you change any settings. It sends one query directly to Pi-hole.

1. Ask Pi-hole for a normal domain:

   ```bash
   nslookup example.com <pi-ip-address>
   ```

   The answer contains an IP address.

2. Ask Pi-hole for a domain on the blocklist:

   ```bash
   nslookup doubleclick.net <pi-ip-address>
   ```

   The answer is `0.0.0.0`.

   <!-- verify: doubleclick.net is on the default list, and the v6 default blocking answer -->

## Step 6: Use Pi-hole on one device

1. Open the network settings of one computer or phone.
2. Set the DNS server to `<pi-ip-address>`. Remove all other DNS servers.

   The dialog is different on each operating system. This example shows Ubuntu.

   ![The DNS setting of an Ubuntu client](img/13-client-dns.png)

3. Open a site that shows advertisements.
4. In the Pi-hole web interface, open the **Query Log**. Find the queries from your
   device.

<!-- ![Query log (redact device names and domains)](img/16-query-log.png) -->

## Step 7: Use Pi-hole on the full network

> **Warning:** This step changes DNS for every device at home. Do this step only when
> step 6 works.

1. Open the administration page of your router.
2. Find the DHCP settings.
3. Set the DNS server to `<pi-ip-address>`.
4. Remove the secondary DNS server, or set it to `<pi-ip-address>` too. A public secondary
   server lets devices go around Pi-hole.
5. Save the settings.
6. Disconnect and connect each device to the network again. The devices then receive the
   new DNS server.

Some routers do not let you change the DNS server. For these routers, use one of these
two methods:

- Set the DNS server manually on each device, as in step 6.
- Use the DHCP server of Pi-hole, and disable the DHCP server of the router. This guide
  does not explain this method.

<!-- ![Router DHCP DNS setting (redact all addresses)](img/17-router-dns.png) -->

## Step 8: Allow a blocked domain

A blocklist can stop a site that you need. To allow a domain:

1. In the web interface, open the **Query Log**.
2. Find the blocked domain that the site needs.
3. Add the domain to the allowlist.
4. Load the site again.

You can also allow a domain from the command line:

```bash
pihole allow <domain>
```

<!-- verify: v6 command name and web interface menu names -->

<!-- ![Add a domain to the allowlist](img/18-allowlist.png) -->

## Step 9: Update the blocklists

Pi-hole updates its blocklists automatically each week. To update them now:

```bash
pihole -g
```

<!-- verify: automatic update schedule and v6 command -->

You can also add more blocklists. Open **Lists** in the web interface. Type the address of
the list in the **Address** field. Then select **Add blocklist**. Run `pihole -g` after
you add a list.

![Add a blocklist in the web interface](img/14-add-list.png)

## Verify it works

1. Open the Pi-hole dashboard. The number of queries increases while you use your
   devices.

   ![The dashboard with queries and blocked queries](img/15-dashboard-active.png)

2. Run the test from step 5 again. A blocked domain gives `0.0.0.0`.
3. Show the status of Pi-hole:

   ```bash
   pihole status
   ```

   The output shows that blocking is enabled.

## If something goes wrong

### No device can open a site after step 7

Pi-hole does not answer. Make sure that the Raspberry Pi is on. Then run
`pihole status`. If you cannot fix it quickly, set the router DNS back to its old
value. Then disconnect and connect each device again.

### The web interface does not open

Make sure that you use `http://<pi-ip-address>/admin`. Make sure that the address of the
Raspberry Pi did not change.

### A site does not work correctly

A blocklist stops a domain that the site needs. Do step 8.

### The Query Log shows no queries from a device

The device uses a different DNS server. Some devices and browsers use their own DNS
servers. Do step 6 on that device, and look for a "secure DNS" setting in the browser.

## How to undo this

1. Set the DNS server on the router back to its old value.
2. Set the DNS server on each device from step 6 back to automatic.
3. Disconnect and connect each device to the network again.
4. Remove Pi-hole from the Raspberry Pi:

   ```bash
   pihole uninstall
   ```

   The uninstaller asks about each package. If you are not sure, keep the package.

To start again from zero, write a new operating system to the microSD card.

## Video tutorial in Youtube

Some of this setup is also recorded on my YouTube channel, [@AbianEngineeringLab](https://www.youtube.com/@AbianEngineeringLab).
