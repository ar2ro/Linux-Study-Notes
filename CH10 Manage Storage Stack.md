
## Logical Volume Manager (LVM)

The LVM system creates logical storage volumes as a layer on top of the physical storage, system physical disks are combined into smaller sets of pools, and the partitions themselves are built from those pools.

![[Pasted image 20250921190150.png]]

**physical volumes (PVs)** are the base unit of storage in LVM, each PV corresponds to a physical device, like a hard disk partition such as **/dev/sda1**, whole disks, RAID arrays or SAN disks. LVM tools segment the physical volumes into Physical Extents (PEs) to form small chunks of data that act as the smallest storage block on a PV which makes allocations easier.
LVM sets the PE size automatically, although it is possible to specify it.

**Volume Groups (VGs)** are storage pools made from one or more PVs, they're equivalent to a whole disk in physical storage. One PV must be allocated only to a single VG.

**Logical Volumes (LVs)** are created from free physical extents in a VG and are provided as the storage device for applications, users, and operating systems. LVs are a collection of Logical Extents (LEs), which map to physical extents. By default, each LE gets mapped to one PE. Setting specific LV options changes this mapping; for example, mirroring causes each LE to map to two PEs.

As show in **Placement**, a VG might consist of unused space and several logical volumes.

Abstracting the filesystem on the logical volume from the exact placement on disk is beneficial, if you need more disk space on a logical volume, you can take it from anywhere in the volume group. If the volume group is low on space, simply add another physical volume to the volume group, and the new physical extents are available to any logical volume.

Filesystems can be grown and shrunk by adjusting the size of their underlying logical volume as long as the filesystem supports it. The LVM system takes care of allocating the physical extents to the logical volume, so you don’t have to worry about shuffling around partitions on disk anymore.

Snapshotting is now possible in an LVM enhanced system. A snapshot takes a point-in-time copy of a logical volume and makes it available as another disk while still allowing writes to happen to the original filesystem. This allows you to back up the snapshot image without needing to take the files or database offline; you can continue to work and change the files for later backup.

Because a logical volume acts as a partition (where you create a filesystem and mount it), it needs to have a device name. When you run the commands to create volume groups and logical volumes, you need to provide names for these things.

The creation of LVM storage follows a logical workflow:
- Determine the physical devices that are used for creating physical volumes, and initialize these devices as LVM physical volumes.
- Create a volume group from multiple physical volumes.
- Create the logical volumes from the available space in the volume group.
- Format the logical volume with a file system and mount it, or activate it as swap space, or pass the raw volume to a database or storage server for advanced structures.
## Build LVM storage

**In resume:** Creating a logical volume involves creating physical device partitions, physical volumes, and volume groups. After creating an LV, format the volume and mount it to access it as storage.

### Prepare physical devices

 1. Create a partition on the physical device
```
[root@localhost ~]# parted /dev/vdb mklabel gpt
Warning: The existing disk label on /dev/vdb will be destroyed and all data on this disk will be lost. Do
you want to continue?
Yes/No? Y
Information: You may need to update /etc/fstab.

[root@localhost ~]# parted /dev/vdb mkpart first xfs 2048s 1GiB \
> mkpart second xfs 1GiB 2GiB \
> mkpart third xfs 2GiB 3GiB \
> mkpart fourth xfs 3GiB 4GiB
Information: You may need to update /etc/fstab

####
#### Use lsblk and parted print to verify
####

[root@localhost ~]# lsblk /dev/vdb
NAME   MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
vdb    252:16   0    5G  0 disk
├─vdb1 252:17   0 1023M  0 part
├─vdb2 252:18   0    1G  0 part
├─vdb3 252:19   0    1G  0 part
└─vdb4 252:20   0    1G  0 part

[root@localhost ~]# parted /dev/vdb unit GiB print
Model: Virtio Block Device (virtblk)
Disk /dev/vdb: 5.00GiB
Sector size (logical/physical): 512B/512B
Partition Table: gpt
Disk Flags:

Number  Start    End      Size     File system  Name    Flags
 1      0.00GiB  1.00GiB  1.00GiB               first
 2      1.00GiB  2.00GiB  1.00GiB               second
 3      2.00GiB  3.00GiB  1.00GiB               third
 4      3.00GiB  4.00GiB  1.00GiB               fourth
```
2. Set the physical devide to the Linux LVM partition type
```
[root@localhost ~]# parted /dev/vdb set 1 lvm on \
> set 2 lvm on set 3 lvm on set 4 lvm on
Information: You may need to update /etc/fstab.

[root@localhost ~]# parted /dev/vdb unit GiB print
Model: Virtio Block Device (virtblk)
Disk /dev/vdb: 5.00GiB
Sector size (logical/physical): 512B/512B
Partition Table: gpt
Disk Flags:

Number  Start    End      Size     File system  Name    Flags
 1      0.00GiB  1.00GiB  1.00GiB               first   lvm
 2      1.00GiB  2.00GiB  1.00GiB               second  lvm
 3      2.00GiB  3.00GiB  1.00GiB               third   lvm
 4      3.00GiB  4.00GiB  1.00GiB               fourth  lvm
```
3. Use `udevadm settle` to register the new partition with the kernel.
```
[root@localhost ~]# udevadm settle
```
### Create physical volumes

