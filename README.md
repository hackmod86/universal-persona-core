# Universal Persona Core (UPC) — v1.1 Open Hardware Specification

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24911059.svg)](https://doi.org/10.5281/zenodo.24911059)
**License:** CERN Open Hardware Licence Version 2 - Permissive (`CERN-OHL-P-2.0`)  
**Author:** Nick Mela (`hackmod86`)  
**Prior Art Archive:** https://doi.org/10.5281/zenodo.24911059

## Overview
The **Universal Persona Core (UPC)** is an open-hardware architecture for a rugged, hot-swappable local AI compute and redundant memory cartridge. Instead of locking your local LLM weights, voice profile, and episodic vector database inside a single proprietary gadget, the UPC treats the cognitive/memory core as a standardized, console-style cartridge that docks into any custom chassis (animatronic bust, rover, desktop display, vehicle rig, or wearable).

## Core Architecture
* **Radial "Asterisk" PCB Layout & Central Cooling Chimney:** Four vertical daughterboards slot into a base backplane around an axial, helical-rifled 6061-T6 aluminum exhaust core:
  1. **Neural Processing Board (NPB):** Modular flagship smartphone SoC/NPU running quantized local LLMs, STT, and TTS with hardware mic/camera kill-switches.
  2. **Non-Volatile "RAM-Style" Primary Array (NVMA):** Edge-connector flash sticks mechanically locked against drop shock for low-latency active weights and databases.
  3. **Microcontroller I/O Bridge (MCU):** ESP32-S3 / RP2350 handling real-time GPIO, servo telemetry, and hardware interrupts.
  4. **Magnetic Breakaway Mirror Hub (MBMH):** Secondary microSD array attached via spring-loaded magnetic pogo pins for zero-wear hot-swapping.
* **Self-Healing "Local BitTorrent" RAID Memory:** Episodic memory and vector DBs are chunked, hashed, and mirrored across Tier 1 (hardwired internal) and Tier 2 (magnetic hub) arrays with automatic parity recovery and a trickle-charged CMOS keepalive cell.
* **Aerospace Bayonet Breech-Lock Dock:** Push-and-twist MIL-style bottom connector with an asymmetrical master keyway and chassis-ID pins for automatic host reconfiguration.
* **Dual-Mode Kinetic Hot-Swap UPS:** A side planetary-geared crank/hex-driver service port and a backup perimeter-weighted flywheel travel cap charge internal supercapacitors to hold RAM-retention sleep during chassis swaps without wall power.

## Call for Builders
This specification is released freely to the open-hardware and local-AI communities. If you want to breadboard a Version 0.1 proof of concept (Android SoC + ESP32-S3 bridge + 3D-printed bayonet dock), fork this repo and build away.

