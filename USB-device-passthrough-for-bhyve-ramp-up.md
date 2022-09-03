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

The USB device passthrough implementation can be split in several components having different tasks:
1. Parsing and recognizing the attached USB device
2. Discovery and initialization (enumeration process)
3. Attachment to the VM and utilization


