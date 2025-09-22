**S**ecurity **E**nhanced **Linux** aims to protect user data from improper use by compromised applications or system services.

File permissions, known as Discretionary Access Control (DAC) control file access for a specific user or group but this do not prevent an authorized user with file access from using a file for an unintended purpose. For example, with write access to a file, other editors or programs can still open and modify a structured data file that is designed for only a specific program to write to, which could result in corruption or a data security issue.

SELinux provides an additional layer of object-based security, which is defined in granular rules, known as Mandatory Access Control (MAC), MAC policies apply to all users and cannot be bypassed for specific users by discretionary configuration settings, not even root.

SELinux consists of application-specific policies that the application's developers define to declare what actions and accesses are allowed for each binary executable, configuration file, and data file that the application uses. This policy is known as a targeted policy, because one policy defines an application's activities. Policies declare the predefined labels that are configured on individual programs, files, and network ports.

SELinux enforces a set of access rules that explicitly define allowed actions between processes and resources. Any action that is not defined in an access rule is not allowed. Because only defined actions are allowed, applications with a poor security design are still protected from malicious use. Applications or services with a targeted policy run in a confined domain, whereas an application without a policy runs unconfined but without any SELinux protection. Individual targeted policies can be disabled to assist with application and security policy development and debugging.
## SELinux concepts and behavior

- SELinux consists of targeted policies that explicitly define allowable actions.
- A policy entry defines a labeled process and a labeled resource that interact.
- The policy states the process type, and the file or port context, by using labels.
- The policy entry defines one process type, one resource label, and the explicit action to allow.
- An action can be a system call, a kernel function, or another specific programming routine.
- If no entry is created for a specific process-resource-action relationship, then the action is denied.
- When an action is denied, the attempt is logged with useful context information.
## Policy Access Rules

Every resource entity, such as a file, process, directory, or port, has a label called an SELinux context. The context label matches a defined SELinux policy rule to allow a process to access the labeled resource. By default, an SELinux policy does not allow any access unless an explicit rule grants access. When no allow rule is defined, all access is disallowed.

SELinux labels have user, role, type, and security level fields. Targeted policy, which is enabled in RHEL by default, defines rules by using the type context. Type context names typically end with _t.

![[Pasted image 20250920143051.png]]

![[Pasted image 20250920161735.png]]

- httpd process is labeled with the **httpd_t** type context.
- Files in the /var/www/html/ directroy are labeled with the **httpd_sys_content_t** type context.
- A policy rule exists which allow **httpd_t** labeled processes to read and write **httpd_sys_content_t** files.

So an apache process would have access to files under /var/www/html/ but not to files under for example /var/tmp/ which are labeled witht he **tmp_t** context, untill there's a specific rule that allows this access.

Rules like `allow httpd_t httpd_sys_content_t:file (read write)` conforms the **SELinux policy**, and they governs all access control decisions. They define what a **subject** (a process or a user) is allowed to do to an **object** (a file, port, or other resource)

Commands like `ps`, `ls`, `cp`, and `mkdir` provides the `-Z` option to manage SELinux contexts.
```
[root@localhost ~]# ps -ZC httpd
LABEL                               PID TTY          TIME CMD
system_u:system_r:httpd_t:s0       2449 ?        00:00:00 httpd
system_u:system_r:httpd_t:s0       2450 ?        00:00:00 httpd
system_u:system_r:httpd_t:s0       2451 ?        00:00:00 httpd
system_u:system_r:httpd_t:s0       2452 ?        00:00:00 httpd
system_u:system_r:httpd_t:s0       2479 ?        00:00:00 httpd

[root@localhost ~]# ls -lZ /var/www/html
total 4
-rw-r--r--. 1 root root unconfined_u:object_r:httpd_sys_content_t:s0 12 Sep 20 16:46 index.html
```


## SELinux configuration

SELinux has the following operational modes:
- Enforcing : SELinux enforces the loaded policies. This mode is the default in RHEL
- Permissive : SELinux loads the policies and is active, but instead of enforcing access control rules, it logs access violations. This mode is helpful for testing and troubleshooting applications and rules.
- Disabled : SELinux is turned off. SELinux violations are not denied or logged. Disabling SELinux is strongly discouraged.

