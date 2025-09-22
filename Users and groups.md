## Users

- Every file has a particular user as its owner, file ownership enforces access control for users of the files.
- Every process (running program) on the system runs as a particular user, which determines the files and directories that are accessible to that process

RHEL uses specific UID numbers and ranges of numbers for specific purposes

| UID range | User type                                                                                                                                          |
| --------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| 0         | Superuser (root). Administers the system with full system access.                                                                                  |
| 1-200     | System accounts that are statically assigned to system processes.                                                                                  |
| 201-999   | System processes that do not own files on this system. Sowftware that requires an unpriviledged UID is dinamically assigned an UID from this pool. |
| 1000+     | Regular, unprivilidged users.                                                                                                                      |
**Note:** A system user is used by a process or daemon which needs a non-priviledged account to secure their files and other resources from each other and from regular users. These accounts are not intended to log in interactively to the system. A main server might require an account to store mail and password for the user to authenticate with a mail client to retrieve mail, such user does not need to log in directly to the system so a nologin shell is specified:
`colord:x:109:113:colord colour management daemon:/var/lib/colord:/usr/sbin/nologin`

If such an user attempts to login in to the system directly, the nologin shell closes the connection. The nologin shell prevents interactive use of the system, but does not prevent all access. Users might be able to authenticate and upload or retrieve files through applications such as web applications, file transfer programs, or mail readers if they use the user's password for authentication.

Local user information is stored in `/etc/passwd` 
```
$ cat /etc/passwd
...output omitted...
ar2ro:x:1000:1000:Arturo,,,:/home/ar2ro:/bin/bash  
libvirt-qemu:x:64055:993:Libvirt Qemu:/var/lib/libvirt:/usr/sbin/nologin
```
Each line contains 7 fields separated by `:`
1. Username - `ar2ro`
2. Encripted password (historically, now a placeholder) - `x`
3. UID - `1000`
4. GID - `1000`
5. Brief comment-description of the user - `Arturo`
6. Home directory (initial working directory when the login shell starts) - `/home/ar2ro`
7. The default shell program ran at login, the `/sbin/nologin` is used to disallow interactive logins.
### User management

#### Create users

`useradd username` creates the **username** user, with a home directory and a private group also called **username**. A password is not set at this point, and the user cannot login until a pasword is set

`passwd username` can be used as root to assign the password to the user, the `-d 0` option forces the user to change it on the first login. The root can set a password to any value even if it does not meet the criteria.

`/etc/login.defs` contains default options for user accounts, which affect only newly created user accounts. A change to this file does not affect existing users. Most useful options are: 
```
#  
# Password aging controls:  
#  
#       PASS_MAX_DAYS   Maximum number of days a password may be used.  
#       PASS_MIN_DAYS   Minimum number of days allowed between password changes.  
#       PASS_WARN_AGE   Number of days warning given before a password expires.  
#  
PASS_MAX_DAYS   99999  
PASS_MIN_DAYS   0  
PASS_WARN_AGE   7  
  
#  
# Min/max values for automatic uid selection in useradd(8)  
#  
UID_MIN                  1000  
UID_MAX                 60000  
# System accounts  
#SYS_UID_MIN              101  
#SYS_UID_MAX              999  
# Extra per user uids  
SUB_UID_MIN                100000  
SUB_UID_MAX             600100000  
SUB_UID_COUNT               65536  
  
#  
# Min/max values for automatic gid selection in groupadd(8)  
#  
GID_MIN                  1000  
GID_MAX                 60000  
# System accounts  
#SYS_GID_MIN              101  
#SYS_GID_MAX              999  
# Extra per user group ids  
SUB_GID_MIN                100000  
SUB_GID_MAX             600100000  
SUB_GID_COUNT               65536
```

#### Modify existing users

`usermod` is used to modify existing users, most of the `useradd` options can also be used with `usermod`

![[Pasted image 20250917084909.png]]
![[Pasted image 20250917084927.png]]

#### Delete users

`userdel username` removes **username** from `/etc/passwd`, but leaves the user's home directory intact. The `-r` option can be used to delete the home directory.

