To use the checkpoint mechanism for bhyve it is required to:
* (re)build both the userspace and the kernelspace by following the steps from [here](https://github.com/FreeBSD-UPB/freebsd-src/wiki/Save-and-Restore-a-virtual-machine-using-bhyve)
* build and run a daemon that uses functions exposed by the *zfs* library, *libzfs*.

## Daemon building instructions
In order to build the daemon openzfs repository is needed. For that use the following command as root:
```
root@freebsd:# git clone https://github.com/openzfs/zfs
```
> **_NOTE:_** The path for the *zfs* repository it can be different from `/root`.

> **_NOTE:_** There is no need for an actual install but if there are any problems you can use the following commands in trying to fix them
> <pre>
> root@freebsd:# cd zfs
> root@freebsd:# ./autogen.sh
> root@freebsd:# ./configure
> root@freebsd:# gmake -j`sysctl -n hw.ncpu`
> </pre>

After clone the *zfs* repository get the code from [TODO](#). You will see that there is *Makefile*. The *Makefile* can receive a parameter called *ZFS_PATH* which can be used to specify the path for the cloned *zfs* repository.
By default, *ZFS_PATH* is `/root/zfs`.

In order to compile the daemon use the following commands:
```
root@freebsd:# make  # for using the default value for ZFS_PATH
```
or
```
root@freebsd:# make ZFS_PATH=PATH_TO_ZFS_REPOSITORY  # for specifying a different path for the zfs repository
```

## Requirements, restrictions and usage
### Requirements for using the proposed checkpoint mechanism
* a FreeBSD machine that uses the *zfs* filesystem
* the files for the guest(disks) should be placed in a directory that has a *zfs* filesystem mounted in it; the state files that are created should be in the same directory because a *zfs* dataset is needed to create *zfs* snapshots and *zfs* clones

### Restrictions for using the proposed checkpoint mechanism
* the daemon **must** run before creating a checkpoint; otherwise a guest reboot is needed
* the checkpoint deletion **must** have the guest running and a checkpoint that is a part of the subtree of the checkpoint that is currently used cannot be deleted
* if the daemon is stopped or crashes the list of checkpoints will be lost and there is no way to rollback to a checkpoint(the *zfs* snapshots and clones will still be created but they will not accessible through the daemon anymore; the files can still be restored manually)
* when requesting a checkpoint creation, the full name for the *zfs* dataset along with the full path for the state files **must** be provided

### Usage
TODO

## Demo
A demo for the setup can be seen [here](TODO).\
A demo for how the proposed solution works can be seen [here](https://www.youtube.com/watch?v=FWyk1y460Dg).