
A swap space is an area of a disk under the control of the Linux kernel memory management subsystem. The kernel uses swap space to supplement the system RAM by holding inactive pages in memory. A system's virtual memory encompasses the combined system RAM and swap space.

When the memory usage on a system exceeds a defined limit, the kernel searches through RAM to look for idle memory pages that are assigned to processes. The kernel writes the idle pages to the swap area and reassigns the RAM pages to other processes. If a program requires access to a page on disk, then the kernel locates another idle page of memory, writes it to disk, and recalls the needed page from the swap area.

Because swap areas are on disk, swap is slow when compared with RAM. Although swap space augments system RAM, do not consider swap space as a sustainable solution for insufficient RAM for your workload.

RAM and Swap Space Recommendations, swap space should be sized based on the memory workload on the system:

| RAM          | Swap space    | Swap space if allowing for hibernation |
| ------------ | ------------- | -------------------------------------- |
| <= 2GB       | Twice the RAM | Three times the RAM                    |
| 2GB <> 8GB   | Same as RAM   | Twice the RAM                          |
| 8GB <> 64 GB | At least 4GB  | 1.5 times the RAM                      |
| >= 64GB      | At least 4GB  | Hibernation is not recommended         |
The laptop and desktop hibernation function uses the swap space to save the RAM contents before powering off the system. When you turn the system back on, the kernel restores the RAM contents from the swap space and does not need a complete boot. For those systems, the swap space must be greater than the amount of RAM.

Swap space is created using partitions:
- First, create a partition with a file-system type of linux-swap.
- Then, place a swap signature on the device.

```
[root@localhost ~]# parted /dev/vdb
GNU Parted 3.5
Using /dev/vdb
Welcome to GNU Parted! Type 'help' to view a list of commands.
(parted) mkpart
Partition name?  []? swap1
File system type?  [ext2]? linux-swap
Start? 2048s
End? 1001MiB
(parted) print
Model: Virtio Block Device (virtblk)
Disk /dev/vdb: 5369MB
Sector size (logical/physical): 512B/512B
Partition Table: gpt
Disk Flags:

Number  Start   End     Size    File system     Name   Flags
 1      1049kB  1050MB  1049MB  linux-swap(v1)  swap1  swap

(parted) quit
Information: You may need to update /etc/fstab.
```

Now, instead of using `mkfs` we use `mkswap` which applies a swap signature to the device. Unlike other formatting utilities, the mkswap command writes a single block of data at the beginning of the device, and leaves the rest of the device unformatted so that the kernel can use it for storing memory pages.
```
[root@localhost ~]# mkswap /dev/vdb1
mkswap: /dev/vdb1: warning: wiping old ext4 signature.
Setting up swapspace version 1, size = 1000 MiB (1048571904 bytes)
no label, UUID=7eef944a-0a08-4887-9fea-1f9bc8a36c5d
```

`swapon` activates a formatted swap space. The `-a` parameter activates all the listed swap spaces on /etc/fstab. 

`swapon --show` and `free` can be used to inspect available swap spaces.

```
[root@localhost ~]# free
               total        used        free      shared  buff/cache   available
Mem:         1811892      785188      743820       24584      458332     1026704
Swap:        2097148           0     2097148
[root@localhost ~]# swapon --show
NAME      TYPE      SIZE USED PRIO
/dev/dm-1 partition   2G   0B   -2
[root@localhost ~]# lsblk
NAME          MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
sr0            11:0    1 1024M  0 rom
vda           252:0    0   20G  0 disk
├─vda1        252:1    0    1G  0 part /boot
└─vda2        252:2    0   19G  0 part
  ├─rhel-root 253:0    0   17G  0 lvm  /
  └─rhel-swap 253:1    0    2G  0 lvm  [SWAP]
vdb           252:16   0    5G  0 disk
└─vdb1        252:17   0 1000M  0 part
vdc           252:32   0    5G  0 disk
└─vdc1        252:33   0  999M  0 part
vdd           252:48   0    5G  0 disk
```

```
[root@localhost ~]# swapon /dev/vdb1
[root@localhost ~]# free
               total        used        free      shared  buff/cache   available
Mem:         1811892      785072      743820       24584      458364     1026820
Swap:        3121144           0     3121144
[root@localhost ~]# swapon --show
NAME      TYPE       SIZE USED PRIO
/dev/dm-1 partition    2G   0B   -2
/dev/vdb1 partition 1000M   0B   -3
[root@localhost ~]# lsblk
NAME          MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
sr0            11:0    1 1024M  0 rom
vda           252:0    0   20G  0 disk
├─vda1        252:1    0    1G  0 part /boot
└─vda2        252:2    0   19G  0 part
  ├─rhel-root 253:0    0   17G  0 lvm  /
  └─rhel-swap 253:1    0    2G  0 lvm  [SWAP]
vdb           252:16   0    5G  0 disk
└─vdb1        252:17   0 1000M  0 part [SWAP]
vdc           252:32   0    5G  0 disk
└─vdc1        252:33   0  999M  0 part
vdd           252:48   0    5G  0 disk
```

`swapoff` deactivates a swap space. If pages are written to the swap space, then `swapoff` tries to move those pages to other active swap spaces or back into memory, if it cannot write data to other places, then it fails with an error and the swap space stays active.

```
[root@localhost ~]# swapoff /dev/dm-1
[root@localhost ~]# swapoff /dev/vdb1
[root@localhost ~]# free
               total        used        free      shared  buff/cache   available
Mem:         1811892      783824      746088       24584      457344     1028068
Swap:              0           0           0
[root@localhost ~]# swapon --show
[root@localhost ~]# lsblk
NAME          MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
sr0            11:0    1 1024M  0 rom
vda           252:0    0   20G  0 disk
├─vda1        252:1    0    1G  0 part /boot
└─vda2        252:2    0   19G  0 part
  ├─rhel-root 253:0    0   17G  0 lvm  /
  └─rhel-swap 253:1    0    2G  0 lvm
vdb           252:16   0    5G  0 disk
└─vdb1        252:17   0 1000M  0 part
vdc           252:32   0    5G  0 disk
└─vdc1        252:33   0  999M  0 part
vdd           252:48   0    5G  0 disk
```

## Activate swap space persistently

Just as with any other mount, swap space is activated persistently by adding a line in /etc/fstab

```
/dev/mapper/rhel-swap   none                    swap    defaults        0 0
```

1. As usual, for the first field you can put the device name or the UUID.
2. For the mount point, swap devices are not accessible through the directory structure so `fstab(5)` uses a `none` placeholder value, however you can also use a `swap` value which gives more informative error messages if something goes wrong.
3. The file system type is swap
4. Usualy set to defaults
5. Swap spaces do not require backing up or file-system checking, and so these fields should be set to zero.

![[Pasted image 20250921174107.png]]

## Swap space priority

The system uses swap in priority order. The kernel uses the highest priority swap space until it is full, and then starts to use the low priority swap space.

The default priority for swap spaces is -2, and new swap spaces are assigned lower priority (-3, -4 and so on). If two or more spaces have the same priority, the kernel writes to them in a round-robin fashion.

To set a priority manually, replace the **defaults** option for the **pri** option.
```
UUID=af30cbb0-3866-466a-825a-58889a49ef33   swap   swap   defaults  0 0
UUID=39e2667a-9458-42fe-9665-c5c854605881   swap   swap   pri=4     0 0
UUID=fbd7fa60-b781-44a8-961b-37ac3ef572bf   swap   swap   pri=10    0 0
```