`pvcreate` labels physical partitions as LVM physical volumes.
```
[root@localhost ~]# pvcreate /dev/vdb{1..4}
WARNING: gpt signature detected on /dev/vdb1 at offset 512. Wipe it? [y/n]: y
  Wiping gpt signature on /dev/vdb1.
WARNING: PMBR signature detected on /dev/vdb1 at offset 510. Wipe it? [y/n]: y
  Wiping PMBR signature on /dev/vdb1.
  Physical volume "/dev/vdb1" successfully created.
  Physical volume "/dev/vdb2" successfully created.
  Physical volume "/dev/vdb3" successfully created.
  WARNING: adding device /dev/vdb4 with idname /dev/vdb4 which is already used for missing device.
  Physical volume "/dev/vdb4" successfully created.
```

### Create a volume group

`vgcreate <vg_name> <PVs>` builds one or more physical volumes into a volume group
```
[root@localhost ~]# vgcreate vg01 /dev/vdb{1..4}
  WARNING: adding device /dev/vdb4 with idname /dev/vdb4 which is already used for missing device.
  Volume group "vg01" successfully created
```

### Create a logical volume

`lvcreate` creates a logical volume from the available PEs in a volume group. Use the following options
- `-n` for name
- `-L` for size in bytes, mebibytes, and gibibytes
- `-l` for size specified as a number of physical extents
```
[root@localhost ~]# lvcreate -n lv1 -L 1G vg01
  Logical volume "lv1" created.
```
The command might fail if the volume group does not have enough free physical extents. The LV size rounds up to the next PE size value when the size does not exactly match.

[[VDO|Aside on Logical Volume with Deduplication and Compression]]

### Create a file system on the logical volume

Use `mkfs` as with physical volumes. You can specify the LV by the traditional name `/dev/vgname/lvname` or the kernel device mapper name `/dev/mapper/vgname-lvname`
```
[root@localhost ~]# ls -l /dev/vg01
total 0
lrwxrwxrwx. 1 root root 7 Sep 21 22:09 lv1 -> ../dm-2
[root@localhost ~]# ls -l /dev/mapper/vg01-lv1
lrwxrwxrwx. 1 root root 7 Sep 21 22:09 /dev/mapper/vg01-lv1 -> ../dm-2
```

```
[root@localhost ~]# mkfs -t xfs /dev/vg01/lv1
meta-data=/dev/vg01/lv1          isize=512    agcount=4, agsize=65536 blks
         =                       sectsz=512   attr=2, projid32bit=1
         =                       crc=1        finobt=1, sparse=1, rmapbt=0
         =                       reflink=1    bigtime=1 inobtcount=1 nrext64=0
data     =                       bsize=4096   blocks=262144, imaxpct=25
         =                       sunit=0      swidth=0 blks
naming   =version 2              bsize=4096   ascii-ci=0, ftype=1
log      =internal log           bsize=4096   blocks=16384, version=2
         =                       sectsz=512   sunit=0 blks, lazy-count=1
realtime =none                   extsz=4096   blocks=0, rtextents=0
Discarding blocks...Done.
```

Finally mount the logical volume
```
[root@localhost ~]# mkdir /mnt/data
[root@localhost ~]# mount /dev/vg01/lv1 /mnt/data
```

## Display LVM Component Status

`pvdisplay`, `vgdisplay`, and `lvdisplay` shows status information of the LVM components.
![[Pasted image 20250921211418.png]]
1. Device name
2. Volume Group where PV is allocated
3. Physical size of PV, including unusable space
4. Physical extent size
5. PE size (units) available in the VG to create new LVs or extend existing LVs

![[Pasted image 20250921211656.png]]
1. VG's name
2. Total size of the storage pool that is available for LV allocation
3. Total size (units) of PEs
4. Allocated and Free (available) PEs

![[Pasted image 20250921211921.png]]
1. Path and device name
2. VG used for creating this LV
3. Total size of the LV. Use the file-system tools to determine the free and used space for the LV like `df`, `df -h`, `du`, `du -sh`.
4. Number of logical extents that this LV uses. (Notice in this case it's the same as Alloc PE of the vgdisplay... Analyze why...).

