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

It provides a common middle-ware and service orchestration layer for customer premises equipment, enabling operators to manage, integrate, and evolve platform services consistently across device families.

RDK provides a common software platform for:

- RDK-B broadband gateways
- RDK-V video platforms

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

## HW/FW – OS Integration Contract 

### Firmware and Hardware Responsibilities

The firmware shall provide a standard firmware-to-operating-system contract aligned with Arm SystemReady, including the required EBBR-based UEFI boot behavior.

The firmware is responsible for:

* Implementing the EBBR-required subset of UEFI, including:

  * Boot Services
  * Runtime Services
  * Required UEFI protocols
  * Standard boot manager behavior
* Exposing the hardware description through a valid Device Tree Blob (DTB) passed via the UEFI Configuration Table.
* Providing the UEFI memory map and the standard boot environment required to launch EFI applications.
* Following the standard boot sequence:

```
Firmware
    ↓
EFI Bootloader / UKI
    ↓
Linux Kernel
    ↓
ExitBootServices()
    ↓
Linux uses the Device Tree provided by firmware
```

---

### Operating System Expectations

The operating system relies only on standard firmware interfaces.

The OS expects that:

* The bootloader can be started through standard UEFI boot entries (`BootOrder`, `BootNext`, EFI executable paths).
* The kernel discovers:

  * CPUs
  * Memory
  * Interrupt controllers
  * Timers
  * Buses
  * Board peripherals

  from the Device Tree supplied by firmware.

As a consequence:

* The operating system image does **not** require board-specific boot paths.
* The same RDK-B image can execute on multiple ArmSystemReady platforms, provided the required kernel drivers and Device Tree bindings are available.

---

# Proposed Boot Chain

```
ROM / SoC Boot Code
        ↓
Board Firmware / U-Boot
        ↓
systemd-boot
        ↓
Linux Kernel + initramfs + Device Tree (or UKI)
        ↓
Linux Userspace
```

### Design Principle

* U-Boot performs board initialization and provides firmware services.
* `systemd-boot` selects the boot entry.
* A single portable RDK-B image can boot on multiple supported platforms.

---

# meta-rdk-bsp-arm

Repository:

https://github.com/rdkcentral/meta-rdk-bsp-arm

## Purpose

`meta-rdk-bsp-arm` is the RDK-B reference BSP meta-layer used to build portable SystemReady/UEFI-based operating system images while integrating the board firmware required by supported platforms. It is not a universal vendor BSP that fully enables and supports every Arm platform.

### Current Strategy

* Self-contained implementation
* Not currently layered on top of `meta-arm`
* Provides greater implementation flexibility
* Reduces dependency-alignment effort

### Long-term Layering Strategy

The long-term goal is to align `meta-rdk-bsp-arm` with the upstream Arm SystemReady Yocto ecosystem.

Where possible, `meta-rdk-bsp-arm` should build on top of the Arm-provided Yocto support, especially:

- `meta-arm`
- `generic-arm64` / `genericarm64`
- SystemReady-related support available in the `meta-arm` repository

In this model, `meta-rdk-bsp-arm` focuses on the RDK-B-specific integration, while the upstream Arm layers provide the generic Arm64 and SystemReady foundation.

### Scope

This project is:

* A reference integration layer for portable RDK-B images.

It is **not**:

* A universal vendor BSP supporting every Arm platform.

...
# Current Platform Support

## Supported Platforms

When a machine is supported:

* `meta-rdk-bsp-arm` provides the machine configuration.
* Required board firmware is integrated.
* Platform-specific firmware components are built when needed.

If the platform already provides a SystemReady-compatible UEFI firmware (for example EDK II under QEMU), the BSP only generates the EFI bootable operating system artifacts.

## Unsupported but SystemReady-Compliant Platforms

A compliant platform may still boot the portable RDK-B image.

To support it, the user must:

1. Obtain the vendor firmware.
2. Add a machine configuration.
3. Integrate the platform into `meta-rdk-bsp-arm`.

---

# Build Deliverables

## Generic Build Artifacts

* EFI bootable RDK-B root filesystem
* Firmware image (platform dependent)

Example:

```
rdk-generic-broadband-image-armefi64-rdk-broadband.wic.qcow2

u-boot-armefi64-rdk-broadband.bin
```

## Upgrade Package

```
rdk-generic-broadband-image-armefi64-rdk-broadband.tar.gz
```

---
# Requirements from SoC Vendors

## Required Deliverables

### Firmware

- SystemReady / EBBR compliant firmware
- UEFI firmware image
- Trusted Firmware-A (TF-A)
- U-Boot (or equivalent bootloader)
- Secure Boot support (when available)

### Hardware Description

