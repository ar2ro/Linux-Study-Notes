
| Permission  | Effect on a File                                                                                                     | Effect on a Directory                                                                                                          |
| ----------- | -------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| Read (r)    | Allows you to view the contents of the file. You can cat the file, open it with a text editor, or read its contents. | Allows you to list the files within the directory. You can use ls to see what's in there.                                      |
| Write (w)   | Allows you to write or delete the file's **content**, not create or delete a file                                    | Allows you to create, rename, or delete files and subdirectories within the directory.                                         |
| Execute (x) | Allows you to run the file as a program or script. You need this to execute a shell script or a binary executable.   | Allows you to enter or cd into the directory and access its contents. You need this to navigate to files within the directory. |

`chmod` "change mode" changes file and directory permissions, the *mode* of a file is another name for file permissions.
## `chmod` symbolic method

Allows to change permissions on a textual way like `chmod Who/What/Which file|dir`
- Who has values of `u|g|o|a` for user, group, others and all
- What defines the operation `+|-|=` for add, remove or set exactly
- Which is the mode to modify `r|w|x|X` for read, write, execute and special execute

`X` "Special execute" sets the execute permission conditionally:
- If the execute permission is already set for at least one of the user, group or other
- If the file is a directory. 
This is usefull when you want to add permissions to a group of files and directories without making every single file executable.

```
[student@localhost Documents]$ ls -l
total 0
-rw-r--r--. 1 student student  0 Sep 19 08:16 file1
drw-r--r--. 2 student student  6 Sep 19 08:16 mydir
-rw-r--r--. 1 student student  0 Sep 19 08:16 script

[student@localhost Documents]$ chmod -R +x .
[student@localhost Documents]$ ls -l
total 0
-rwxr-xr-x. 1 student student  0 Sep 19 08:16 file1
drwxr-xr-x. 2 student student  6 Sep 19 08:16 mydir
-rwxr-xr-x. 1 student student  0 Sep 19 08:16 script
```
Using `x` to recursively add execute permissions we've made file1 executable which does not need to be.

```
[student@localhost Documents]$ ls -l
total 0
-rw-r--r--. 1 student student 0 Sep 19 08:20 file1
drw-r--r--. 2 student student 6 Sep 19 08:20 mydir
-rwxr--r--. 1 student student 0 Sep 19 08:20 script
[student@localhost Documents]$ chmod -R +X .
[student@localhost Documents]$ ls -l
total 0
-rw-r--r--. 1 student student 0 Sep 19 08:20 file1
drwxr-xr-x. 2 student student 6 Sep 19 08:20 mydir
-rwxr-xr-x. 1 student student 0 Sep 19 08:20 script
```
Now the execute permission is only applied to the directory and the script file which was already executable by the user owner.

The `-R` option sets the permissions recursively
```
[student@localhost Documents]$ ls -ld .
drwxrwxrwx. 3 student student 46 Sep 19 08:31 .
[student@localhost Documents]$ ls -lR
.:
total 0
-rw-r--r--. 1 student student  0 Sep 19 08:31 file1
drwxr-xr-x. 2 student student 19 Sep 19 08:31 mydir
-rw-r--r--. 1 student student  0 Sep 19 08:31 script

./mydir:
total 0
-rw-r--r--. 1 student student 0 Sep 19 08:31 file2


[student@localhost Documents]$ chmod -R a-w .
[student@localhost Documents]$ ls -ld .
dr-xr-xr-x. 3 student student 46 Sep 19 08:31 .
[student@localhost Documents]$ ls -lR
.:
total 0
-r--r--r--. 1 student student  0 Sep 19 08:31 file1
dr-xr-xr-x. 2 student student 19 Sep 19 08:31 mydir
-r--r--r--. 1 student student  0 Sep 19 08:31 script

./mydir:
total 0
-r--r--r--. 1 student student 0 Sep 19 08:31 file2
```

## `chmod` octal method

The octal method is preferred because the ease of expression. Permissions can be represented as a 3-digit (or 4-digit, when setting advanced permissions) octal number. A single octal digit can represent any single value from 0-7.

![[Pasted image 20250919084422.png]]

## File ownership

Users own files that they create and by default new files have a group ownership that is the primary group of the user that creates the file. To grant access to a file based on group membership you might need to change the group that owns the file.

**ONLY** the root user can change a file ownership, however the file owner can change the group ownership but only to a group of which he is already member (root can change it to any group)

`chown [OPTION]... [OWNER][:[GROUP]] FILE... ` 

