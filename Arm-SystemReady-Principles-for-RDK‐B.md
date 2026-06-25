# Arm SystemReady Principles for RDK-B

> Strategy for reference platform onboarding using Arm SystemReady.

**Author:** Jose Diaz Martinez  
**Role:** Lead Architect, RDK Management

---

# Table of Contents

- [Overview](#overview)
- [Portability Challenge](#portability-challenge)
- [Arm SystemReady Building Blocks](#arm-systemready-building-blocks)
- [Key Principles](#key-principles)
- [Benefits for RDK-B](#benefits-for-rdk-b)
- [Firmware–OS Contract](#firmware-os-contract)
- [Boot Flow](#boot-flow)
- [meta-rdk-bsp-arm](#meta-rdk-bsp-arm)
- [Supported Platforms](#supported-platforms)
- [Build Deliverables](#build-deliverables)
- [Requirements from SoC Vendors](#requirements-from-soc-vendors)
- [Responsibilities](#responsibilities)
- [Final Goal](#final-goal)

---

# Overview

## What is RDK?

RDK is an open-source software platform used by major service providers including Comcast, Charter, Vodafone, and Deutsche Telekom.

It provides a common software platform for:

- RDK-B Broadband gateways
- RDK-V Video platforms

running on millions of deployed devices.

## RDK Management goals

RDK Management focuses on:

- Platform technical evolution
- Portability
- Lifecycle management
- Hardware reference platforms
- Reduction of SoC integration friction

---

# Portability Challenge

Every Arm SoC differs in several areas:

- Boot chain : ROM, TF-A, U-Boot, proprietary loaders.
- Different hardware-description models: board-specific Device Trees, kernel patches and vendor SDK configurations.
- Different firmware packaging, storage layouts, flashing tools, and update mechanisms.
- Different levels of upstream driver support and proprietary dependencies.

As a consequence every new SoC requires custom work across:

- firmware
- bootloader
- kernel
- device tree
- image layout
- upgrade flow

**Arm SystemReady provides a common firmware-to-OS contract that greatly reduces platform-specific adaptation.**

---

# Arm SystemReady Building Blocks

| Component | Purpose |
|-----------|---------|
| BSA | Defines the minimum Arm hardware baseline |
| Devicetree | Standard hardware description |
| BBSR | Secure Boot and authenticated firmware updates |
| EBBR | UEFI firmware-to-OS contract |
| Common Boot Flow | Common OS boot sequence |

---

# Key Principles in a nutshell

- Standardize firmware-to-OS handoff
- Integrated security
- Avoid proprietary boot methods
- Simplify boot flow
- Improve portability

---

# Benefits for RDK-B

- Silicon portability — Encourages SoC vendors to meet a common Arm hardware baseline, reducing platform-specific assumptions in RDK-B. 
- Firmware–OS interoperability — Defines a consistent firmware-to-OS interface through EBBR/UEFI, so RDK-B can boot without a custom boot flow for every SoC
- Security consistency — Provides an industry-standard model for Secure Boot and authenticated firmware updates through BBSR, rather than relying on unverified proprietary vendor or ODM mechanisms. 
- Standard OS update and rollback flow — Enables the OS to request the next boot target through standard UEFI boot variables and boot-management mechanisms, supporting A/B updates, recovery, and rollback.
- Trusted firmware updates — Enables authenticated board-firmware updates using standard UEFI Capsule Update services, where the platform supports the SystemReady Security Extension.
- Portable RDK-B OS image — Uses firmware-provided Device Tree hardware descriptions, allowing one RDK-B image to support multiple compliant platforms without embedding board-specific hardware configuration in the OS image.

...