- Device Tree source files (`.dts`)
- Device Tree include files (`.dtsi`)
- Compiled Device Tree Blobs (`.dtb`)
- Device Tree bindings
- Documentation of supported board variants

### Linux Enablement

- Supported upstream Linux kernel version
- Kernel configuration fragments
- Required platform patches
- Vendor drivers
- Peripheral firmware, including:
  - Wi-Fi
  - Bluetooth
  - GPU
  - DSP
  - NPU
  - Ethernet PHY

### Board Assets

- Flashing tools
- Firmware update packages
- Recovery procedures
- Storage layout documentation

---

## Documentation

### Boot Architecture

- Boot chain description from Boot ROM to the operating system
- Description of all firmware components (TF-A, U-Boot, EDK II, OP-TEE, etc.)
- Firmware storage locations
- Firmware update process
- Boot architecture diagrams (recommended)

### UEFI Boot Behavior

- BootOrder implementation
- BootNext support
- Fallback boot behavior
- EFI boot entries
- Supported boot devices
- Known platform-specific limitations

### Arm SystemReady Compliance

- SystemReady compliance level
- EBBR capabilities
- BBSR capabilities
- Compliance evidence or certification reports
- Known deviations or limitations

### Device Tree and Linux Support

- Supported Device Tree files
- Supported board variants
- Required kernel version
- Required kernel configuration
- Upstream driver status
- Known missing functionality

### Security

- Secure Boot key provisioning process
- Signing requirements for operating system images
- Signing requirements for firmware images
- Rollback protection model
- Firmware update authentication model
- Recovery model

### Integration Guidance

- How to boot a generic EFI/SystemReady operating system
- How to integrate the platform with Yocto
- Guidance for other Linux distributions
- Required proprietary firmware blobs or packages
- Reference board setup
- Flashing procedures
- Recovery procedures
- Troubleshooting guide
# Collaboration model

## SoC Vendor proposed ownership

* Deliver a SystemReady Device Tree compliant firmware stack.
* Perform hardware bring-up.
* Maintain UEFI / EBBR firmware.
* Enable Secure Boot where supported.
* Deliver validated Device Trees.
* Maintain platform-specific drivers and firmware.

## RDK Management proposed ownership

* Maintain the reusable Yocto integration.
* Provide machine configurations.
* Maintain the common Linux kernel baseline.
* Build EFI bootable RDK-B images.
* Maintain a common upgrade strategy.
* Provide validation and lifecycle management across supported platforms.

## Arm current ownership

- Define and maintain the Arm SystemReady specifications.
- Define the EBBR and BBSR compliance requirements.
- Maintain the Base System Architecture (BSA) specifications.
- Provide reference firmware implementations and tooling where applicable.
- Define and evolve the firmware-to-operating-system contract.
- Operate the SystemReady compliance and certification program.

## Arm proposed contribution

- Provide guidance on the recommended use of `meta-arm`, `generic-arm64`, and SystemReady-related Yocto support.
- Help us to identify gaps between the upstream Arm Yocto ecosystem and broadband gateway requirements.
- Review the `meta-rdk-bsp-arm` layering strategy and suggest alignment points with upstream Arm layers.
- Support technical sync-ups to discuss missing functionality, integration blockers, and possible upstream improvements.
- Advise on SystemReady, EBBR, BBSR, and firmware-to-OS contract interpretation.
- Help define what should remain RDK-specific and what could be contributed or aligned upstream.
- Provide feedback on how `meta-arm` could better support broadband-oriented use cases.
---

# Final Goal

## RDK Management

* Define the Yocto release.
* Define the Linux kernel baseline.
* Maintain kernel configuration.
* Integrate common upstream fixes.
* Maintain RDK-B integration.

## SoC Vendors

* Upstream or port SoC drivers.
* Provide Device Tree bindings.
* Deliver compatible DTBs.
* Supply unavoidable vendor patches.
* Validate the platform against the agreed kernel baseline.

## Arm

- Provide guidance on the recommended use of `meta-arm`, `generic-arm64`, and SystemReady-related Yocto support.
- Help identify gaps between the upstream Arm Yocto ecosystem and broadband gateway requirements.
- Clarify SystemReady, EBBR, and BBSR expectations for broadband-oriented platforms.
- Support alignment between `meta-rdk-bsp-arm` and the upstream ArmSystemReady ecosystem.
- Advise on what should remain RDK-specific and what could be aligned or contributed upstream.
- Provide feedback on platform compliance evidence, known deviations, and integration limitations.
---

# Objective

Provide a portable, reusable, and maintainable RDK-B platform where responsibilities between RDK Management and SoC vendors are clearly separated through the Arm SystemReady firmware-to-operating-system contract.