When the home directory is not deleted, an unassigned UID owns the user's files. If another user is created and it gets assigned the deleted user's UID, then the new account owns those files, which is a security risk.
```
[root@localhost ~]# useradd user01
[root@localhost ~]# su -c "touch /home/user01/u-01-file" user01
[root@localhost ~]# ls -la /home/user01/
...output omitted...
-rw-r--r--. 1 user01 user01   0 Sep 18 08:51 u-01-file

[root@localhost ~]# userdel user01
[root@localhost ~]# ls -la /home/user01/
...output omitted...
-rw-r--r--. 1 1001 1001   0 Sep 18 08:51 u-01-file

[root@localhost ~]# useradd -u 1001 user02
[root@localhost ~]# ls -la /home/user01/
...output omitted...
-rw-r--r--. 1 user02 user02   0 Sep 18 08:51 u-01-file
```

Even if the home directory is deleted, the user may have created files in another shared directories, so simply removing the home directory is usually not enough, that's why, tipically, organization security policies disallow deleting user accounts and instead locking them from being used, to avoid this scenario.

Another way to ensure all user's files are deleted is to perform a `find` command to search for files/dirs for which no user corresponds to file's numeric user ID and then remove them:
```
[root@localhost ~]# userdel user02
[root@localhost ~]# find / -nouser
/tmp/u-02-file
/var/spool/mail/user01
/var/spool/mail/user02
/home/user01
/home/user01/.bashrc
/home/user01/u-01-file
/home/user02
/home/user02/.bashrc
```
### Switch user accounts

`su [user]` allows to switch to a different user account, if no user is specified runs an interactive shell as root (if root has a password).

#### `-, -l, --login` option
 Start the shell as a login shell with an environment similar to a real login:
- clears all the environment variables except `TERM` and variables specified by `--whitelist-environment`
- initializes the environment variables `HOME`, `SHELL`, `USER`, `LOGNAME`, and `PATH`
- changes to the target user’s home directory
- sets `argv[0]` of the shell to `-` in order to make the shell a login shell

It's said that the `-` option generates a login shell while when not using it a non-login shell is used, this is different to the nologin shell defined for system users on the `/etc/passwd` file which prevents any logins and interactive access.
- Login shell: Simulates a full login process, sourcing login scripts like `.bash_profile`,  and `.profile`
- Non-login shell: Just switches the UID but keeps much of the current environment, does not source login scripts and stays in the current directory

Basically a `non-login` shell in the `su` context is a shell that doesn't go through the full login initialization process.

If no **user** is specified in `su` an interactive shell is run as root, unless the root acount is locked for login, in this case, `sudo -i` opens a login shell as root and asks for the password of the current user instead of the root password (current user must be configured in the sudoers file)

![[Pasted image 20250917075131.png]]

```
[student@localhost ~]$ su user1
Password:
[user1@localhost student]$ touch /home/user1/file1
[user1@localhost student]$ exit
exit
## Lines logged in /var/log/secure
Sep 18 10:26:45 localhost su[2575]: pam_unix(su:session): session opened for user user1(uid=1001) by student(uid=1000)
Sep 18 10:27:11 localhost su[2575]: pam_unix(su:session): session closed for user user1
####

[student@localhost ~]$ su - user1
Password:
[user1@localhost ~]$ touch file2
[user1@localhost ~]$ rm file1
[user1@localhost ~]$ ls
file2
[user1@localhost ~]$ exit
logout
## Lines logged in /var/log/secure
Sep 18 10:27:58 localhost su[2608]: pam_unix(su-l:session): session opened for user user1(uid=1001) by student(uid=1000)
Sep 18 10:28:18 localhost su[2608]: pam_unix(su-l:session): session closed for user user1
####

[student@localhost ~]$ sudo -u user1 rm /home/user1/file2
## Lines logged in /var/log/secure
Sep 18 10:29:08 localhost sudo[2648]: student : TTY=pts/0 ; PWD=/home/student ; USER=user1 ; COMMAND=/bin/rm /home/user1/file2
Sep 18 10:29:08 localhost sudo[2648]: pam_unix(sudo:session): session opened for user user1(uid=1001) by student(uid=1000)
Sep 18 10:29:08 localhost sudo[2648]: pam_unix(sudo:session): session closed for user user1
####

[student@localhost ~]$ sudo -i
[root@localhost ~]# userdel user1
[root@localhost ~]# rm -rf /home/user1/
## Lines logged in /var/log/secure
Sep 18 10:29:49 localhost sudo[2652]: student : TTY=pts/0 ; PWD=/root ; USER=root ; COMMAND=/bin/bash
Sep 18 10:29:49 localhost sudo[2652]: pam_unix(sudo-i:session): session opened for user root(uid=0) by student(uid=1000)
Sep 18 10:29:58 localhost userdel[2683]: delete user 'user1'
Sep 18 10:29:58 localhost userdel[2683]: removed group 'user1' owned by 'user1'
Sep 18 10:29:58 localhost userdel[2683]: removed shadow group 'user1' owned by 'user1'
```

