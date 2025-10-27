The Rockchip RK3568 is a Tier 2 experimental target.

The current reference board is the MYIR [MYD-LR3568](https://en.myir.cn/RK3568/148.html). ([\[alternative link\]](https://mou.sr/43ZolND))


<img width="1123" height="794" alt="MYD-LR3568 overview-top" src="https://github.com/user-attachments/assets/749cd368-11ac-4682-8e85-08b465ad3e15" />

<img width="1123" height="794" alt="MYD-LR3568 overview-bottom" src="https://github.com/user-attachments/assets/db7efe42-172e-426f-a89d-4fd0c6010f7e" />

## Requirements

Aside from the reference board, you will need:

* A microSD card (hereby called the "boot microSD")
* A M.2 NVMe (PCI Express) SSD

There is (currently) no integration with the on-board storage (eMMC) so a microSD card and standalone SSD are required to use RDK-B.

Only Ethernet routing functionality is supported at this time, however, WiFi and LTE cellular with third party modules may be supported in the future.

### Building a boot microSD

#### Method 1: Use modified `meta-rockchip` layer

This is the easiest method, but takes a lot longer as it builds a full Yocto image (which we only use part of)

```
$ mkdir rk3568-bringup
$ export TOPDIR=$(pwd)
$ git clone --branch myir-lr3568-bringup https://gitlab.traverse.com.au/rdk/meta-rockchip.git
$ git clone --branch=scarthgap https://git.yoctoproject.org/meta-arm
$ git clone --branch=scarthgap https://git.yoctoproject.org/poky

$ source poky/oe-init-build-env
$ bitbake-layers add-layer ${TOPDIR}/meta-arm/meta-arm-toolchain
$ bitbake-layers add-layer ${TOPDIR}/meta-arm/meta-arm
$ bitbake-layers add-layer ${TOPDIR}/meta-rockchip
$ sed -i 's/qemux86-64/myir-myd-lr3568/' conf/local.conf
$ bitbake core-image-base
```

Once the build is complete, write `/home/matt/rk3568/poky/build/tmp/deploy/images/myir-myd-lr3568/core-image-base-myir-myd-lr3568.rootfs.wic` to a microSD card using `dd` or similar.

**Important** After using `dd`, we need to fix the partition table on the microSD card so it reflects the true capacity of the card. If we don't, the Rockchip loader will fail.

The best way to do this is using the `parted` program. It will ask if you want to fix the partition table, answer yes.

```
$ parted /dev/sda
GNU Parted 3.6
Using /dev/sda
Welcome to GNU Parted! Type 'help' to view a list of commands.
(parted) p
Warning: Not all of the space available to /dev/sda appears to be used, you can
fix the GPT to use all of the space (an extra 62099072 blocks) or continue with
the current setting?
Fix/Ignore? f
Model: SanDisk SDDR-B531 (scsi)
Disk /dev/sda: 32.0GB
Sector size (logical/physical): 512B/512B
Partition Table: gpt
Disk Flags:

Number  Start   End     Size    File system  Name       Flags
 1      32.8kB  3670kB  3637kB               loader1
 2      3670kB  3932kB  262kB                v_storage
 3      3932kB  4129kB  197kB                reserved
 4      4129kB  4162kB  32.8kB               reserved1
 5      4162kB  4194kB  32.8kB               uboot_env
 6      4194kB  8389kB  4194kB               reserved2
 7      8389kB  12.6MB  4194kB               loader2
 8      12.6MB  16.8MB  4194kB               atf
 9      16.8MB  160MB   143MB   ext4         rootfsA    legacy_boot
```

#### Method 2: Compile and write u-boot manually

This is a faster method, but you need to be familiar with U-Boot and (cross-)compiler toolchains.

Rockchip boards need various other firmware components such as Trusted Firmware and a "TPL" to initialize the DRAM.

Follow the instructions in the [U-Boot Manual#Rockchip](https://docs.u-boot.org/en/latest/board/rockchip/rockchip.html#building).

```
$ git clone --branch=v2025-04 https://gitlab.traverse.com.au/rdk/u-boot-rk3568.git
$ cd u-boot-rk3568
$ export BL31=../trusted-firmware-a/build/rk3568/release/bl31/bl31.elf
$ export ROCKCHIP_TPL=../rkbin/bin/rk35/rk3568_ddr_1560MHz_v1.13.bin
$ make myir_myd_lr3568_defconfig
$ make CROSS_COMPILE="aarch64-linux-gnu-"
```

You can then transfer the U-Boot binary to the microSD card like so:

```
sudo dd if=u-boot-rockchip.bin of=/dev/sda seek=64
sync
```

## Usage and errata

* Due to a driver issue, the Ethernet ports are not correctly setup by the firmware from a "cold start"

To work around this issue, eject the microSD card and let the "factory" firmware boot.

Then insert the "boot microSD" and issue a restart command:
```
root@myd-lr3568x:/# /sbin/reboot
```

TIP: You can also use the "factory" reference software to write the RDK-B wic your NVMe SSD.

You only need to do this once per power-cycle, all future reboots will have working Ethernet.

You should see the boot sequence with a more recent U-Boot on screen:
```
U-Boot 2025.04 (Apr 07 2025 - 21:57:55 +0000)

Model: MYD-LR3568
SoC:   RK3568J
```
