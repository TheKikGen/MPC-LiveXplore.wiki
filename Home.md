        __ __| |           |  /_) |     ___|             |           |

           |   __ \   _ \  ' /  | |  / |      _ \ __ \   |      _` | __ \   __|
           |   | | |  __/  . \  |   <  |   |  __/ |   |  |     (   | |   |\__ \
          _|  _| |_|\___| _|\_\_|_|\_\\____|\___|_|  _| _____|\__,_|_.__/ ____/

# 🎹 MPC-LiveXplore Wiki

Welcome to the **MPC-LiveXplore** documentation hub. This wiki covers hardware analysis, Linux system internals, custom firmware workflows, MIDI routing, and modding guides for the Akai MPC standalone series (Live, Live II, X, One, and Force).

---

## 🧭 Navigation Hub

| Section | Description |
| :--- | :--- |
| [🛠️ Core System & Hacks](#️-core-system--hacks) | Root access, SSH setup, overlays, and boot modes |
| [🎹 MIDI & Controller Customization](#-midi--controller-customization) | Port expansion, MIDI mapping, and internal routing |
| [🎨 Content, Presets & Assets](#-custom-content--assets) | Arp templates, direct plugin links, and splash screens |
| [🔍 Diagnostics & Hardware](#-device-diagnostics--hardware) | Disassembly shots, teardown analysis, I2C, and EMMC specs |

---

## 🛠️ Core System & Hacks

Everything related to the underlying embedded Linux operating system and runtime customization:

* **[Enabling SSH on MPC Live, X, One & Force](wiki/Enabling-SSH-on-the-MPC-Live-X-one-Force)** — Step-by-step guide to unlock network shell access.
* **[How to Activate the Linux Serial Console](wiki/How-to-activate-the-linux-serial-console)** — Pinouts and UART baud settings for low-level recovery and debugging.
* **[Understanding Overlays in the MPC Filesystem](wiki/About-overlays-in-the-MPC-filesystem)** — How OverlayFS is utilized for immutable root storage.
* **[Custom Scripts with Autorun on AKAI MPC](wiki/Custom-scripts-with-autorun-on-AKAI-MPC)** — Hooking initialization routines during boot.
* **[The Autorun Mode](wiki/The-autorun-mode)** — Overview and mechanics of the standalone autorun feature.
* **[Extracting the 2.6 Rootfs Image from `update.img`](wiki/How-to-extract-the-2.6-rootfs-img-from-the-update.img)** — Firmware unpacking and loop-mounting.
* **[Iamforce: MPC Live as a Force Proof of Concept](wiki/Iamforce-:-a-MPC-Live-like-a-Force-proof-of-concept)** — Running the Akai Force software ecosystem on MPC hardware.
* **[MPC 3 First Analysis](wiki/MPC-3-first-analysis)** — Architectural changes and observations in MPC OS 3.x.

---

## 🎹 MIDI & Controller Customization

Control surface hacks, driver behaviors, and signal routing:

* **[Add 2 New MIDI Ports (C & D) via MIDI-OX](wiki/Add-2-new-midi-ports-C-D---a-quick-guide-with-MIDI-OX)** — Expand routing capabilities over USB-MIDI.
* **[Global MIDI Mapping in Standalone Mode](wiki/MPC-and-Force-global-midi-mapping-in-standalone-mode-how-to)** — Remap hardware controls and external controllers permanently.
* **[MPC Internal Controller: MIDI Aspects](wiki/MPC-internal-controller---Midi-aspects)** — Packet format, endpoints, and internal communication between UI and DSP.
* **[Libinput Devices in the MPC](wiki/Libinput-devices-in-the-MPC)** — Touch screen, wheel, and event handling under `/dev/input/`.

---

## 🎨 Custom Content & Assets

* **[Custom Arp Patterns in Standalone Mode](wiki/Custom-Arp-Patterns-in-standalone-mode-for-MPCs-and-Force)** — Create and inject user arpeggiator presets.
* **[Direct Download Links for Akai AIR Plugins Content](wiki/DIRECT-DOWNLOAD-LINKS-FOR-AKAI-AIR-PLUGINS-CONTENTS)** — Standalone package repositories and assets.
* **[Splash Screen Image Format & Customization](wiki/Splash-screen-image-format)** — Graphic dimensions, bit depth, and storage paths for custom boot logos.
* **[MPC Settings File Properties](wiki/MPC-settings-file-properties)** — Breakdown of preference keys, default values, and XML flags.

---

## 🔍 Device Diagnostics & Hardware

Board layouts, chip identification, and troubleshooting:

* **[MPC Live Hardware Pictures](wiki/MPC-Live-Hardware-pictures)** — High-resolution PCB teardowns and component references.
* **[MPC Live II Coming Soon & Details](wiki/MPC-Live-II-coming-soon...)** — Hardware revision deltas and revisions.
* **[Internal EMMC Disk Information](wiki/MPC-Live-X-internal-EMMC-disk-informations)** — Partition layout, flash wear, and mounting tables.
* **[SSD Partitioning Guide](wiki/SSD-partitioning)** — Preparing and formatting internal SATA drives.
* **[I2C Devices Overview](wiki/I2C-Devices)** — Bus topology, addresses, and onboard peripherals.
* **[InMusic & Akai Device IDs](wiki/Akai--InMusic-device-Ids)** — USB Vendor/Product IDs and hardware revision codes.
* **[Serial Number Decoding Structure](wiki/MPCs-and-other-InMusic-products-serial-number-structure)** — Production batches, factories, and dates.

---

## 🩹 Troubleshooting & Bug Fixes

* **[MPC Touch: Solving Sound Pops & Cracks](wiki/MPC-Touch-:-How-to-solve-sound-pops-and-cracks)** — Buffer configuration and USB driver latency adjustments.
* **[MPC Touch: Black Screen Syndrome (Windows 10)](wiki/MPC-Touch-black-screen-syndrom-(Win-10))** — DisplayLink driver workarounds and registry fixes.