# Hardware Support Table

### Notes

* RDK-B is configured to use the serial console as the main system console, most HDMI and LCD screen drivers are disabled in the kernel configuration.
   * Therefore, you will need a USB-serial adapter/cable for boards which do not provide console access directly
* Boards that only have 1xEthernet port (like the Raspberry Pi) require a USB Ethernet adapter for the "LAN" side interface. (The built-in Ethernet will be configured for WAN usage).

    These are not intended as production-quality targets, and are generally used for kernel and firmware level testing only
* Some SOM (System on Module) boards have "client" or "IoT"-type WiFi/BT modules, in most instances these chipsets/modules not supported. 

    Only full "AP" solutions like the MT7915/6 series are supported for WiFi.


### Support levels

_This is simply an estimation of how much testing and development activity the platform is exposed to, it does not constitute a formal SLA or endorsement._

* Tier 1: Built and tested often
* Tier 2: Built and tested occasionally (e.g regression testing kernel changes)
* Tier 3: Only tested once in a while (reasons include: limited access to hardware, only 3rd party reports etc.)

### Firmware Source

* Meta-layer: `meta-rdk-bsp-arm` has a machine type for this machine and can generate board-level firmware for it
* External: You need to obtain and install the SystemReady/EFI-compatible firmware from elsewhere (usually the vendor) first
* Platform: This platform has a SystemReady/EFI-compatible firmware built in (e.g virtualization programs using EDK-II), and we do not see the need to provide any customization for it

When there is an asterisk `*` marked in this column, it is planned to integrate firmware generation into `meta-rdk-bsp-arm` in the near future.

## By SoC Vendor

### NXP

| Name and Image | SoC | Ethernet | WiFi | 4G/5G | Firmware Source | Support Level |
| ---------------|-----|----------|------|-------|-----------------|---------------|
| [Traverse Technologies Ten64](https://www.traverse.com.au/hardware/ten64) | [Layerscape LS1088A](https://www.nxp.com/products/LS1088A) | 8x1G + 2xSFP+ | Yes, with MT7915/6 | Yes, with RM5XX module | Platform*| Tier 1 |
| Ten64 (RDK development variant) | [Layerscape LS1088A](https://www.nxp.com/products/LS1088A) | 4x1G + 2xSFP+| Yes (MT7916) | Yes (RM520N-GL) | External* | Tier 1 |

### Raspberry Pi (including CM4/5 based boards)

| Name and Image | SoC | Ethernet | WiFi | 4G/5G |  Firmware Source |Support Level |
| ---------------|-----|----------|------|-------|------------------|---------------|
| [52Pi Router Board + CM4](https://52pi.com/products/52pi-raspberry-pi-compute-module-4-cm4-router-board) | BCM2711 | 2x1G | No | Not supported | meta-layer | Tier 2|
| Raspberry Pi 4 | BCM2711 | 1x1G* | Not supported | Not supported | meta-layer | Tier 3 |

### Rockchip
| Name and Image | SoC | Ethernet | WiFi | 4G/5G | Firmware source | Support Level | Application Note |
| ---------------|-----|----------|------|-------|-----------------|---------------|------------------|
| [MYIR MYD-LR3568](https://en.myir.cn/RK3568/148.html) | [RK3568](https://www.rock-chips.com/a/en/products/RK35_Series/2021/0113/1276.html) | 2x1G | None | TBD | External* | Tier 3 | [RK3568 User Guide](https://github.com/rdkcentral/meta-rdk-bsp-arm/wiki/RK3568-User-Guide) |


### Virtual Machines

| Name and Image | SoC | Ethernet | WiFi | 4G/5G | Firmware Source |Support Level | Application Note |
| ---------------|-----|----------|------|-------|-----------------|--------------|------------------|
| qemu-system-aarch64 + U-Boot<br/> | Virtual | 3x1G | No | No | Meta-layer | Tier 1| [See "Direct QEMU Invocation" in meta layer README](https://github.com/rdkcentral/meta-rdk-bsp-arm?tab=readme-ov-file#method-2-direct-qemu-invocation) |
| [Incus](https://linuxcontainers.org/incus/) (Virtual Machine Mode) | Virtual | 2x1G | No | No | Meta-layer | Tier-1 | Incus Agent will be automatically installed when run as a guest, to allow introspection of RDK-B VMs from the host |
| [UTM](https://mac.getutm.app/)<br/>_macOS only_ | Apple M-series | Up to 3x1G | No | No | Platform | Tier 2| [utm-vm.md](https://github.com/rdkcentral/meta-rdk-bsp-arm/blob/develop/doc/virtualization/utm-vm.md) |
| GNS3 | Virtual | Up to 3x1G | No | No | Meta-layer | Tier 2 | [gns3.md](https://github.com/rdkcentral/meta-rdk-bsp-arm/blob/develop/doc/virtualization/gns3.md) |
| virt-manager | Virtual | Up to 3x1G | No | No | Platform | Tier 2 | * [Command line/virsh](https://github.com/rdkcentral/meta-rdk-bsp-arm/blob/develop/doc/virtualization/virt-manager.md)<br/>* [GUI](https://github.com/rdkcentral/meta-rdk-bsp-arm/blob/develop/doc/virtualization/virt-manager-gui-setup.pdf) |

## Working USB Ethernet adaptors

| Brand | Model | Chipset / Driver |
|-------|-------|------------------|
|U-GREEN|[FBA_20256](https://eu.ugreen.com/products/ugreen-usb-to-ethernet-adapter-usb-3-0-to-rj45-1gbps-lan-network-adapter-gigabit-ethernet-adaptor-plug-and-play-for-macbook-pro-2022-2021-2020-2019-pixelbook-switch-chromebook-tv-box-steam-deck)<br/> _USB3.0-A to Ethernet (Black)_ | CDC-NCM (ASIX Chipset) |
