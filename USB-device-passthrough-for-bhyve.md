## General
The USB device passthrough feature implementation can be found in [freebsd-src](https://github.com/FreeBSD-UPB/freebsd-src) repo, the bhyve_usb_passthrough branch:
```
git clone https://github.com/FreeBSD-UPB/freebsd-src.git
cd freebsd-src
git checkout projects/bhyve_usb_passthrough
```
In order to build the entire project, follow the steps:
```
make cleanworld
make buildworld
make buildkernel
make installkernel
shutdown now
make installworld
```
If you want to build only the world, without a clean up:
```
make buildworld -DNO_CLEAN -j4
make installworld
reboot
```
The implementation of the USB device passthrough mechanism is mainly located in bhyve directory:
```
cd freebsd-src/usr.sbin/bhyve/
```
When changing only the content of the usr.sbin/bhyve/ directory, you should only build this component:
```
make clean
make -j4
make install
```

## Starting a virtual machine in bhyve with USB passthrough
Details about attaching a USB device to a virtual machine and booting the guest over bhyve can be found [here](https://github.com/FreeBSD-UPB/freebsd-src/wiki/Working-with-virtual-machines-in-bhyve-for-USB-passthrough).


## Implementation details

As previously stated, the implementation of the feature is located in bhyve directory. The file [pci_xhci.c](https://github.com/FreeBSD-UPB/freebsd-src/blob/projects/bhyve_usb_passthrough/usr.sbin/bhyve/pci_xhci.c) contains the main changes for shaping the USB device passthrough functionality. It uses the USB Port Mapper located in [usb_pmapper.c](https://github.com/FreeBSD-UPB/freebsd-src/blob/projects/bhyve_usb_passthrough/usr.sbin/bhyve/usb_pmapper.c) to map the USB device to the ports of the virtual machine. The USB Port Mapper uses the API from the _libusb_ library to directly interface with the USB device.

The source code for the _libusb_ library can be found at path [freebsd-src](https://github.com/FreeBSD-UPB/freebsd-src/tree/projects/bhyve_usb_passthrough)/[lib](https://github.com/FreeBSD-UPB/freebsd-src/tree/projects/bhyve_usb_passthrough/lib)/libusb/. When changing this component (for adding prints, for example), we should build the world:
```
make buildworld -DNO_CLEAN -j4
make installworld
reboot
```

The USB device passthrough implementation can be split in several components having different tasks:
1. Parsing and recognizing the attached USB device
  * When attaching a device to a slot of the virtual machine (`-s 30,xhci,bus=1,devaddr=2`), as described in the previous section, the slot option is parsed in the pci_xhci component (see [here](https://github.com/FreeBSD-UPB/freebsd-src/blob/projects/bhyve_usb_passthrough/usr.sbin/bhyve/pci_xhci.c#L3764)) in order to confirm that the specified bus and device address numbers belong to the current virtual machine.
2. Discovery and initialization (enumeration process)
3. Attachment to the VM and utilization