The operational mode can be queried with the `getenforce` command and changed with the `setenforce` command.
```
[root@localhost ~]# getenforce
Enforcing
[root@localhost ~]# setenforce
usage:  setenforce [ Enforcing | Permissive | 1 | 0 ]
[root@localhost ~]# setenforce 0
[root@localhost ~]# getenforce
Permissive
[root@localhost ~]# setenforce Enforcing
[root@localhost ~]# getenforce
Enforcing
```

This mode can also be set at boot time with a kernel parameter `enforcing=1` or `enforcing=0`. 

`selinux=0` and `selinux=1` parameters are also available to disable/enable SELinux.

You should always reboot your system when passing from permissive to enforcing mode so that services that are started in permissive mode are confined in the next boot.

To configure SELinux persistently use `/etc/selinux/config` 
![[Pasted image 20250920170345.png]]

Note that as is stated in the comments of the file, in order to effectively disable SELinux you must do so with a kernel parameter, either manually or using grubby. When SELinux is dissabled in this file the kernel effectively loads the module and later disables SELinux when this file is read.

## File context policy

The file context policy is a set of rules that defines the default security label for files and directories on the filesystem. Selinux uses this file context policy to determine which security label a file/dir must have when created (or when `restorecon` is run).

`/etc/selinux/targeted/contexts/files/` maintains a file-based database with these file context policies.

A file context rule looks like `/var/www(/.*)?  system_u:object_r:httpd_sys_content_t:s0`, this rule assigns the `httpd_sys_content_t` type to all files under the `/var/www` directory. This rule then allows the main SELinux policy to grant the web server (labeled with `httpd_t`) access to that content.

- **The SELinux policy** is about enforcement, it dictated what can happen between labeled objects and subjects. The 
- **The Context policy** is about labeling, dictates how objects get labeled in the first place.
### Initial SELinux context

SELinux maintains a file-based database of file labeling policies in 

With SELinux enabled, all resources (processes, files, ports, etc) are labeled with a SELinux context. New files obtain a default label when their file name matches an existing labeling policy and inherits the parent's label if there's no match.

Policy inheritance, copying and moving files might make a file to be labeled with an unintended context.

Copying files always creates file inodes which attributes, including SELinux context, must be initially set, moving on the other hand foes not tipically creates an inode if the move is done in the same filesystem so the SELinux context is preserved unless you use the `-Z` option.

The SELinux context can be preserved when copying files by using `--preserve=context` which preserves SELinux context, the `-p` option does not include the context.

Consider the following examples:
```
[student@localhost ~]$ ls -d1Z ~/Documents ~/Music /var/www/html
    unconfined_u:object_r:user_home_t:s0 /home/student/Documents
   unconfined_u:object_r:audio_home_t:s0 /home/student/Music
system_u:object_r:httpd_sys_content_t:s0 /var/www/html

[student@localhost ~]$ ls -1Z Documents/
unconfined_u:object_r:user_home_t:s0 file1
unconfined_u:object_r:user_home_t:s0 file2
unconfined_u:object_r:user_home_t:s0 file3
unconfined_u:object_r:user_home_t:s0 file4
unconfined_u:object_r:user_home_t:s0 file5

[student@localhost ~]$ cp Documents/file1 Music/
[student@localhost ~]$ cp -p Documents/file2 Music/
[student@localhost ~]$ cp --preserve=context Documents/file3 Music/
[student@localhost ~]$ mv Documents/file4 Music/
[student@localhost ~]$ mv -Z Documents/file5 Music/
[student@localhost ~]$ ls -1Z Music/
unconfined_u:object_r:audio_home_t:s0 file1
unconfined_u:object_r:audio_home_t:s0 file2
 unconfined_u:object_r:user_home_t:s0 file3
 unconfined_u:object_r:user_home_t:s0 file4
unconfined_u:object_r:audio_home_t:s0 file5

[root@localhost Music]# cp file5 /var/www/html/
[root@localhost Music]# cp -p file4 /var/www/html/
[root@localhost Music]# cp --preserve=context file3 /var/www/html/
[root@localhost Music]# mv file2 /var/www/html/
[root@localhost Music]# mv -Z file1 /var/www/html/

[root@localhost Music]# ls -1Z /var/www/html
unconfined_u:object_r:httpd_sys_content_t:s0 file1
       unconfined_u:object_r:audio_home_t:s0 file2
        unconfined_u:object_r:user_home_t:s0 file3
unconfined_u:object_r:httpd_sys_content_t:s0 file4
unconfined_u:object_r:httpd_sys_content_t:s0 file5
```

