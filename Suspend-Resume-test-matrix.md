# Here is a matrix of tests with different OS and bhyve(8) devices.

|**Device**          |**FreeBSD**|**Fedora**|**Windows 2016**|
|--------------------|:---------:|:--------:|:--------------:|
| **virtio-net**     | OK       | OK       | TBD            |
| **virtio-blk**     | OK       | TBD      | TBD            |
| **virtio-scsi**    | TBD       | TBD      | TBD            |
| **virtio-rnd**     | NTBI       | NTBI      | NTBI            |
| **virtio-console** | TBD       | TBD      | TBD            |
| **ahci**           | TBD       | TBD      | TBD            |
| **ahci-hd**        | TBD       | TBD      | TBD            |
| **ahci-cd**        | TBD       | TBD      | TBD            |
| **e1000**          | NOK       | OK       | TBD            |
| **uart**           | OK       | TBD      | TBD            |
| **lpc**            | OK       | OK       | TBD            |
| **fbuf**           | OK       | OK       | TBD            |
| **xhci**           | OK       | OK       | TBD            |
| **nvme**           | TBD       | TBD      | TBD            |


**TBD**: Test to be done.

**OK**: Test performed successfully.

**NOK**: Test failed.

**NTBI**: Not to be implemented.