### Configure sudo

`/etc/sudoers` is the file used to configure the sudo front-end, `sudo` can be configured to allow specific users to run any command as some other user or only some commands as that user.

`/etc/sudoers` should only be edited using the `visudo` command, this is to avoid problems if multiple administrators try to edit the file at the same time, `visudo` also validates the file to ensure there are no syntax errors.

`/etc/sudoers` contains multiple example lines, a line looks like this:
```
# The format is:
# user/group HOSTS=(RUNAS) COMMANDS

%wheels   ALL=(ALL:ALL) ALL
```
- `%wheel` user or group(% appended) that the rule applies to.
- `ALL=(ALL:ALL)`
  - `ALL=` on any host with this file
  - `ALL:` Users in the wheel group can run commands as any other user
  - `:ALL` Users in the wheel group can run commands as any other group
  - `ALL:ALL` says the specified user:group can run commands as any other user (the second ALL) and as any other group on the system.
- `ALL` The final one, specifies that users in the wheel group can run any command. This can be replaced by a list of allowed commands.
***
**Historical note on the usage of the first ALL**
Back when networks were managed differently, you might have:
- Shared NFS home directories across multiple machines
- The same sudoers file deployed to many servers
- Different security policies for different types of machines

You could have rules like:
```
%wheel  webservers=(www-data) ALL
%wheel  databases=(postgres) ALL  
%wheel  ALL=(ALL:ALL) ALL
```

This let you maintain one sudoers file but have different permissions based on hostname/host groups.

**Modern alternatives and practices**

**Host aliases** (still used):
```
Host_Alias WEBSERVERS = web1, web2, web3
Host_Alias DATABASES = db1, db2

%wheel  WEBSERVERS=(www-data) /usr/bin/systemctl
%wheel  DATABASES=(postgres) /usr/bin/pg_ctl
```

**More common modern approaches:**

- **Configuration management** (Ansible, Puppet, Chef) - deploy different sudoers files per machine type
- **Centralized authentication** (LDAP, Active Directory) with host-based access controls
- **Container/cloud paradigm** - less emphasis on persistent user accounts across multiple traditional servers

Today, most people just use `ALL` because:
1. Each server often has its own specific sudoers configuration
2. It's simpler than maintaining host groups
3. Modern infrastructure is more ephemeral and automated

So while the host field was quite useful in traditional Unix environments, it's largely historical in modern setups where each machine tends to have its own tailored configuration.
***

`/etc/sudoers` file contains the following line: `@includedir /etc/sudoers.d`. This means it includes the contents of any files in the `/etc/sudoers.d` directory so it's common and best practice to create and remove files in this directory to configure access for users and groups.

The following line in `/etc/sudores.d/games` would enable users in the **dev** user to run the `id` command as the **operator** user
```
dev ALL=(operator) NOPASSWD: /bin/id
```
`NOPASSWD` allows the user to run the command without entering their password. Although obvious security risks apply to granting this level of access to a user or group, system administrators often use this approach with cloud instances, virtual machines, and provisioning systems for configuring servers. You must protect the account with this access and require SSH public-key authentication for a user on a remote system to access it at all.