After you copy or move a file, verify that it has the appropriate SELinux context and set it correctly if necessary.

### Define SELinux default context policies

`semanage fcontext` displays and modifies the default file context policies.
![[Pasted image 20250920192436.png]]

These rules commonly uses the `(/.*)?` regular expression which simply matches the directory itself, even when empty, and also almost any file name within the directory (recursive)

For exampe the first line defines that the `/var/www`, and any file within, have the `system_u:object_r:httpd_sys_content_t:s0` SELinux context, unless a more specific rule overrides this one.

Then the second rule is more specific so the `/var/www/<any_or_none_directory>/logs/`, and any file within, wont inherit the first rule context but will have `system_u:object_r:httpd_log_t:s0`

The all files field option from the previous example is the default file type that semanage uses when you do not specify one. This option applies to all file types that you can use with semanage. You can get more information from the semanage-fcontext(8) man page.

#### Add a SELinux context policy rule

![[Pasted image 20250920194139.png]]
```
[root@localhost ~]# mkdir /webpages
[root@localhost ~]# ls -1Zd /webpages/
unconfined_u:object_r:default_t:s0 /webpages/
```
Here `/webpages` inherits from the `/.*` rule.

```
[root@localhost ~]# semanage fcontext -a -t httpd_sys_content_t '/webpages(/.*)?'
[root@localhost ~]# touch /webpages/index.html
[root@localhost ~]# ls -1Zd /webpages; ls -1Z /webpages
unconfined_u:object_r:default_t:s0 /webpages
unconfined_u:object_r:default_t:s0 index.html
```
`-a` for add, and `-t` for specifying the type, are used to define a new policy rule, however the policy is not updated, even new files inherit from the old rule. 

`restorecon`  restore file(s) default SELinux security contexts, including those defined with `semanage`
```
[root@localhost ~]# restorecon -RFv /webpages
Relabeled /webpages from unconfined_u:object_r:default_t:s0 to system_u:object_r:httpd_sys_content_t:s0
Relabeled /webpages/index.html from unconfined_u:object_r:default_t:s0 to system_u:object_r:httpd_sys_content_t:s0

[root@localhost ~]# touch /webpages/index2.html
[root@localhost ~]# ls -1Zd /webpages; ls -1Z /webpages
system_u:object_r:httpd_sys_content_t:s0 /webpages
unconfined_u:object_r:httpd_sys_content_t:s0 index2.html
    system_u:object_r:httpd_sys_content_t:s0 index.html
```

`semanage fcontext -lC` will list any local customizations to the default policy.
![[Pasted image 20250920195853.png]]

`chcon` changes the SELinux context directly on files, without referencing the system's SELinux policy. This command is usefull for testing and debugging because **it is temporary**, these changes survive reboots but they'll be replaced by a `restorecon`
```
[root@localhost ~]# chcon -t default_t /webpages/index2.html
[root@localhost ~]# ls -1Z /webpages
      unconfined_u:object_r:default_t:s0 index2.html
system_u:object_r:httpd_sys_content_t:s0 index.html
[root@localhost ~]# systemctl reboot
[root@localhost ~]# Connection to 192.168.122.92 closed by remote host.

[root@localhost ~]# ls -1Z /webpages
      unconfined_u:object_r:default_t:s0 index2.html
system_u:object_r:httpd_sys_content_t:s0 index.html
[root@localhost ~]# restorecon -RFv /webpages/
Relabeled /webpages/index2.html from unconfined_u:object_r:default_t:s0 to system_u:object_r:httpd_sys_content_t:s0
[root@localhost ~]# ls -1Z /webpages
system_u:object_r:httpd_sys_content_t:s0 index2.html
system_u:object_r:httpd_sys_content_t:s0 index.html
```

## SELinux booleans

Applications may include optional application behavior that can be enabled by priviledged users. SELinux booleans enable or disable this optional behavior.

These optional behaviors are application specific and must be discovered and selected for each application. These booleans are documented in each service's SELinux man page. SELinux man pages are identifies by the service name followed by `_selinux` for example `http_selinux`. These pages are provided by the `selinux-policy-doc` package.

