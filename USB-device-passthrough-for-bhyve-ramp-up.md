The USB device passthrough feature implementation can be found in [freebsd-src](https://github.com/FreeBSD-UPB/freebsd-src) repo, the bhyve_usb_passthrough branch:
```
git clone https://github.com/FreeBSD-UPB/freebsd-src.git
cd freebsd-src
git checkout projects/bhyve_usb_passthrough
```
The implementation is mainly located in bhyve directory:
```
cd freebsd-src/usr.sbin/bhyve/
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
When changing only the content of the usr.sbin/bhyve/ directory, you should only build this component:
```
cd usr.sbin/bhyve/
make clean
make -j4
make install
```
