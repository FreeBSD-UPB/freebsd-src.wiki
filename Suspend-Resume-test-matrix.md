# Here is a matrix of tests with different OS and bhyve(8) devices.

|**Device**          |**FreeBSD**|**Fedora**|**Windows 2016**|
|--------------------|:---------:|:--------:|:--------------:|
| **virtio-net**     | OK        | OK       | OK             |
| **virtio-blk**     | OK        | TBD      | TBD            |
| **virtio-scsi**    | TBD       | TBD      | TBD            |
| **virtio-rnd**     | NTBI      | NTBI     | NTBI           |
| **virtio-console** | TBD       | TBD      | TBD            |
| **ahci**           | OK        | OK       | OK             |
| **ahci-hd**        | OK        | OK       | OK             |
| **ahci-cd**        | TBD       | TBD      | TBD            |
| **e1000**          | NOK       | OK       | TBD            |
| **uart**           | OK        | TBD      | TBD            |
| **lpc**            | OK        | OK       | TBD            |
| **fbuf**           | OK        | OK       | OK             |
| **xhci**           | OK        | OK       | OK             |
| **nvme**           | TBD       | TBD      | TBD            |

**Entries:**
- **TBD**: Test to be done.\
- **OK**: Test performed successfully.\
- **NOK**: Test failed.\
- **NTBI**: Not to be implemented.

**Note**: ahci is a synonym for ahci-hd \
**Note**: ahci-cd is a slight variation of ahci-hd that uses ATAPI 