`getsebool` list available booleans for the targeted policies on the system and the current status.
```
[root@localhost ~]# getsebool -a | grep httpd | head -5
httpd_anon_write --> off
httpd_builtin_scripting --> on
httpd_can_check_spam --> off
httpd_can_connect_ftp --> off
httpd_can_connect_ldap --> off
```

`setsebool` allow to set a boolean on or off, the `-P` option makes the change persistent, otherwise values are lost after rebooting.

`semanage boolean -l` list booleans from the policy files, it shows the `(current, default)` status (the default tells you the persistence), and a short description. Combining it with the `-C` option it shows booleans with a current setting that is different from the default setting **at boot** it doesn't matter if I change now the default, if **the default at boot time** is different than the current option it will be shown

***
**VERIFY THIS BEHAVIOR THOROUGHLY**
```
[root@localhost ~]# semanage boolean -l | grep httpd_enable_homedirs
httpd_enable_homedirs          (off  ,  off)  Allow httpd to enable homedirs
[root@localhost ~]# setsebool httpd_enable_homedirs on
[root@localhost ~]# semanage boolean -l | grep httpd_enable_homedirs
httpd_enable_homedirs          (on   ,  off)  Allow httpd to enable homedirs
[root@localhost ~]# setsebool -P httpd_enable_homedirs on
[root@localhost ~]# semanage boolean -l | grep httpd_enable_homedirs
httpd_enable_homedirs          (on   ,   on)  Allow httpd to enable homedirs
```
***

## Troubleshooting

SELinux access problems occur when services are implemented incorrectly, or when new applications have incomplete policies.

- Most access denials indicate that SELinux is working correctly by blocking improper actions.
- Evaluating denied actions requires some familiarity with normal, expected service actions.
- The most common SELinux issue is an incorrect context on new, copied, or moved files.
- File contexts can be fixed when an existing policy references their location.
- Optional Boolean policy features are documented in the `_selinux` man pages.
- Implementing Boolean features generally requires setting additional non-SELinux configuration.
- SELinux policies do not replace or circumvent file permissions or access control list restrictions.

When SELinux denies an action, an Access Vector Cache (AVC) message is logged in `/var/log/audit/audit.log`. The SELinux troubleshooting service monitors for AVC events and sends an event summary to `/var/log/messages`
`/var/log/audit/audit.log`:
```
type=AVC msg=audit(1758397090.292:352): avc:  denied  { getattr } for  pid=6941 comm="httpd" path="/custom/index.html" dev="dm-0" ino=16787702 scontext=system_u:system_r:httpd_t:s0 tcontext=system_u:object_r:default_t:s0 tclass=file permissive=0
```
`/var/log/messages`:
```
Sep 20 21:38:14 localhost setroubleshoot[7553]: SELinux is preventing /usr/sbin/httpd from getattr access on the file /custom/index.html. For complete SELinux messages run: sealert -l be37972f-4dac-4f85-82f6-4d8ead3ffc41
```

