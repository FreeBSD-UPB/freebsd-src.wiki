# Welcome to the FreeBSD-UPB wiki page!

## Ongoing projects in the FreeBSD-UPB organization

### [`bhyve on ARM`](https://github.com/FreeBSD-UPB/freebsd-src/tree/projects/bhyvearm64)
This project implements the entire bhyve hypervisor for devices with ARMv8 processors.
It is able to start FreeBSD and Linux guests (follow the `Run bhyve on EspressoBin`[3] wiki page and
the review's description[4]). Some of the key features are VirtIO (block, device, network and console),
bootrom (start a guest using a custom bootloader, instead of `bhyveload`) and the UART serial between
the host and the guest.

As a side note, this implementation works for the ARM devices with the third version of the
Generic Interrupt Controller (GICv3).

The utils repository[1] is a collection of files and scripts, used for compiling the host and the guest.
At [3] you can find a demo on how the scripts are used.

Some useful links:
1. [`utils repository`](https://github.com/FreeBSD-UPB/bhyvearm64-utils)
2. [`custon U-boot`](https://github.com/FreeBSD-UPB/u-boot)
3. [`Run bhyve on EspressoBin`](https://github.com/FreeBSD-UPB/freebsd-src/wiki/Run-bhyve-on-EspressoBin)
4. [`Phabricator review`](https://reviews.freebsd.org/D26976)

###  Save/restore for multiple same-type devices for bhyve
<TODO - add description and links>

### JSON File format for the save/restore functionality in bhyve
<TODO - add description and links>

### CAPSICUM integration for the save/restore functionality in bhyve
<TODO - add description and links>

### Checkpoint functionality for bhyve using ZFS snapshots
<TODO - add description and links>

### Checkpoint functionality for bhyve using `libvdsk`
<TODO - add description and links>

### [`libvdsk`](https://github.com/FreeBSD-UPB/libvdsk)
Library for working with various virtual disk formats. To be used by bhyve to support other popular formats such as QCOW2, VMDK or VDI instead of only raw files.

### Warm migration for bhyve
<TODO - add description and links>

### Live migration for bhyve
<TODO - add description and links>

### AMD support for the save/restore functionality
<TODO - add description and links>

### USB-passthrough for bhyve
<TODO - add description and links>

### FreeBSD as a compute node in OpenStack
<TODO - add description and links>


## Interesting links
You may find interesting the following links:
* [Save and Restore for a virtual machine in bhyve procedure](https://github.com/FreeBSD-UPB/freebsd-src/wiki/Save-and-Restore-a-virtual-machine-using-bhyve)
* [Migrate a virtual machine using bhyve](https://github.com/FreeBSD-UPB/freebsd-src/wiki/Virtual-Machine-Migration-using-bhyve)
* [Running a FreeBSD guest under bhyve on ARM systems](https://github.com/FreeBSD-UPB/freebsd-src/wiki/Running-a-FreeBSD-guest-under-bhyve-on-ARM-systems)
* [Using bhyve checkpoint based on libzfs](https://github.com/FreeBSD-UPB/freebsd-src/wiki/Checkpoint-for-bhyve-using-zfs-snapshots-and-clones)

**NOTE**: The projects are under development and may not be completed.


