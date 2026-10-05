# Conversion process for generic to Raspberry Pi capable images

**NOTE**: This process is already implemented when building for the `raspberrypi64-rdk-broadband` machine type.

Please see the [Raspberry Pi User Guide#Building](https://github.com/rdkcentral/meta-rdk-bsp-arm/wiki/Raspberry-Pi-user-guide#building)

This process is still useful if you only have a "generic" (armefi64-rdk-broadband) image or a non-RDK-B image
which doesn't incorporate the Raspberry Pi firmware files.

Some CI builds (e.g traverse.com.au) of this repository produce a `rpi-boot-files.tar.xz` archive which can
be directly extracted onto the SD card `/boot` partition (the last step of this document).

## Downloading and copying Raspberry Pi firmware

These instructions are only applicable to the Raspberry Pi 3 and 4 (including CM4 based boards).

Only **SERIAL** console is "officially" supported (pins 6,8,10 of the Raspberry Pi I/O header, 3.3V UART).

HDMI displays should work but are not routinely checked in development.

The Raspberry Pi 5/CM5 is not yet supported.

1. Clone the [Raspberry Pi firmware repository](https://github.com/raspberrypi/firmware):

```
git clone --depth=1 https://github.com/raspberrypi/firmware.git rpi-firmware
```

NOTE: The release downloads from this repository do not contain all the required files (device tree overlays).

You must clone the repository or "download ZIP" the current tree.

2. Use the following script to extract the required firmware files, and to write the device specific configuration:

```
#!/bin/sh

if [ ! -d "rpi-firmware" ]; then
        echo "Please run 'git clone --depth=1 https://github.com/raspberrypi/firmware rpi-firmware' first"
        exit 1
fi

mkdir -p output/

cp rpi-firmware/boot/bcm2711*.dtb output
cp rpi-firmware/boot/bcm2712*.dtb output
cp rpi-firmware/boot/bootcode.bin output
cp rpi-firmware/boot/fixup*.dat   output
cp rpi-firmware/boot/start*.elf    output
cp -r rpi-firmware/boot/overlays  output
cat <<'EOF' > output/config.txt
kernel=u-boot.bin
gpu_mem=32
enable_uart=1
arm_64bit=1
dtoverlay=smbios
dtoverlay=cma-default
uart_2ndstage=1

[pi4]
dtoverlay=uart0_console
dtoverlay=disable-bt
dtoverlay=disable-v3d


[cm4]
dtoverlay=dwc2,dr_mode=host
EOF
```

Place this script in the top level folder containing `rpi-firmware`, like so:

```
ls -la .
total 16
drwxr-xr-x 3 debian debian 4096 Apr 23 06:46 .
drwxr-xr-x 5 debian debian 4096 Apr 23 06:46 ..
-rwxr-xr-x 1 debian debian  610 Apr 23 06:46 extract.sh
drwxr-xr-x 7 debian debian 4096 Apr 23 06:45 rpi-firmware
```

The script will create an `output` folder with these contents:

```
debian@bookworm:~/rpi-fw$ ls -la output/
total 22744
drwxr-xr-x 3 debian debian    4096 Apr 23 06:47 .
drwxr-xr-x 4 debian debian    4096 Apr 23 06:47 ..
-rw-r--r-- 1 debian debian   56211 Apr 23 06:47 bcm2711-rpi-4-b.dtb
-rw-r--r-- 1 debian debian   56215 Apr 23 06:47 bcm2711-rpi-400.dtb
-rw-r--r-- 1 debian debian   39913 Apr 23 06:47 bcm2711-rpi-cm4-io.dtb
-rw-r--r-- 1 debian debian   56732 Apr 23 06:47 bcm2711-rpi-cm4.dtb
-rw-r--r-- 1 debian debian   53502 Apr 23 06:47 bcm2711-rpi-cm4s.dtb
-rw-r--r-- 1 debian debian   78227 Apr 23 06:47 bcm2712-d-rpi-5-b.dtb
-rw-r--r-- 1 debian debian   78231 Apr 23 06:47 bcm2712-rpi-5-b.dtb
-rw-r--r-- 1 debian debian   78187 Apr 23 06:47 bcm2712-rpi-500.dtb
-rw-r--r-- 1 debian debian   78945 Apr 23 06:47 bcm2712-rpi-cm5-cm4io.dtb
-rw-r--r-- 1 debian debian   79011 Apr 23 06:47 bcm2712-rpi-cm5-cm5io.dtb
-rw-r--r-- 1 debian debian   78986 Apr 23 06:47 bcm2712-rpi-cm5l-cm4io.dtb
-rw-r--r-- 1 debian debian   79052 Apr 23 06:47 bcm2712-rpi-cm5l-cm5io.dtb
-rw-r--r-- 1 debian debian   78235 Apr 23 06:47 bcm2712d0-rpi-5-b.dtb
-rw-r--r-- 1 debian debian   52476 Apr 23 06:47 bootcode.bin
-rw-r--r-- 1 debian debian     220 Apr 23 06:47 config.txt
-rw-r--r-- 1 debian debian    7326 Apr 23 06:47 fixup.dat
-rw-r--r-- 1 debian debian    5459 Apr 23 06:47 fixup4.dat
-rw-r--r-- 1 debian debian    3233 Apr 23 06:47 fixup4cd.dat
-rw-r--r-- 1 debian debian    8457 Apr 23 06:47 fixup4db.dat
-rw-r--r-- 1 debian debian    8457 Apr 23 06:47 fixup4x.dat
-rw-r--r-- 1 debian debian    3233 Apr 23 06:47 fixup_cd.dat
-rw-r--r-- 1 debian debian   10302 Apr 23 06:47 fixup_db.dat
-rw-r--r-- 1 debian debian   10298 Apr 23 06:47 fixup_x.dat
drwxr-xr-x 2 debian debian   20480 Apr 23 06:47 overlays
-rwxr-xr-x 1 debian debian 2988256 Apr 23 06:47 start.elf
-rw-r--r-- 1 debian debian 2264096 Apr 23 06:47 start4.elf
-rw-r--r-- 1 debian debian  814236 Apr 23 06:47 start4cd.elf
-rw-r--r-- 1 debian debian 3762472 Apr 23 06:47 start4db.elf
-rw-r--r-- 1 debian debian 3011656 Apr 23 06:47 start4x.elf
-rwxr-xr-x 1 debian debian  814236 Apr 23 06:47 start_cd.elf
-rwxr-xr-x 1 debian debian 4834408 Apr 23 06:47 start_db.elf
-rwxr-xr-x 1 debian debian 3735368 Apr 23 06:47 start_x.elf
```

3. Compile a U-Boot binary for rpi_arm64_defconfig

```
git clone --branch=v2025.04 https://source.denx.de/u-boot/u-boot
make CROSS_COMPILE=aarch64-gnu-linux- rpi_arm64_defconfig
make -j$(nproc)
```

4. Write the rdkb-generic-broadband-image to a sd card

5. Mount the /boot/ partition on the sdcard

6. Copy the contents of `output` (created in step 2 above) to the sd card /boot

7. Copy `u-boot.bin` to the sdcard /boot

The contents of the sdcard /boot partition should now look like this:
```
/mnt/usb$ ls
EFI                     bcm2712-rpi-500.dtb         fixup4.dat    start.elf
Image                   bcm2712-rpi-cm5-cm4io.dtb   fixup4cd.dat  start4.elf
bcm2711-rpi-4-b.dtb     bcm2712-rpi-cm5-cm5io.dtb   fixup4db.dat  start4cd.elf
bcm2711-rpi-400.dtb     bcm2712-rpi-cm5l-cm4io.dtb  fixup4x.dat   start4db.elf
bcm2711-rpi-cm4-io.dtb  bcm2712-rpi-cm5l-cm5io.dtb  fixup_cd.dat  start4x.elf
bcm2711-rpi-cm4.dtb     bcm2712d0-rpi-5-b.dtb       fixup_db.dat  start_cd.elf
bcm2711-rpi-cm4s.dtb    bootcode.bin                fixup_x.dat   start_db.elf
bcm2712-d-rpi-5-b.dtb   config.txt                  loader        start_x.elf
bcm2712-rpi-5-b.dtb     fixup.dat                   overlays      u-boot.bin
```
