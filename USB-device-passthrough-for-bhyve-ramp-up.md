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
```