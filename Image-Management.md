# Image management and upgrades on generic Arm

The generic Arm layer (meta-rdk-bsp-arm) uses btrfs as it's filesystem and leverages the snapshot capabilities of btrfs to manage image versions.

This approach is modelled on the [Snapper](https://documentation.suse.com/smart/systems-management/html/snapper-basic-concepts/index.html) system used by [microOS](https://microos.opensuse.org/) and similar systems (such as Fedora CoreOS).

**Advantages**:

1. Allows seamless rollback to previous image versions

2. Avoids manipulation of partition tables and writing raw images to disk (and the wear effects of doing so)

3. Can use btrfs native capabilities for read-only systems (no need to use techniques such as overlayfs etc.)

4. Integrates into Arm EFI and SystemReady boot flows. 

    The basic implementation will work on any Arm platform that implements the required firmware features. Deeper integration is possible with platforms that implement a more complete feature set.

**Implementation**:

***Subvolumes***

There are three subvolumes used on a running system:

* `/nvram`. This is (at the time of writing) a top level subvolume which is shared across all images
* `/rdklogs`. This is also a top level subvolume
* The system image itself (for example, `@image-1743555485`), and an explicit read-only version of it (`@image-1743555485-ro`)

A systemd unit (`btrfs-subvolume.service`) is responsible for mounting the `/nvram` and `/rdklogs` volumes on boot. It invokes `/lib/rdk/btrfs/nvram-subvol-init.sh`.

If the script detects that the btrfs partition is not filling the entire block device (such as the first copy from the raw image to a full size SSD), it will also do a disk resize first.

Here is an example of how the images appear:
```
root@armefi64-rdk-broadband:~# btrfs subvolume list /
ID 256 gen 9 top level 5 path srv
ID 257 gen 89 top level 5 path @nvram
ID 258 gen 13768 top level 5 path @rdklogs
ID 259 gen 155 top level 5 path @image-1743555485
ID 260 gen 84 top level 5 path @image-1743555485-ro
ID 263 gen 153 top level 5 path @image-1743557516
ID 264 gen 152 top level 5 path @image-1743557516-ro
```

***Boot***

Each installed image will have a systemd-boot entry under `/boot/loader/entries`:

```
root@armefi64-rdk-broadband:~# ls -l /boot/loader/entries/
total 28
-rwxr-xr-x 1 root root 195 Apr  2 00:58 boot-1743555485-rw.conf
-rwxr-xr-x 1 root root 192 Apr  2 00:58 boot-1743555485.conf
-rwxr-xr-x 1 root root 195 Apr  2 01:32 boot-1743557516-rw.conf
-rwxr-xr-x 1 root root 192 Apr  2 01:32 boot-1743557516.conf
-rwxr-xr-x 1 root root 195 Apr  4 05:20 boot-1743744044-rw.conf
-rwxr-xr-x 1 root root 192 Apr  4 05:20 boot-1743744044.conf
-rwxr-xr-x 1 root root 134 Apr  5  2011 boot.conf
```

On development systems, there will also create an explicit read-write (rw) entry.

Each loader entry contains a title for the image, the name of the kernel binary (which is stored separately in /boot) and the kernel command line:

```
root@armefi64-rdk-broadband:~# cat /boot/loader/entries/boot-1743555485.conf
title boot-1743555485
linux /Image-1743555485
options LABEL=Boot root=PARTUUID=799b2dd6-06fc-43a8-91f8-2ad47410bdef rootwait rootfstype=btrfs rootflags=subvolid=260 net.ifnames=0 nvramvol=261
```

The key parameters for the snapshot images implementation are `rootflags=subvolid=XXX` and `nvramvol`.

The `subvolid` parameter will tell the kernel to mount the specified subvolume as the root partition, and `nvramvol` will point to the version of `/nvram` for that particular image.

***Installation of new images***

The `efi-image-manager` utility handles the installation of new firmware images.

It ingests a `.tar.gz` file (other types may be implemented in the future), creates a new subvolume and extracts the contents of the tar archive to that volume, as well as copying the included kernel to the /boot partition. Finally, it creates a bootloader entry for the new image version (see above) and configures the new version as the default image.


```
root@rdkb-arm:/tmp# efi-image-manager import rdk-generic-broadband-image-armefi64-rdk-broadband.tar.gz
CliArgs { cmd: Import { image: "rdk-generic-broadband-image-armefi64-rdk-broadband.tar.gz" } }
Image path: (rdk-generic-broadband-image-armefi64-rdk-broadband.tar.gz)
Extract status: exit status: 0
imagename:rdkb-generic-broadband-image_rdkb-2025q1-kirkstone_20250829024447
BRANCH=rdkb-2025q1-kirkstone
YOCTO_VERSION=kirkstone
VERSION=rdkb-2025q1-kirkstone.08.29.25
SPIN=0
BUILD_TIME="2025-08-29 02:44:47"
JENKINS_JOB=Default
JENKINS_BUILD_NUMBER=0
Generated on Fri Aug 29  02:44:47 UTC 2025

RootFsImageInfo { image_name: "rdkb-generic-broadband-image_rdkb-2025q1-kirkstone_20250829024447", version: "rdkb-2025q1-kirkstone.08.29.25", build_time: "\"2025-08-29 02:44:47\"" }
Image timestamp: 20250829024447
Full extract status: exit status: 0
Remounting /boot as read-write
"/volumes/toplevel/@root_20250829024447/boot/Image"
/nvram already a subvolume, creating a snapshot
Need to create: /boot/loader/entries/rdkb-generic-broadband-image_rdkb-2025q1-kirkstone_20250829024447.conf
Mounting boot as read-only again
```

The kernel and other image info for each image is stored in `/boot/rdkb`.

The image metadata is used to implement operations such as deletion of the image and it's related snapshots when it's been obsoleted.

```
root@rdkb-arm:/tmp# ls -la /boot/rdkb/
total 32
drwxr-xr-x 5 root root  4096 Aug 29 05:01 .
drwxr-xr-x 6 root root 16384 Jan  1  1970 ..
drwxr-xr-x 2 root root  4096 Apr 28  2022 rdkb-generic-broadband-image_rdkb-2025q1-kirkstone_20250829011801
drwxr-xr-x 2 root root  4096 Aug 29 02:19 rdkb-generic-broadband-image_rdkb-2025q1-kirkstone_20250829022008
drwxr-xr-x 2 root root  4096 Aug 29 05:01 rdkb-generic-broadband-image_rdkb-2025q1-kirkstone_20250829024447

root@rdkb-arm:/tmp# cat /boot/rdkb/rdkb-generic-broadband-image_rdkb-2025q1-kirkstone_20250829024447/image.json
{
  "image_name": "rdkb-generic-broadband-image_rdkb-2025q1-kirkstone_20250829024447",
  "root_volume_id": 266,
  "nvram_volume_id": 267,
  "read_write_volume_id": 265,
  "cmdline_extra": null
}
```

***Example of bootloader menu***

<img width="661" height="418" alt="451742490-684be728-609c-4a00-ac3c-80cbdd63ccca" src="https://github.com/user-attachments/assets/8eea905d-f8fa-4a65-807b-5207ab33ac25" />

In the future, it is intended that the menu functions in systemd-boot can be bypassed using EFI variables.

Advanced use cases such as "rolling back" after failed upgrades could also be supported.

