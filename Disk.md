#### RAID
```
mdadm --detail /dev/md2
```

#### Fstab file configuration
```
[Device] [Mount Point] [FS Type] [Options] [Dump] [Pass]
--------------------------------------------------------

<device>        The device/partition (by /dev location or UUID) that contain a file
                system.

<mount point>   Mount point.

<fs type>       Type of file system.

<options>       Mount options.

<dump>          Enable or disable backing up of the device/partition (the command
                dump). This field is usually set to 0, which disables it.

<pass num>      Controls the order in which fsck checks the device/partition for
                errors at boot time. The root device should be 1. Other partitions
                should be 2, or 0 to disable checking.