There's an alternative method to change only group ownership using `chgrp`
`chgrp [OPTION]... GROUP FILE...`

You might encounter alternative chown syntax that separates owner and group with a period character instead of a colon: `[root@host ~]# chown owner.group filename` It's although recommended to always use a colon. Because a period is a valid character in a username, a chown command might misinterpret your intent. The command might interpret the user and group as a file name. Instead, only use a colon character when setting the user and group at the same time.
## Special permissions

| Permission   | Effect on files                                                                  | Effect on directories                                                                                                                          |
| ------------ | -------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| u+s (suid)   | File executes as the user that owns the file, not as the user that ran the file. | No effect.                                                                                                                                     |
| g+s (sgid)   | File executes as the group that owns the file.                                   | Group owner of files created within the directory match the group owner of the directory.                                                      |
| o+t (sticky) | No effect.                                                                       | Users with write access to the directory can remove only files that they own; they cannot remove or force saves to files that other users own. |

Special permissions can be assigned either in symbolic or octal manner:
```
[user@host ~]# chmod g+s example
[user@host ~]# chmod u-s example
[user@host ~]# chmod 2770 example
```

Note that you need to add an extra 0 at the beginning of the permissions value when removing special permissions by using the octal method:
```
[user@host ~]# chmod 00770 example
```
### suid

suid permission is displayed as an **s** on the user executable bit. 
```
[student@localhost tmp]$ ls -l exec_me.sh
-rwsrwxrwx. 1 student student 85 Sep 19 11:02 exec_me.sh

[student@localhost tmp]$ su - dev
Password:
[dev@localhost ~]$ cd /tmp/

[dev@localhost tmp]$ ./exec_me.sh
This script prints the result of whoami
I am: dev
```

If the owner does not have executable permission the character is displayed in uppercase **S**.
```
[student@localhost tmp]$ chmod 4677 exec_me.sh
[student@localhost tmp]$ ls -l exec_me.sh
-rwSrwxrwx. 1 student student 85 Sep 19 11:02 exec_me.sh

[student@localhost tmp]$ ./exec_me.sh
-bash: ./exec_me.sh: Permission denied

[student@localhost tmp]$ su - dev
Password:
[dev@localhost ~]$ cd /tmp

[dev@localhost tmp]$ ./exec_me.sh
This script prints the result of whoami
I am: dev
```

### sgid

sgid is displayed as an **s** on the group executable bit
```
[student@localhost ~]$ tail -1 /etc/group
collaborate:x:1003:student,dev

[student@localhost ~]$ mkdir /tmp/collaborate
[student@localhost ~]$ chown :collaborate /tmp/collaborate
[student@localhost ~]$ chmod 2770 /tmp/collaborate/

[student@localhost ~]$ ls -ld /tmp/collaborate/
drwxrws---. 2 student collaborate 6 Sep 19 11:33 /tmp/collaborate/
```

If the group does not have executable permission on the directory it displays the **S** in uppercase
```
[student@localhost ~]$ chmod 2760 /tmp/collaborate/
[student@localhost ~]$ ls -ld /tmp/collaborate/
drwxrwS---. 2 student collaborate 18 Sep 19 12:15 /tmp/collaborate/
```

The sgid applied to a directory makes the created files inside of it to inherit the directory's group owner, it does not affect the files permissions, so if users umask is 022 the group will not have write permissions:
```
[student@localhost ~]$ touch /tmp/collaborate/student_file
[student@localhost ~]$ ls -l /tmp/collaborate/
total 0
-rw-r--r--. 1 student collaborate 0 Sep 19 12:15 file
```

The setgid (sgid) bit on an executable means that when the program runs, it will execute with the **group privileges** of the file's owning group, rather than the group privileges of the user who runs it.

Trying to prove this with a shell executable does not work since bash doesn't honor the sgid for security reasons, to correctly test this a C program is needed:
```
// test_setgid.c
#include <stdio.h>
#include <unistd.h>
#include <sys/types.h>
#include <pwd.h>
#include <grp.h>

int main() {
    uid_t real_uid = getuid();
    uid_t eff_uid = geteuid();
    gid_t real_gid = getgid();
    gid_t eff_gid = getegid();
    
    printf("Real user ID: %d\n", real_uid);
    printf("Effective user ID: %d\n", eff_uid);
    printf("Real group ID: %d\n", real_gid);
    printf("Effective group ID: %d\n", eff_gid);
    
    // Print group names too
    struct group *gr = getgrgid(eff_gid);
    if (gr) {
        printf("Effective group name: %s\n", gr->gr_name);
    }
    
    return 0;
}
```

