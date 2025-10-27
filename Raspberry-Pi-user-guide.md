# Raspberry Pi user guide for meta-rdk-bsp-arm

## Requirements

The meta-layer currently supports 64-bit Raspberry Pi models: Raspberry Pi 3 and 4, as well as boards based around the Compute Module 4 (CM4).

Raspberry Pi 5 support is planned once upstream issues around the ["RP1" southbridge chipset](https://lore.kernel.org/all/cover.1742418429.git.andrea.porta@suse.com) are solved.

A microSD card is required as the boot media, however, you can configure the boot firmware to load the operating system image from a different media type (e.g USB drive).

The Raspberry Pi single board computers only have one Ethernet interface, which will be configured as the WAN side interface. You will need to use a USB network device to access the "LAN" side interface.

Some CM4 based boards have another Ethernet interface attached via PCIe or USB, these are supported for RDK-B usage.

The Broadcom WiFi and BT chipset included on some Raspberry Pi boards is currently not supported.

It is recommended to use a serial console connection to access the Linux system console, using Raspberry Pi I/O header pins 6 (GND), 8 (TXD) and 10 (RXD). While HDMI output drivers are enabled in the `meta-rdk-bsp-arm` configuration, they are not routinely tested.

See these external articles for guidance:

* [Raspberry Pi 3 and 4](https://www.jeffgeerling.com/blog/2021/attaching-raspberry-pis-serial-console-uart-debugging)
* [Pinouts.xyz UART page](https://pinout.xyz/pinout/uart)

Raspberry Pi Ltd. sells an official ["Raspberry Pi Debug Probe"](https://www.raspberrypi.com/products/debug-probe/) which provides a USB-UART adapter which supports the new system UART connector on the Raspberry Pi 5, plus a breakout cable for the old 6-8-10 pinout. This will be required for usage the Pi5 and later.

## How to use

### Building

You can setup the meta-rdk-bsp-arm tree to build either:

* Generic (QEMU + other H/W without firmware) + Raspberry Pi sdcard image
* Raspberry Pi sdcard image only

See ["Building platform firmware for different hardware types"](https://github.com/rdkcentral/meta-rdk-bsp-arm?tab=readme-ov-file#building-platform-firmware-for-different-hardware-types) in the repository README.

To implement the first option, you will need to use the Bitbake multiconfig feature as described in [Configuring multiconfig for multiple target builds](https://github.com/rdkcentral/meta-rdk-bsp-arm?tab=readme-ov-file#configuring-multiconfig-for-multiple-target-builds):

```
MACHINE="all" source meta-rdk-bsp-arm/setup-environment
bitbake mc:generic:rdk-generic-broadband-image && \
    bitbake mc:raspberrypi:rdk-generic-broadband-image
```

The second option can be used by simply specifying `MACHINE="raspberrypi64-rdk-broadband"` to `setup-environment`:

```
MACHINE="raspberrypi64-rdk-broadband" source meta-rdk-bsp-arm/setup-environment
```

Please note, if you build for the Raspberry Pi machine only, you will not be able to use some features like `runqemu` invocation from the host.

### Initial setup

The easiest method to get RDK-B running is to write a "raspberrypi64" image to a microSD card, using `dd` or a similar tool.

```
dd if=rdk-generic-broadband-image-raspberrypi64-rdk-broadband.wic of=/dev/sda
```

You can also [manually install](https://github.com/rdkcentral/meta-rdk-bsp-arm/wiki/Booting-generic-Arm-image-on-Raspberry-Pi) the Raspberry Pi firmware files into the generic image to make it directly bootable on a Raspberry Pi.

**Handy hint**: If you have already built a `raspberrypi64-rdk-broadband` image once, you can save a copy of the `rpi-boot-files` and `u-boot.bin` in the images deployment directory to use for the conversion process above.

### Upgrades and OS image management

Once you have RDK-B running on your Raspberry Pi, you can upgrade using "generic" system rootfs (`.tar.gz`) file.

```
/lib/rdk/btrfs/btrfs-install-firmware.sh /tmp/rdk-generic-broadband-image-armefi64-rdk-broadband.tar.gz
```
