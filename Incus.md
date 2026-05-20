[Incus](https://linuxcontainers.org/incus/) is a container and virtual machine manager which provides the ability to run containers and virtual machines on the same control and networking planes.

It is appealing to us (for RDK-B on Arm) to be able to run a RDK-B virtual machine alongside both "northbound" (ISP) and "southbound" (user devices) to form a complete test infrastructure.

## Requirements

* An Arm64 host machine with virtualization host (KVM) support
    * Note: Many Arm64 CPUs do not have nested virtualization support, so you must run Incus on a "bare-metal" arm64 host.
      
      For example: you will not be able to run a VM host inside a public cloud Arm64 instance, unless you rent a "bare metal" server (like AWS `i8g.metal-24xl`)

* Adequate RAM, CPU and storage to run RDK-B stack

* An install of a full featured Linux distribution such as Debian, Ubuntu, Fedora or openSUSE.

Please see the [Incus install instructions](https://linuxcontainers.org/incus/docs/main/installing/#installing) for how to install and configure Incus.

## Creating a network setup in Incus

Create two networks, one downstream of the router ("`router2client`"), and one upstream ("`bng2cpe`").

```
incus network create router2client --type=bridge ipv4.address=none ipv6.address=none
incus network create bng2cpe --type=bridge ipv4.address=none ipv6.address=none
```

For simple testing, you can create just router2client and use the Incus default bridge (`incusbr0`).

## Importing RDK-B image into Incus environment
### Using `incus-migrate`

`incus-migrate` is a command line interactive tool that can import various image formats into an Incus environment

See the [Incus manual](https://linuxcontainers.org/incus/docs/main/howto/import_machines_to_instances/)

Tips:
- Answer **no** to the question ```Does the VM support UEFI Secure Boot? [default=yes]```
- To use our own upstream network environment, change the instance network to `bng2cpe` (as we created above). 

We will add the LAN side interface after importing the image, so that it will be created as the 2nd Ethernet interface.

```
$ ./bin.linux.incus-migrate.aarch64
The local Incus server is the target [default=yes]:

What would you like to create?
1) Container
2) Virtual Machine
3) Virtual Machine (from .ova)
4) Custom Volume

Please enter the number of your choice: 2
Name of the new instance: rdkb-incus
Please provide the path or URL to a disk, partition, or qcow2/raw/vmdk image fil                                                                                                e: /home/debian/rdk-incus/rdk-generic-broadband-image-armefi64-rdk-broadband.wic                                                                                                  .qcow2
Does the VM support UEFI booting? [default=yes]:
Does the VM support UEFI Secure Boot? [default=yes]: no

Instance to be created:
  Name: rdkb-incus
  Project: default
  Type: virtual-machine
  Source: /home/debian/rdk-incus/rdk-generic-broadband-image-armefi64-rdk-broadband.wic.qcow2
  Source format: qcow2
  Config:
    security.secureboot: "false"

Additional overrides can be applied at this stage:
1) Begin the migration with the above configuration
2) Override profile list
3) Set additional configuration options
4) Change instance storage pool or volume size
5) Change instance network
6) Add additional disk
7) Change additional disk storage pool

Please pick one of the options above [default=1]: 3
Please specify config keys and values (key=value ...):

Instance to be created:
  Name: rdkb-incus
  Project: default
  Type: virtual-machine
  Source: /home/debian/rdk-incus/rdk-generic-broadband-image-armefi64-rdk-broadband.wic.qcow2
  Source format: qcow2
  Config:
    security.secureboot: "false"

Additional overrides can be applied at this stage:
1) Begin the migration with the above configuration
2) Override profile list
3) Set additional configuration options
4) Change instance storage pool or volume size
5) Change instance network
6) Add additional disk
7) Change additional disk storage pool

Please pick one of the options above [default=1]: 5
Please specify the network to use for the instance: bng2cpe

Instance to be created:
  Name: rdkb-incus
  Project: default
  Type: virtual-machine
  Source: /home/debian/rdk-incus/rdk-generic-broadband-image-armefi64-rdk-broadband.wic.qcow2
  Source format: qcow2
  Network name: bng2cpe
  Config:
    security.secureboot: "false"

Please pick one of the options above [default=1]:
Converting image "/home/debian/rdk-incus/rdk-generic-broadband-image-armefi64-rdk-broadband.wic.qcow2" to raw format before importing
Instance rdkb-incus successfully created
```

## incus-agent migration with RDK-B

Incus has a VM agent that uses the 9P protocol to enable exchange of information between the Incus host and VMs:
The Incus agent will be automatically installed when the RDK-B system detects it is running under Incus (see pull request X).

The agent will allow the current IP addresses of network interfaces to be visible in `incus list`:

```
$ incus list rdk-incus
+-----------+---------+-----------------------+------------------------------------------------+-----------------+-----------+
|   NAME    |  STATE  |         IPV4          |                      IPV6                      |      TYPE       | SNAPSHOTS |
+-----------+---------+-----------------------+------------------------------------------------+-----------------+-----------+
| rdk-incus | RUNNING | 192.168.245.1 (br403) | fd42:81b7:476b:777e:1266:6aff:fe91:7848 (eth6) | VIRTUAL-MACHINE | 0         |
|           |         | 192.168.106.1 (br106) |                                                |                 |           |
|           |         | 10.215.55.21 (eth6)   |                                                |                 |           |
|           |         | 10.0.0.1 (brlan0)     |                                                |                 |           |
+-----------+---------+-----------------------+------------------------------------------------+-----------------+-----------+
```


You can get a shell on the virtual RDK-B router like so:

```
$ incus exec rdk-incus -- bash
bash-3.2# cat /version.txt
imagename:rdk-generic-broadband-image-armefi64-rdk-broadband-20260502003926
BRANCH=rdk-next
YOCTO_VERSION=kirkstone
VERSION=6.1.05.02.26
SPIN=0
BUILD_TIME="2026-05-02 00:39:26"
JENKINS_JOB=Default
JENKINS_BUILD_NUMBER=0
Generated on Sat May 02  00:39:26 UTC 2026
```

## Incus based CI/CD testing

TODO

## Troubleshooting and debugging

### Adding an accessible serial tty
Due to limitations with QEMU on arm64, Incus is unable to provide an interactive console via `incus console` for Arm64 virtual machine instances.

If the Incus agent fails to start, or you do not reach that point in the boot process, you can add a second serial console to the virtual machine which can be accessed locally via telnet:

The virtual machine instance must be stopped before adding extra configuration options
```
incus config set rdkb-incus raw.qemu="-chardev socket,host=localhost,port=4444,server=on,telnet=on,wait=no,id=ttyS0 -device pci-serial,chardev=ttyS0"
incus start rdkb-incus
telnet localhost 4444
```

