There are different strategy that can be used to debug bhyve while you are developing it. This document is a working in progress where we will try to cover as much as possible different ways to debug bhyve.

# Build kernel and world with debug symbols
## Kernel
The FreeBSD HEAD with GENERIC kernel by default is compiled with DEBUG symbols.

```
[araujo@pipoca] /usr/src/sys/amd64/conf# pwd
/usr/src/sys/amd64/conf
[araujo@pipoca] /usr/src/sys/amd64/conf# vi GENERIC
```

On GENERIC file, we will see an option:

`makeoptions     DEBUG=-g`

Also there is an option where we can debug the guest vm, to be able to do that we need to add a new device
on kernel GENERIC.

`device bvmdebug`

## World
We need build the user-land with debug symbols. The bhyve(8) itself is compiled with debug symbols by default:

```
[araujo@pipoca] /usr/src/usr.sbin/bhyve# pwd
/usr/src/usr.sbin/bhyve
[araujo@pipoca] /usr/src/usr.sbin/bhyve# cat Makefile|grep DEBUG
DEBUG_FLAGS= -g -O0
```

Also you can set **DEBUG_FLAGS** as a global value to build all **world** with debug symbols. You need to add inside file `/etc/src.conf` the following flag:

```
DEBUG_FLAGS=-g
```

## Rebuild everything
### World

```
[araujo@pipoca] /# cd /usr/src/
[araujo@pipoca] /usr/src# make buildworld -j<N_CPU>
```

**NOTE:** After we rebuild everything, sometimes we want rebuild parts of the code without clean everything and start from scratch, we can build only the difference.

```
[araujo@pipoca] /usr/src# make buildworld -j<N_CPU> -DNO_CLEAN
[araujo@pipoca] /usr/src# make installworld
```

**NOTE:** Also for bhyve(8) you can build it without rebuild all world.

```
[araujo@pipoca] /usr/src# cd /usr/src/usr.sbin/bhyve
[araujo@pipoca] /usr/src/usr.sbin/bhyve# make clean; make; make install
```

### Kernel

```
[araujo@pipoca] /usr/src# make buildkernel KERNCONF=GENERIC -j<N_CPU>
[araujo@pipoca] /usr/src# make installkernel KERNCONF=GENERIC
```

### mergemaster(8)
The last step is merge the changes of some configuration files and scripts.

```
[araujo@pipoca] /usr/src# mergemaster
```