
To access the filesystem on a removable storage device, you must mount the storage device into a mount point in the file-system hierarchy.

Devices are displayed in `/dev`, `lsblk` displays block deviced under `/dev`
```
[root@localhost ~]# lsblk
NAME          MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
sr0            11:0    1 1024M  0 rom
vda           252:0    0   20G  0 disk
├─vda1        252:1    0    1G  0 part /boot
└─vda2        252:2    0   19G  0 part
  ├─rhel-root 253:0    0   17G  0 lvm  /
  └─rhel-swap 253:1    0    2G  0 lvm  [SWAP]
vdc           252:32   0    5G  0 disk
vdd           252:48   0    5G  0 disk
```
There's no easy way to identify a device when the partition name is unknow, the partition size helps to identify it.

In order to mount a device, this must be partitioned. Partitions divide a drive into multiple logical storage _partitions_, this division provides among other benefits:
- Limit available space to applications or users.
- Separate operating system and program files from user files.
- Create a separate area for memory swapping.
- Limit disk space use to improve the performance of diagnostic tools and backup imaging.

Once the device is partitioned, a file system must be added to it in order to mount the partition.

So for a raw disk to be mounted into the file-system hierarchy, the following prior steps must be done:
- Write a partition table (parted mklabel)
- Create the partitions (parted mkpart)
- Create a file system (mkfs)
- Manually mount the file system (mount)

There are two types of partition schemes, MBR and GPT
## MBR partition scheme

The Master Boot Record (MBR) partitioning scheme is the standard on systems that run BIOS firmware. This scheme supports a maximum of four primary partitions. On Linux systems, with extended and logical partitions, you can create up to 15 partitions. With a 32-bit partition size, disks that are partitioned with MBR can have a size of up to 2 TiB.
![[Pasted image 20250921135925.png]]
## GPT partition scheme

For systems that run Unified Extensible Firmware Interface (UEFI) firmware, the GUID Partition Table (GPT) partitioning scheme is the standard. A GPT provides a maximum of 128 partitions. The GPT scheme allocates 64 bits for logical block addresses, to support partitions and disks of up to eight zebibytes (ZiB) or eight billion tebibytes (TiB).
![[Pasted image 20250921140045.png]]

GPT provides additional bennefits over MBR:
- A GPT uses a globally unique identifier (GUID) to identify each disk and partition.
- A GPT makes the partition table redundant, with the primary GPT at the head of the disk, and a backup secondary GPT at the end of the disk.
- A GPT uses a checksum to detect errors in the GPT header and partition table.
## Manage partitions

`parted` is the default partition editor on RHEL, it takes as first argument the device name that represent the **entire** storage device to modify (so, vdb not vdb1), followed by subcommands.

The `print` subcommand displays the partition table on the disk
```
[root@localhost ~]# parted /dev/vda print
Model: Virtio Block Device (virtblk)
Disk /dev/vda: 21.5GB
Sector size (logical/physical): 512B/512B
Partition Table: msdos
Disk Flags:

Number  Start   End     Size    Type     File system  Flags
 1      1049kB  1075MB  1074MB  primary  xfs          boot
 2      1075MB  21.5GB  20.4GB  primary               lvm
```

`parted` displays sizes in powers of 10 (KB, MB, GB), but the `unit` subcommand allows you to change the unit size to:
- `s` sector
- `B` byte
- `MiB`,`GiB`, or `TiB` (powers of 2)
- `MB`, `GB`, or `TB` (default, powers of 10)
```
[root@localhost ~]# parted /dev/vda unit GiB print
Model: Virtio Block Device (virtblk)
Disk /dev/vda: 20.0GiB
Sector size (logical/physical): 512B/512B
Partition Table: msdos
Disk Flags:

Number  Start    End      Size     Type     File system  Flags
 1      0.00GiB  1.00GiB  1.00GiB  primary  xfs          boot
 2      1.00GiB  20.0GiB  19.0GiB  primary               lvm
```

### Write a partition table

The first step to partition a drive is to write the partition table on the disk, use `msdos` for MBR and `gpt` for GPT.
```
[root@host ~]# parted /dev/vdb mklabel msdos

[root@host ~]# parted /dev/vdb mklabel gpt
```

**NOTE:** **`mklabel` wipes the existing partition table. If a new label moves the partition boundaries, then all data in existing file systems becomes inaccessible.**

### Create partitions

When `parted` is run with just a device name and without any subcommand, it starts an interactive mode and displays a `(parted)` subcommand prompt.
```
[root@localhost ~]# parted /dev/vdc
GNU Parted 3.5
Using /dev/vdc
Welcome to GNU Parted! Type 'help' to view a list of commands.
(parted) mkpart
Partition type?  primary/extended? primary
File system type?  [ext2]? xfs
Start? 2048s
End? 1000MB
(parted) quit
Information: You may need to update /etc/fstab.
```