```
[root@localhost ~]# cat /etc/sudoers.d/dev
dev ALL=(operator) /bin/id

[dev@localhost ~]$ sudo -u operator id
[sudo] password for dev:
uid=11(operator) gid=0(root) groups=0(root) 
context=unconfined_u:unconfined_r:unconfined_t:s0-s0:c0.c1023

[dev@localhost ~]$ sudo -u operator ls
Sorry, user dev is not allowed to execute '/bin/ls' as operator on localhost.localdomain.
```

```
[root@localhost ~]# cat /etc/sudoers.d/dev
dev ALL=(operator) NOPASSWD: /bin/id

[dev@localhost ~]$ sudo -u operator id
uid=11(operator) gid=0(root) groups=0(root) context=unconfined_u:unconfined_r:unconfined_t:s0-s0:c0.c1023
```

## Groups

Groups are collection of users that share access to files and other system resources. 

`/etc/group` stores local suplementary group information but not primary groups which are stored in `/etc/passwd`
```
$ cat /etc/group
...output omitted...
group01:x:10000:user01,user02,user03
```
Each line contains 4 fields separated by `:`
1. Name for this group.
2. Obsolete group password field; it is now a placeholder.
3. The GID number for this group
4. A list of users that are members of this group as a supplementary group.
### Adding groups
`groupadd` is used to create groups, the option `-p` specifies a GID but if not used, the next available GID fom the range specified in the `/etc/login.defs` (GID_MIN - GID_MAX) is used, by default, the assigned GID will be greater than any other existing GIDs, even ig a lower value becomes available.

Because of the automatic creation of user private groups (GID 1000+), some administrators set aside a separate range of GIDs for creating supplementary groups for other purposes. However, this extra management is unnecessary, because a user's UID and primary GID do not need to be the same number.

The `-r` option creates system groups, their available GIDs are defined by SYS_GID_MIN and SYS_GUID_MAX on `/etc/login.defs`

### Modifying groups

`groupmod` is used to change the properties of an existing group.
- `-n` specifies a new name
- `-g` specifies a new GID

### Deleting groups

`groupdel` is used to remove groups, however you cannot remove a group that is the primary group of an existing user, and just as with `userdel` you should ensure first that you locate files that the group owns.

### Primary vs Supplementary groups

A user can belong to only one primary group at a time, this group is visible on the `/etc/passwd` file.

In contrast, users can belong to as many supplementary groups as necessary, this subscription is visible on `/etc/group`

There's no difference between primary and supplementary groups for file permissions, if the user belongs to any group that is assigned access to specific files, the user has access to those files.

The only distinction between primary and supplementary groups is noticed in file creation, where the primary group is used as the new file's group owner unless command options override it.
#### Change user's primary group

The primary group of an user can be changed permanently with `usermod -g` 
```
[student@localhost ~]$ id -g
1000
[student@localhost ~]$ sudo usermod -g collaborate student
[student@localhost ~]$ id -g
1000
[student@localhost ~]$ cat /etc/passwd | grep student
student:x:1000:1003:student:/home/student:/bin/bash
```
A new login has to be done in order to see the updated group
```
[student@localhost ~]$ su - student
Password:
[student@localhost ~]$ id -g
1003
```

It can also be changed temporarily with the `newgrp` command which executes a new shell process with the specified group ID.
```
[student@localhost ~]$ echo $SHLVL ", " $(id -g)
1 ,  1000
[student@localhost ~]$ bash
[student@localhost ~]$ echo $SHLVL ", " $(id -g)
2 ,  1000
[student@localhost ~]$ newgrp collaborate
[student@localhost ~]$ echo $SHLVL ", " $(id -g)
3 ,  1003
[student@localhost ~]$ man newgrp
```
The new shell replaces the `newgrp` process in the process tree. This is a crucial distinction. It's not a child process of `newgrp` in the traditional sense; it's an **exec** call, meaning the new shell process takes over the old process's ID and environment.

## Related commands
- id: show information about a user
- su: change user
- sudo
- id(1), passwd(5), and group(5) man pages
- su(1), sudo(8), visudo(8), and sudoers(5) man pages
- useradd(8), usermod(8), and userdel(8) man pages