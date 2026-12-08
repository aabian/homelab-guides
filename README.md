# homelab-guides

Repository with homelab guides. Documentation, code snippets, diagrams, screenshots to understand software engineering concepts from homelab to production.

I write these guides while I build and test my own homelab. I also record some of this
work on YouTube as **@AbianEngineeringLab**, but each guide stands on its own. You can do
the steps at your own speed.

## Learning path

Read the guides in this order. Each guide in the list assumes the guides before it.

1. [Install Raspberry Pi OS](guides/raspberry-pi-os-installation/README.md)
2. [Install Pi-hole on a Raspberry Pi](guides/pi-hole-on-raspberry-pi/README.md)

## Guides

| Guide | Difficulty | Status | Result |
|---|---|---|---|
| [Install Raspberry Pi OS](guides/raspberry-pi-os-installation/README.md) | beginner | draft | A Raspberry Pi with Raspberry Pi OS Lite that you can connect to over SSH |
| [Install Pi-hole on a Raspberry Pi](guides/pi-hole-on-raspberry-pi/README.md) | beginner | draft | Pi-hole blocks advertisement domains for your network |

Each guide shows the software versions that it was tested with, and the date of the test.

## How to read these guides

- The guides use ASD-STE100 Simplified Technical English: short sentences, one
  instruction for each sentence.
- Text in angle brackets, such as `<pi-ip-address>`, is a placeholder. Replace it with
  your own value.
- A guide with `status: draft` in its header is not complete. Its steps are not tested
  yet.
- A guide that has a recorded walk-through shows the video link below its title. A guide
  with no link is complete without one.

## Before you use a guide

These guides show learning setups. They are not production setups. Adapt
authentication, backups, networking and security to your own environment before you use
them for real data. Each guide has a section that tells you how to undo the changes.

## License

See [LICENSE](LICENSE).