```
[root@localhost ~]# parted /dev/vdd
GNU Parted 3.5
Using /dev/vdd
Welcome to GNU Parted! Type 'help' to view a list of commands.
(parted) mkpart
Partition name?  []? userdata
File system type?  [ext2]? xfs
Start? 2048s
End? 1000MiB
(parted) quit
Information: You may need to update /etc/fstab
```

`Partition type? ` or `Partition name?`
- Partition type is asked for MBR labeled devices. If you need more than four partitions on an MBR-partitioned disk, then create three primary partitions and one extended partition. The extended partition serves as a container within which you can create multiple logical partitions.
- Partition name is asked for GPT labeled devices
`File system type?  [ext2]?`
- Usually xfs or ext4. `parted <device_name> help mkpart` will list the supported file system types.
- This value does not create the file system, but is a useful partition type label.
`Start?`
- You can use either unit size to define the start, 2048s is used as the start of the first partition, subsequent partitions tend to use the "End" of the previous partition.
- When the parted command starts, it retrieves the disk topology from the device, such as the disk physical block size. The parted command ensures that the start position that you provide correctly aligns the partition with the disk structure, to optimize performance. If the start position results in a misaligned partition, then the parted command displays a warning. With most disks, a start sector that is a multiple of 2048 is safe.
`End?`
- Specify the sector where the new partition should end. When you provide the end position, the parted command updates the partition table on the disk with the new partition details

As an alternative to the interactive mode, these partitions can be created in a single command:
```
[root@localhost ~]# parted /dev/vdb mkpart primary xfs 2048s 1000MB

[root@localhost ~]# parted /dev/vdb mkpart userdata xfs 2048s 1000MiB
```

The `udevadm settle` command used to be required after creating partitions. This command waits for the system to detect the new partition and to create the associated device file in the /dev directory. The prompt returns when the task is done.

The `lsblk` command after partitions are created:
```
[root@localhost ~]# lsblk
NAME          MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
sr0            11:0    1 1024M  0 rom
vda           252:0    0   20G  0 disk
├─vda1        252:1    0    1G  0 part /boot
└─vda2        252:2    0   19G  0 part
  ├─rhel-root 253:0    0   17G  0 lvm  /
  └─rhel-swap 253:1    0    2G  0 lvm  [SWAP]
vdc           252:32   0    5G  0 disk
└─vdc1        252:33   0  953M  0 part
vdd           252:48   0    5G  0 disk
└─vdd1        252:49   0  999M  0 part
```

#### Delete partitions

`rm` subcommand, either in interactive or inline mode will delete partitions:
```
[root@localhost ~]# parted /dev/vdc
GNU Parted 3.5
Using /dev/vdc
Welcome to GNU Parted! Type 'help' to view a list of commands.
(parted) print
Model: Virtio Block Device (virtblk)
Disk /dev/vdc: 5369MB
Sector size (logical/physical): 512B/512B
Partition Table: msdos
Disk Flags:

Number  Start   End     Size   Type     File system  Flags
 1      1049kB  1000MB  999MB  primary

(parted) rm 1
(parted) quit
Information: You may need to update /etc/fstab.
```

```
[root@localhost ~]# parted /dev/vdd rm 1
Information: You may need to update /etc/fstab.
```

```
[root@localhost ~]# lsblk
NAME          MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
sr0            11:0    1 1024M  0 rom
vda           252:0    0   20G  0 disk
├─vda1        252:1    0    1G  0 part /boot
└─vda2        252:2    0   19G  0 part
  ├─rhel-root 253:0    0   17G  0 lvm  /
  └─rhel-swap 253:1    0    2G  0 lvm  [SWAP]
vdc           252:32   0    5G  0 disk
vdd           252:48   0    5G  0 disk
```

### Create file systems

After a block device is created, the next step is to add a file system to it. This step **DO** create the filesystem, unline the defined label in the `parted` command.

The recommended default is XFS but it can be any of the listed when using:
`parted <device_name> help mkpart`

`mkfs.<file_system> <partition>`  applies a file system to a block device
```
[root@localhost ~]# mkfs.xfs /dev/vdc1
meta-data=/dev/vdc1              isize=512    agcount=4, agsize=63936 blks
         =                       sectsz=512   attr=2, projid32bit=1
         =                       crc=1        finobt=1, sparse=1, rmapbt=0
         =                       reflink=1    bigtime=1 inobtcount=1 nrext64=0
data     =                       bsize=4096   blocks=255744, imaxpct=25
         =                       sunit=0      swidth=0 blks
naming   =version 2              bsize=4096   ascii-ci=0, ftype=1
log      =internal log           bsize=4096   blocks=16384, version=2
         =                       sectsz=512   sunit=0 blks, lazy-count=1
realtime =none                   extsz=4096   blocks=0, rtextents=0
Discarding blocks...Done.
```

### Mounting file systems

Finally, with the block device partitioned and the file system added, the file system can be mount to a directory in the directory structure. 

When a file system is mounted to the directory hierarchy, user-space utilities can access or write files on the device.

#### Automatically mount removable storage devices

With the graphical desktop environment, the system automatically mounts removable storage media when the media presence is detected.

