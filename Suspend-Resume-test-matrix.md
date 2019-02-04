# Here is a matrix of tests with different OS and bhyve(8) devices.

|**Device**          |**FreeBSD**|**Fedora**|**Windows 2016**|
|--------------------|:---------:|:--------:|:--------------:|
| **virtio-net**     | TBD       | TBD      | TBD            |
| **virtio-blk**     | TBD       | TBD      | TBD            |
| **virtio-scsi**    | TBD       | TBD      | TBD            |
| **virtio-rnd**     | NTBI      | NTBI     | NTBI           |
| **virtio-console** | TBD       | TBD      | TBD            |
| **ahci**           | TBD       | TBD      | TBD            |
| **ahci-hd**        | TBD       | TBD      | TBD            |
| **ahci-cd**        | TBD       | TBD      | TBD            |
| **e1000**          | TBD       | TBD      | TBD            |
| **uart**           | TBD       | TBD      | TBD            |
| **lpc**            | TBD       | TBD      | TBD            |
| **fbuf**           | TBD       | TBD      | TBD            |
| **xhci**           | TBD       | TBD      | TBD            |
| **nvme**           | TBD       | TBD      | TBD            |

**Entries:**
- **TBD**: Test to be done.
- **OK**: Test performed successfully.
- **NOK**: Test failed.
- **NTBI**: Not to be implemented.

**Note**: ahci is a synonym for ahci-hd \
**Note**: ahci-cd is a slight variation of ahci-hd that uses ATAPI 