```
[root@localhost ~]# sealert -l be37972f-4dac-4f85-82f6-4d8ead3ffc41
SELinux is preventing /usr/sbin/httpd from getattr access on the file /custom/index.html.

*****  Plugin catchall_labels (83.8 confidence) suggests   *******************

If you want to allow httpd to have getattr access on the index.html file
Then you need to change the label on /custom/index.html
Do
# semanage fcontext -a -t FILE_TYPE '/custom/index.html'
where FILE_TYPE is one of the following: NetworkManager_dispatcher_chronyc_script_t, NetworkManager_dispatcher_cloud_script_t, httpd_sys_content_t
... output ommited ...
Then execute:
restorecon -v '/custom/index.html'


*****  Plugin catchall (17.1 confidence) suggests   **************************

If you believe that httpd should be allowed getattr access on the index.html file by default.
Then you should report this as a bug.
You can generate a local policy module to allow this access.
Do
allow this access for now by executing:
# ausearch -c 'httpd' --raw | audit2allow -M my-httpd
# semodule -X 300 -i my-httpd.pp


Additional Information:
Source Context                system_u:system_r:httpd_t:s0
Target Context                system_u:object_r:default_t:s0
Target Objects                /custom/index.html [ file ]
Source                        httpd
Source Path                   /usr/sbin/httpd
Port                          <Unknown>
Host                          localhost.localdomain
Source RPM Packages           httpd-core-2.4.62-4.el9_6.4.x86_64
Target RPM Packages
SELinux Policy RPM            selinux-policy-targeted-38.1.53-5.el9_6.noarch
Local Policy RPM              selinux-policy-targeted-38.1.53-5.el9_6.noarch
Selinux Enabled               True
Policy Type                   targeted
Enforcing Mode                Enforcing
Host Name                     localhost.localdomain
Platform                      Linux localhost.localdomain
                              5.14.0-570.44.1.el9_6.x86_64 #1 SMP
                              PREEMPT_DYNAMIC Tue Sep 9 05:17:30 EDT 2025 x86_64
                              x86_64
Alert Count                   6
First Seen                    2025-09-20 21:34:03 CEST
Last Seen                     2025-09-20 21:38:10 CEST
Local ID                      be37972f-4dac-4f85-82f6-4d8ead3ffc41

Raw Audit Messages
type=AVC msg=audit(1758397090.292:352): avc:  denied  { getattr } for  pid=6941 comm="httpd" path="/custom/index.html" dev="dm-0" ino=16787702 scontext=system_u:system_r:httpd_t:s0 tcontext=system_u:object_r:default_t:s0 tclass=file permissive=0


type=SYSCALL msg=audit(1758397090.292:352): arch=x86_64 syscall=newfstatat success=no exit=EACCES a0=ffffff9c a1=7f8de4041330 a2=7f8de17f97c0 a3=100 items=0 ppid=6939 pid=6941 auid=4294967295 uid=48 gid=48 euid=48 suid=48 fsuid=48 egid=48 sgid=48 fsgid=48 tty=(none) ses=4294967295 comm=httpd exe=/usr/sbin/httpd subj=system_u:system_r:httpd_t:s0 key=(null)

Hash: httpd,httpd_t,default_t,file,getattr
```

The `sealert` output includes a confidence rating which indicates the level of confidence that the given advice will mitigate the denial, however the advice might not be appropiate.

`ausearch` can be used to search for AVC events in `/var/log/audit/audit.log`, `-m` specifies the message type and `-ts` provides a time hint such as recent

```
[root@localhost ~]# ausearch -m AVC -ts recent
----
time->Sat Sep 20 21:38:10 2025
type=PROCTITLE msg=audit(1758397090.292:351): proctitle=2F7573722F7362696E2F6874747064002D44464F524547524F554E44
type=SYSCALL msg=audit(1758397090.292:351): arch=c000003e syscall=262 success=no exit=-13 a0=ffffff9c a1=7f8de4041260 a2=7f8de17f97c0 a3=0 items=0 ppid=6939 pid=6941 auid=4294967295 uid=48 gid=48 euid=48 suid=48 fsuid=48 egid=48 sgid=48 fsgid=48 tty=(none) ses=4294967295 comm="httpd" exe="/usr/sbin/httpd" subj=system_u:system_r:httpd_t:s0 key=(null)
type=AVC msg=audit(1758397090.292:351): avc:  denied  { getattr } for  pid=6941 comm="httpd" path="/custom/index.html" dev="dm-0" ino=16787702 scontext=system_u:system_r:httpd_t:s0 tcontext=system_u:object_r:default_t:s0 tclass=file permissive=0
----
time->Sat Sep 20 21:38:10 2025
type=PROCTITLE msg=audit(1758397090.292:352): proctitle=2F7573722F7362696E2F6874747064002D44464F524547524F554E44
type=SYSCALL msg=audit(1758397090.292:352): arch=c000003e syscall=262 success=no exit=-13 a0=ffffff9c a1=7f8de4041330 a2=7f8de17f97c0 a3=100 items=0 ppid=6939 pid=6941 auid=4294967295 uid=48 gid=48 euid=48 suid=48 fsuid=48 egid=48 sgid=48 fsgid=48 tty=(none) ses=4294967295 comm="httpd" exe="/usr/sbin/httpd" subj=system_u:system_r:httpd_t:s0 key=(null)
type=AVC msg=audit(1758397090.292:352): avc:  denied  { getattr } for  pid=6941 comm="httpd" path="/custom/index.html" dev="dm-0" ino=16787702 scontext=system_u:system_r:httpd_t:s0 tcontext=system_u:object_r:default_t:s0 tclass=file permissive=0
```
## References
- getenforce(8)
- setenforce(8)
- selinux_config(5)