The removable storage device mounts at the /run/media/USERNAME/LABEL location. USERNAME is the name of the user that is logged in to the graphical environment. LABEL is an identifier, which is typically the label on the storage media.

To safely detach a removable device, manually unmount all file systems on the device first.

#### Manually mount file systems

`mount <device> <mount_point>` is used to mount a device.
 
File systems can be mounted with either:
- The device file name in the /dev directory
- The Universally Unique Identifier (UUID) of the device, the `-fp` option of `lsblk` shows UUIDs. Alternatively `--fs`  scan the block devices that are connected to a machine and retrieve the file-system UUIDs.

![[Pasted image 20250921155020.png]]

```
[root@localhost ~]# mkdir /mnt/{vdb,vdc}
[root@localhost ~]# mount /dev/vdb1 /mnt/vdb
[root@localhost ~]# mount UUID="a314fe86-9df4-482f-a199-938faa201f3c" /mnt/vdc
[root@localhost ~]# lsblk
NAME          MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
sr0            11:0    1 1024M  0 rom
vda           252:0    0   20G  0 disk
├─vda1        252:1    0    1G  0 part /boot
└─vda2        252:2    0   19G  0 part
  ├─rhel-root 253:0    0   17G  0 lvm  /
  └─rhel-swap 253:1    0    2G  0 lvm  [SWAP]
vdb           252:16   0    5G  0 disk
└─vdb1        252:17   0    5G  0 part /mnt/vdb
```

`mount` without any arguments displays currently mounted file systems, their mount points and their options. By default it shows a lot of information but the output may be filtered to show only /dev devices
```
[root@localhost ~]# mount | grep /dev/vd
/dev/vda1 on /boot type xfs (rw,relatime,seclabel,attr2,inode64,logbufs=8,logbsize=32k,noquota)
/dev/vdb1 on /mnt/vdb type ext4 (rw,relatime,seclabel)
/dev/vdc1 on /mnt/vdc type xfs (rw,relatime,seclabel,attr2,inode64,logbufs=8,logbsize=32k,noquota)
```

To persistently mount a file system an entry must be added to /etc/fstab, this configuration file lists the file systems to mount at system boot.

![[Pasted image 20250921155732.png]]

An entry on this file consists of six white-space-delimited fields:
1. The device which can be specified by UUID or the device file (/dev/vda1). It's recommended the use of UUIDs to persistently mount file systems, because block device names can change in certain scenarios, such as if a cloud provider changes the underlying storage layer of a virtual machine, or if disks are detected in a different order on a system boot. The block device file name might change, but the UUID remains constant in the file-system's super block.
2. The mount point (which **must** exist)
3. The file system type, such as xfs or ext4
4. Comma sepparated list of options to apply to the device. **defaults** is a set of commonly used options. `mount(8)` documents available options
5. Used by the dump command to back up the device. Other backup applications do not usually use this field.
6. **fsck order** determines whether to run the fsck command at system boot to verify that the file systems are clean. The value in this field indicates the order in which fsck should run. For XFS file systems, set this field to 0, because XFS does not use fsck to verify its file-system status. For ext4 file systems, set it to 1 for the root file system, and to 2 for the other ext4 file systems. By using this notation, the fsck utility processes the root file system first, and then verifies file systems on separate disks concurrently, and file systems on the same disk in sequence.

An incorrect entry in /etc/fstab might render the machine non-bootable. Verify that an entry is valid by manually unmounting the new file system and then by using mount /mountpoint to read the /etc/fstab file, and remount the file system with that entry's mount options. If the mount command returns an error, then correct it before rebooting the machine.

Alternatively, use the `findmnt --verify` command to parse the /etc/fstab file for partition usability.

After adding or removing entries on /etc/fstab, run `systemctl daemon-reload` or reboot the server, to ensure that the systemd daemon loads and uses the new configuration.

### Unmount file systems

System shutdown and reboot procedures unmount all file systems automatically. All file-system data is flushed to the storage device, to ensure file-system data integrity.

File-system data uses memory cache during normal operation. You must unmount a removable drive's file systems before unplugging the drive. The unmount procedure flushes data to disk before releasing the drive.

`umount <mount_point>` unmounts a file system. Unmounting is not possible when the mounted file system is in use.

If you receive an error while unmounting a file system, like:
```
[root@host data]# umount /mnt/data
umount: /mnt/data: target is busy.
```
`lsof` lists all open files and the processes that are accessing the file system. The list helps to identify which processes are preventing the file system from successfully unmounting.
```
[root@host data]# lsof /mnt/data
COMMAND  PID USER   FD   TYPE DEVICE SIZE/OFF NODE NAME
bash    1593 root  cwd    DIR 253,17        6  128 /mnt/data
lsof    2532 root  cwd    DIR 253,17       19  128 /mnt/data
lsof    2533 root  cwd    DIR 253,17       19  128 /mnt/data
```
Identify and wait for the processes to complete, or send the SIGTERM or SIGKILL signal to terminate them.
