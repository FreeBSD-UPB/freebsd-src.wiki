In order to create a virtual machine on the FreeBSD host using the bhyve hypervisor, firstly you need to create a guest.img file using the following command:
```
truncate -s 16G guest.img
```
Then, you need to download the iso file with the desired guest OS (FreeBSD or Linux) and to rename it into `disk.iso`.

To create the virtual machine, use the _create_vm.sh_ script in order to install the guest OS in <guest.img> virtual file system.

_create_vm.sh_

```
#!/bin/sh

CRTSCRIPT=`readlink -f $0`
BASEDIR=${CRTSCRIPT%/*}

if [ $# -lt 3 ]
then
    echo "Usage: sh $0 <guest.img> <file.iso> <machine>"
    exit 1
fi

kldload vmm
${BASEDIR}/tap.sh

bhyve \
    -A -H -P \
    -W \
    -c 1 \
    -m 1G \
    -w \
    -s 0:0,hostbridge \
    -s 31,lpc \
    -l com1,stdio \
    -l bootrom,/usr/local/share/uefi-firmware/BHYVE_UEFI.fd \
    -s 29,fbuf,tcp=0.0.0.0:5901,w=800,h=600,wait \
    -s 4,ahci-hd,"$1"  \
    -s 5,virtio-net,tap0  \
    -s 6,ahci-cd,"$2" \
    $3
```
Create the virtual machine having the name "vm0":
```
./create_vm.sh guest.img disk.iso vm0
```
In this script core's number is hardcoded to 2 (`-c 2`) and VM's RAM memory is limited to 1G (`-m 1G`). When using a virtual machine, first we need to load the kernel module (`kldload vmm`) and then to run the virtual machine. We suppose that tap interface is tap0, created using _tap.sh_ script.

_tap.sh_
```
#!/bin/sh

ifconfig tap0 destroy
ifconfig bridge0 destroy

ifconfig tap0 create
sysctl net.link.tap.up_on_open=1
ifconfig bridge0 create
ifconfig bridge0 addm re0 addm tap0
ifconfig bridge0 up
```

The bus and devaddr can be found usbconfig(8), for example: ugen1.2: <Ideazon Merc Stealth> at usbus, cfg=0 md=HOST spd=LOW (1.5 MBPS) pwr=ON (100mA); here bus is 1 and devaddr is 2.

The scripts throws stdout to log.stdout and stderr to log.stderr. To monitor the files in real time use tail -f log.stdout for example.

To start a vm use the following script:

run_vm.sh
```
#!/bin/sh

CRTSCRIPT=`readlink -f $0`
BASEDIR=${CRTSCRIPT%/*}

if [ $# -lt 2 ]
then
    echo "Usage: sh $0 <guest.img> <machine>"
    exit 1
fi

# We assure that we have the tap0 interface created
${BASEDIR}/tap.sh

# Load vm module
kldload vmm

# Load kernel
#bhyveload -c stdio -m 512M -d $1 $2

# Run virtual machine
(bhyve \
    -A -H -P \
    -W \
    -c 1 \
    -m 1G \
    -w \
    -s 0:0,hostbridge \
    -s 31,lpc \
    -l com1,stdio \
    -l bootrom,/usr/local/share/uefi-firmware/BHYVE_UEFI.fd \
    -s 29,fbuf,tcp=0.0.0.0:5901,w=800,h=600,wait \
    -s 4,ahci-hd,"$1"  \
    -s 5,virtio-net,tap0  \
    -s 30,xhci,bus=1,devaddr=2 \
    $2 | tee log.stdout) 3>&1 1>&2 2>&3 | tee log.stderr
```

Bhyve starts a vnc server, you need to connect with a vnc client to port 5901:

`vncviewer <IP_OF_HOST_FREEBSD>:5901`

To destroy a virtual machine use the following command:

`bhyvectl --vm=vm_name --destroy`

---

Notes!

If the following error is thrown while running create_vm.sh for the first time:
`Error opening bootrom "/usr/local/share/uefi-firmware/BHYVE_UEFI.fd": No such file or directory`
then run the following command:
`pkg install bhyve-firmware`


TODO: how to mount the usb device