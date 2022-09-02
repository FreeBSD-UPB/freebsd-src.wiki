In order to use this checkpoint implementation you need to:
* get the implementation using the following commands:
>```
> root@host # git clone https://github.com/FreeBSD-UPB/libvdsk
> root@host # cd libvdsk
> root@host # git checkout bhyve_checkpoint
>```
* build and install the implementation for bhyve as follows:
> **_NOTE:_** The following command **MUST** be run after the commands above.

>```
> root@host # make clean && make -DWITH_BHYVE_SNAPSHOT && make install
>```

> **_NOTE:_** The *make clean* command is important in order to use the last version of your code. It may work without it but if it doesn't, clean first.