```
[student@localhost collaborate]$ gcc -o test_sgid test_sgid.c 
[student@localhost collaborate]$ chmod g+s test_sgid
[student@localhost collaborate]$ ls -l test_sgid
-rwxr-sr-x. 1 student collaborate 17712 Sep 19 13:01 test_sgid
```

Now running the executable with an user who is not in the collaborate group
```
[alice@localhost collaborate]$ ./test_sgid
Real user ID: 1002
Effective user ID: 1002
Real group ID: 1004
Effective group ID: 1003
Effective group name: collaborate
```

### sticky

The sticky bit is identified by a **t** in a directory's others executable permission
`drwxrwxrwt. 39 root root 4096 Feb 8 20:52 /tmp`
It's meant for collaborative directories to avoid files being deleted by a user other than their owner.

## Default file permissions

Default initial permissions are **777** for directories and **666** for files, additionally the shell session sets a **umask** "user file-creation mask" to restrict these permissions.

The umask is an octal value that clears bits from the initial permissions of a file:
![[Pasted image 20250919132645.png]]
![[Pasted image 20250919132700.png]]

```
[student@localhost Documents]$ umask
0000
[student@localhost Documents]$ touch file; mkdir dir
[student@localhost Documents]$ ls -l
total 0
drwxrwxrwx. 2 student student 6 Sep 19 13:19 dir
-rw-rw-rw-. 1 student student 0 Sep 19 13:19 file

[student@localhost Documents]$ umask 001
[student@localhost Documents]$ touch file; mkdir dir
[student@localhost Documents]$ ls -l
total 0
drwxrwxrw-. 2 student student 6 Sep 19 13:19 dir
-rw-rw-rw-. 1 student student 0 Sep 19 13:19 file

[student@localhost Documents]$ umask 002
[student@localhost Documents]$ touch file; mkdir dir
[student@localhost Documents]$ ls -l
total 0
drwxrwxr-x. 2 student student 6 Sep 19 13:20 dir
-rw-rw-r--. 1 student student 0 Sep 19 13:20 file

[student@localhost Documents]$ umask 4
[student@localhost Documents]$ touch file; mkdir dir
[student@localhost Documents]$ ls -l
total 0
drwxrwx-wx. 2 student student 6 Sep 19 13:20 dir
-rw-rw--w-. 1 student student 0 Sep 19 13:20 file

[student@localhost Documents]$ umask 7
[student@localhost Documents]$ touch file; mkdir dir
[student@localhost Documents]$ ls -l
total 0
drwxrwx---. 2 student student 6 Sep 19 13:20 dir
-rw-rw----. 1 student student 0 Sep 19 13:20 file
```

The system's default umask values are defined in `/etc/login.defs` and `/etc/bashrc`, which can be overriten in `.bash_profile` or `.bashrc`
***
**NOTE:**
In Red Hat Enterprise Linux 8 and earlier, if a user account has a UID of 200 or greater and the username and the account's primary group name are the same, then its default umask is 0002. Otherwise, its default umask is 0022. 

Red Hat Enterprise Linux 9 is in the process of changing the default umask so that all accounts have a umask of 0022. In RHEL 9.0 and 9.1, when you start a login shell, your umask is 0022. However, when you start an interactive non-login shell (such as when you start gnome-terminal in the graphical UI), your umask is 0002 if your account's UID is 200 or greater and your primary group has the same name as your user account. This default umask is expected to change in future versions of Red Hat Enterprise Linux 9 so that the umask defaults to 0022 in all circumstances.

Bugzilla issue https://bugzilla.redhat.com/show_bug.cgi?id=2062601 is tracking this
change in the behavior of RHEL 9.
***

The root user can change the default umask for interactive non-login shells by adding a local-
umask.sh shell startup script in the /etc/profile.d/ directory. The following example shows a
local-umask.sh file:
```
[root@host ~]# cat /etc/profile.d/local-umask.sh
# Overrides default umask configuration asda sda
if [ $UID -gt 199 ] && [ "`id -gn`" = "`id -un`" ]; then
	umask 007
else
	umask 022
fi
```
sets the umask to 0007 for users with a UID greater than 199 and with a username and primary group name that match, and to 0022 for everyone else. (Leading zeros can be omitted.) To set the umask to 0022 for everyone, then create that file with the following content:
```
# Overrides default umask configuration
umask 022
```
## References
- chmod(1)
- chown(1)
- chgrp(1)