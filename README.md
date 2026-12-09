# Universal Persona Core (UPC) — v1.2

## Conceptual Hardware Renders & Exploded Stack

![Universal Persona Core v1.1 vs v1.2 Hardware Render](assets/upc_v1_1_vs_v1_2_render.jpg)
*Side-by-side conceptual comparison of the UPC v1.1 baseline compute/memory cartridge (left) and the v1.2 secure custody revision with integrated 13.56 MHz NFC induction collar, status LEDs, and wearable CC EAL6+ signet ring (right).*

---

### Internal Assembly & Tiered PCB Breakout (`v1.2`)

![Universal Persona Core v1.2 Exploded Breakout Diagram](assets/upc_v1_2_exploded_breakout.jpg)
*Exploded architectural breakout detailing the helical-rifled central cooling chimney, tiered circular PCB stack (MCU bridge, Neural SoC, RAID flash array, and kinetic UPS), magnetic breakaway mirror hub, and MIL-DTL-38999 Series III bayonet breech-lock dock.*

[![License: CERN-OHL-P v2](https://img.shields.io/badge/License-CERN--OHL--P%20v2-blue.svg)](https://ohwr.org/project/cernohl/wikis/Documents/CERN-OHL-version-2)
[![DOI](https://img.shields.io/badge/Zenodo%20Concept%20DOI-10.5281%2Fzenodo.24911059-blue.svg)](https://doi.org/10.5281/zenodo.24911059)
[![Release](https://img.shields.io/badge/Release-v1.2-0284c7.svg)](#whats-new-in-v12)

**Author:** Nick Mela (`hackmod86`)  
**License:** CERN Open Hardware Licence Version 2 — Permissive (`CERN-OHL-P v2`)

The **Universal Persona Core (UPC)** is an open-hardware, portable physical cartridge engineered to decouple persistent AI memory, calibrated conversational shorthand, and user-defined behavioral guardrails from proprietary cloud platforms. Instead of starting over every time compute hardware or model providers change, the UPC acts as a self-sovereign, hardware-custodied "persona module" you can physically dock into any compatible workstation, mobile rig, or cloud bridge.

---

## System Architecture & Cryptographic Trust Topology

```text
+-----------------------------------------------------------------------+        +-------------------------------+
|          UNIVERSAL PERSONA CORE (UPC v1.2) — AIR-GAPPED MODULE        |        |   L2 BLOCKCHAIN ANCHOR        |
|                                                                       |        |  • W3C DID Registry           |
|  [NFC Signet Ring] --13.56MHz--> [NFC Coil + CC EAL6+ Secure Element] |        |  • Periodic Merkle State Root |
|  (CC EAL6+ / ~4cm)               (W3C DID Key Vault & Guardrail Lock) |        |  • ERC-4337 Escrow Vault      |
|                                              |                        |        |  (Zero Raw Memory On-Chain)   |
|                                              v                        |        +---------------+---------------+
|                                 +-------------------------+           |                        ^
|                                 |  ESP32-S3 / RP2350 MCU  |===========+=== [MIL-DTL-38999] ====+
|                                 |  Schema Gate & Hasher   |           |       Breech-Lock      |
|                                 +---+--------+--------+---+           |          Dock          v
|                                     |        |        |               |        +-------------------------------+
|                        +------------+        |        +------------+  |        |  EXTERNAL HOST / ROBOTICS     |
|                        v                     v                     v  |        |  • Workstation / Cloud GPU    |
|               [SoC Neural Board]   [Encrypted Flash]   [RAID Mirror]  |        |  • Autonomous Agents / Bots   |
|               (Helical Chimney)    (Weights/Memory)   (Flywheel UPS)  |        |  • Structured Schema Only     |
+-----------------------------------------------------------------------+        |  [X] Latent Vectors Blocked   |
                                                                                 +-------------------------------+
```

---

## What's New in v1.2

While **v1.1** established the physical, thermal, and power-resilient cartridge architecture, **v1.2** adds a complete **cryptographic custody, authentication, and accountability layer**:

1. **Hardware Root of Trust & W3C DID (`CC EAL6+` Secure Element):** Pairs the `ESP32-S3` / `RP2350` MCU bridge with a tamper-resistant Secure Element to anchor a portable **Decentralized Identifier (DID)** without vendor lock-in.
2. **Seedless Passive NFC Signet Ring:** Replaces vulnerable 24-word paper seed phrases with a battery-free **13.56 MHz NFC wearable ring** housing an `EAL6+` Secure Element—requiring physical proximity (~4 cm) to unlock sensitive memory or authorize external agents.
3. **Tiered M-of-N Custody Topologies:** Supports **Solo + Cold Spare (1-of-2)** disaster recovery, **Household "Wedding Band" (1-of-2)** shared access with automatic inheritance, and **Crew/Team (M-of-N)** multi-sig tap quorums.
4. **Off-Chain Encrypted Storage + On-Chain Merkle Verification:** Keeps raw embeddings and conversation logs local while periodically anchoring Merkle state roots on a low-fee L2 ledger to detect and roll back host-side memory poisoning.
5. **Immutable Behavioral Guardrails ("Engineered Friction"):** Cryptographically hash-locks baseline personality boundaries and disagreement thresholds against silent corporate A/B tampering or pay-to-win sycophancy sliders.
6. **"Digital Traveler" Accountability & `ERC-4337` Escrow:** Implements aerospace-style cryptographic badge sign-offs (**Know Your Agent / KYA** human-sponsor delegation), tamper-evident black-box audit logs, and smart-contract escrow bonding.
7. **Anti-Steganography Schema Bottleneck:** Enforces a structured, human-auditable serialization gate at the MCU bridge, blocking direct external latent-state injection ("neuralese") and covert memory dead-drops.

---

## Seedless NFC Custody Topologies

```text
  1. SOLO + COLD SPARE (1-of-2)        2. HOUSEHOLD BAND (1-of-2)          3. CREW QUORUM (M-of-N)
  ┌───────────────────────────┐        ┌───────────────────────────┐        ┌───────────────────────────┐
  │  (O) Daily   (O) Safe     │        │  (O)+(O) Partner Rings    │        │  (O)   (O)   (O)  Rings   │
  │  • Zero paper seed words  │        │  • Shared household vault │        │  • Role-scoped daily ops  │
  │  • Diffie-Hellman clone   │        │  • Isolated private zones │        │  • 2-of-3 / 3-of-5 tap    │
  │  • Instant HW recovery    │        │  • Spousal inheritance    │        │    for guardrail/fund ops │
  └───────────────────────────┘        └───────────────────────────┘        └───────────────────────────┘
```

---

## "Digital Traveler" Accountability Pipeline

```text
  [1. NFC Ring Tap] ---> [2. Scoped Execution] ---> [3. Black-Box Flight Log] ---> [4. Clear Attribution]
   Human Sponsor signs    Agent / Robot runs via     Cross-signed against L2        Separates operator intent
   KYA Credential, cap    ERC-4337 escrow under      Merkle state roots to          from vendor model defect
   & TTL expiration       MCU schema bottleneck      verify guardrail integrity     or actuator failure
```

---

## Core Hardware Architecture (v1.1 + v1.2)

| Subsystem | Specification |
| :--- | :--- |
| **Chassis & Cooling** | Radial asterisk PCB topology surrounding a central helical-rifled thermal chimney |
| **Compute & Storage** | Dedicated smartphone-class SoC neural board paired with a high-endurance non-volatile flash array |
| **MCU Bridge & Security** | `ESP32-S3` / `RP2350` microcontroller bridge + `CC EAL6+` Secure Element (`ATECC608B` / `SE050` class) |
| **Wearable Auth Coil** | Integrated `13.56 MHz` NFC transceiver (`ST25R3916` / `PN532` class) in top cap / dock bezel for passive signet-ring handshake |
| **Redundancy & Keepalive** | Magnetic breakaway mirror hub with self-healing local RAID and CMOS keepalive |
| **Docking & Power** | `MIL-DTL-38999` bayonet breech-lock dock with dual-mode kinetic/flywheel UPS protection |

---

## Repository Structure

```text
universal-persona-core/
├── docs/
│   └── Universal_Persona_Core_v1.2.pdf   # Official v1.2 Engineering Design Brief
├── hardware/                             # Radial PCB schematics, chimney CAD, NFC coil placement
├── firmware/                             # MCU bridge & Secure Element DID handshake specs
├── LICENSE                               # CERN-OHL-P v2
└── README.md                             # Project overview & revision changelog
```

---

## Citation & Prior Art

If you build upon, fork, or reference this architecture, please preserve attribution under `CERN-OHL-P v2`:

> Mela, N. (`hackmod86`). (2026). *Universal Persona Core (UPC) — v1.2 Engineering Design Brief*. Zenodo. Concept DOI: `10.5281/zenodo.24911059`
