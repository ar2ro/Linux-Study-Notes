
File names are pointers to inodes, these file names are called links, they can be either hard or soft.

### Hard links

Every file starts with a single hard link, from its initial name to the data on the file system, new links to a file creates another name that points to the same data.

New hard links acts exactly as the original file name, there's no way to difference between the original name and the new hard link.

Hard links cannot point to directories (to avoid loops) or to special files.

Hard links needs to point to files within the same file system.  The file-system hierarchy can be composed of multiple storage devices, so when you change into a new directory, that directory and its contents might be stored on a different file system.

The `df` command lists the directories that are on different file systems, for example:
```
$ df
Filesystem            1K-blocks    Used Available Use% Mounted on
devtmpfs                   4096       0      4096   0% /dev
tmpfs                   1871700       0   1871700   0% /dev/shm
tmpfs                    748684   17704    730980   3% /run
/dev/mapper/rhel-root  17756160 5493908  12262252  31% /
/dev/vda1                983040  490256    492784  50% /boot
tmpfs                    374340     104    374236   1% /run/user/1000
```
Files in two different "Mounted on" directories and their subdirectories are on different file systems. So in this example you couldn't create a hard link between `/boot/test/badlink` and `/home/user/file`.

#### Directory link count

Each directory have, by default, two links:
```
$ ls -ld Documents/
drwxr-xr-x. 2 student student 46 Sep 15 11:20 Documents/
```

These are given by the actual name in its parent, and the `.` reference inside of it. Then for each directory created inside of it you'll see the link count increase by 1, this time given by the `..` reference inside each of the child directories.
```
$ cd Documents/; mkdir dir1 dir2 dir3; cd ..
$ ls -ld Documents/
drwxr-xr-x. 5 student student 82 Sep 15 11:25 Documents/
```

### Symbolic links

A symbolic link is not a regular file, but a special type of file that points to an existing file or directory.

Symbolic links overcome hard link's limitations, they can link files on different file systemes, and can point to directories or special files.

When the original regular file is deleted, the symbolic link still points to the file but the target is gone. A symbolic link that points to a missing file is called a "dangling symbolic link".

One side-effect of the dangling symbolic link is that if you create a file with the same name as the deleted file, then the symbolic link is no longer "dangling" and points to the new file. Hard links do not work in this way. If you delete a hard link and then use normal tools (rather than ln) to create a file with the same name, then the new file is not linked to the old file. Consider the following way to compare hard links and symbolic links, to understand how they work:
- A hard link points a name to data on a storage device.
- A symbolic link points a name to another name, which points to data on a storage device.

### `ln` command

`ln` is the command used to create links, either hard or symbolic (using the `-s` option)
```
$ touch original
$ ls -li
total 0
18076809 -rw-r--r--. 1 student student 0 Sep 15 11:19 original
$ ln original hard
$ ls -li
total 0
18076809 -rw-r--r--. 2 student student 0 Sep 15 11:19 hard
18076809 -rw-r--r--. 2 student student 0 Sep 15 11:19 original
$ ln -s original soft
$ ls -li
total 0
18076809 -rw-r--r--. 2 student student 0 Sep 15 11:19 hard
18076809 -rw-r--r--. 2 student student 0 Sep 15 11:19 original
18076819 lrwxrwxrwx. 1 student student 8 Sep 15 11:20 soft -> original
```

Target arguments when creating soft links has to be either absolute paths or relative if created from within the same location of the soft link, otherwise a dangling link is created.
```
$ echo "Hello world" > original
$ ln original dir1/hard_nested
$ ln -s original dir1/soft_nested
$ ls -li dir1/
total 4
18076809 -rw-r--r--. 3 student student 12 Sep 15 11:28 hard_nested
     806 lrwxrwxrwx. 1 student student  8 Sep 15 11:29 soft_nested -> original
$ cat dir1/hard_nested
Hello world
$ cat dir1/soft_nested
cat: dir1/soft_nested: No such file or directory
```

Permissions of soft links are always 777 and they should remain as is, attempting to change permissions on a soft link will affect the original file:
```
$ ln -s $PWD/original soft
$ ls -li
total 4
18076809 -rw-r--r--. 1 student student 12 Sep 15 11:37 original
18076819 lrwxrwxrwx. 1 student student 32 Sep 15 11:37 soft -> /home/student/Documents/original
$ chmod 400 soft
[student@localhost Documents]$ ls -li
total 4
18076809 -r--------. 1 student student 12 Sep 15 11:37 original
18076819 lrwxrwxrwx. 1 student student 32 Sep 15 11:37 soft -> /home/student/Documents/original
```

