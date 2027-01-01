# IoT/OT Traffic Simulator

A fleet of tiny virtual machines that behave like IoT and OT devices, for Zero Trust
and micro-segmentation demos on Proxmox VE. Flag one device, watch the flag spread
from device to device, and let your policy stop it. Nothing in it is harmful: it
contains no malicious code and exploits nothing.

**[Download the latest release](https://github.com/mdisher/IoT-OT-SIM-releases/releases/latest)**
 · **More about the product: <https://dishersolutions.com>**

![The Orchestrator's live map: six zones of devices on VLANs behind a gateway](images/live-map.png)

## What it is

- **49 device types** in four groups: OT and building, healthcare, automotive and
  Workspace (an office, a shop, guest areas). Each has its own name pattern, network card maker, greetings and protocol set.
- **17 protocols on their real ports,** among them Modbus TCP, EtherNet/IP, MQTT,
  SNMP, DICOM, HL7, Open Protocol and MTConnect.
- **Four ready-made fleets:** 14 zones and 72 devices in all, each deployed to
  Proxmox VE in six to seven minutes.
- **The Orchestrator:** one sign-in for a live map, one list of every device and its
  VM, every setting, and one merged log.
- **One deploy flow to Proxmox VE:** a ready-made fleet, a zone you build yourself
  from any of the 49 types, or a few devices for a server that is already there, at
  this site or another.
- **The fleet run from the same place:** the host's health, start, stop and remove,
  and Stop all and Start all to put a whole fleet to sleep and wake it.
- **Tagging that crosses VLANs,** so a segmentation gateway such as a Zscaler Zero
  Trust Branch sees the traffic between zones and can block it.
- **Tagging at the pace of your demo:** a relay speed, Normal, Faster or Turbo, that
  travels with the tag; at Turbo a whole fleet is tagged within about a minute. A
  tagged device picks whom it asks at random, one inside its zone and one outside.
- **Fleet control on the live map:** choose relay and speed, tag one device at
  random, clear all, without leaving the map.
- **Light external traffic** for a metered or slow link: the same traffic, far less
  often; phone-home never stops.
- **Small:** 256 MB of memory a device. A 16 GB host holds a whole fleet.

## In a release

| File | What |
|---|---|
| `iotsim-<version>.iso` | Install ISO; installs unattended. The usual choice. |
| `iotsim-<version>.qcow2` | Disk image, to import as a Proxmox template. |
| `iotsim-<version>-docs.zip` | The guides below as pages and PDFs. |
| `SHA256SUMS` | Checksums: `sha256sum -c SHA256SUMS` |

Only the latest release is offered. All devices of a fleet must run the same release.

## Guides

The guides of the latest release, as web pages: **<https://mdisher.github.io/IoT-OT-SIM-releases/>**

| Guide | What it is | |
|---|---|---|
| [Getting started](https://mdisher.github.io/IoT-OT-SIM-releases/GETTING-STARTED.html) | From a running Proxmox host to a contained fleet, step by step. Start here. | [PDF](https://mdisher.github.io/IoT-OT-SIM-releases/GETTING-STARTED.pdf) |
| [Installing Proxmox VE on a ZT unit](https://mdisher.github.io/IoT-OT-SIM-releases/PROXMOX-INSTALL-ZT.html) | For whoever prepares the host: a ZT400, ZT600 or ZT800 from bare metal to Proxmox VE. It erases the unit. | [PDF](https://mdisher.github.io/IoT-OT-SIM-releases/PROXMOX-INSTALL-ZT.pdf) |
| [Deploying through the web interface](https://mdisher.github.io/IoT-OT-SIM-releases/DEPLOY-WEB.html) | A recorded run using only the Proxmox web interface. | [PDF](https://mdisher.github.io/IoT-OT-SIM-releases/DEPLOY-WEB.pdf) |
| [Deploying from a terminal](https://mdisher.github.io/IoT-OT-SIM-releases/DEPLOY-TERMINAL.html) | The same over SSH, with every command and its output. | [PDF](https://mdisher.github.io/IoT-OT-SIM-releases/DEPLOY-TERMINAL.pdf) |
| [Deployment reference](https://mdisher.github.io/IoT-OT-SIM-releases/DEPLOY.html) | Every setting and why; VLANs; certificate authorities. | [PDF](https://mdisher.github.io/IoT-OT-SIM-releases/DEPLOY.pdf) |
| [Demo script](https://mdisher.github.io/IoT-OT-SIM-releases/DEMO.html) | What to click and what to say. | [PDF](https://mdisher.github.io/IoT-OT-SIM-releases/DEMO.pdf) |
| [Traffic matrix](https://mdisher.github.io/IoT-OT-SIM-releases/TRAFFIC-MATRIX.html) | Who talks to whom, on which port, in which direction. For writing policy. | [PDF](https://mdisher.github.io/IoT-OT-SIM-releases/TRAFFIC-MATRIX.pdf) |
| [Protocols and interfaces](https://mdisher.github.io/IoT-OT-SIM-releases/INTEROP-GUIDE.html) | Every protocol, port and interface in detail. | [PDF](https://mdisher.github.io/IoT-OT-SIM-releases/INTEROP-GUIDE.pdf) |
| [Device identity](https://mdisher.github.io/IoT-OT-SIM-releases/MIMICRY-GUIDE.html) | What a device presents to discovery and classification tools. | [PDF](https://mdisher.github.io/IoT-OT-SIM-releases/MIMICRY-GUIDE.pdf) |
| [The ZTB as a VM on Proxmox](https://mdisher.github.io/IoT-OT-SIM-releases/ZTB-ON-PROXMOX-GUIDE.html) | Every setting the Zscaler ZTB appliance needs as a VM, step by step and as commands. | [PDF](https://mdisher.github.io/IoT-OT-SIM-releases/ZTB-ON-PROXMOX-GUIDE.pdf) |
| [On another hypervisor](https://mdisher.github.io/IoT-OT-SIM-releases/OTHER-HYPERVISORS.html) | What is yours to do where Proxmox VE is not the host. | [PDF](https://mdisher.github.io/IoT-OT-SIM-releases/OTHER-HYPERVISORS.pdf) |

## Terms

Free to use, as is, without warranty. Not open source: this repository holds
releases and guides only, and the source code is not published. Independent work by
Disher Solutions; not a product of Zscaler, Inc., and not endorsed or supported by
Zscaler.
