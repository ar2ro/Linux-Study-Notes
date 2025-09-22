
Checkout [Register Systems for Red Hat Support](file:///home/ar2ro/Documents/study/linux/RH199_RHCSA_Rapid_Track_en_9.3/software.xhtml#software-register-lecture)

**This is incomplete**
***

## DNF

`rpm` is a low-level command used to install packages but it's not designed to work with package repositories or to resolve dependencies.

dnf improves rpm-based software installation and updates, `dnf` can install, update, remove and get information about software packages and their dependencies.

### Find software

`dnf list` prints installed (present in the RPMDB) and available (present in a repository that DNF knows about)
![[Pasted image 20250921114916.png]]

`dnf search` lists packages by keywords that are in the name and summary field, to also search in the description field use `all`
```
[root@localhost ~]# dnf search 'web server'
Updating Subscription Management repositories.

This system is registered with an entitlement server, but is not receiving updates. You can use subscription-manager to assign subscriptions.

Last metadata expiration check: 1:09:10 ago on Sun 21 Sep 2025 10:44:18 AM CEST.
=========================================== Summary Matched: web server ===========================================
libcurl.x86_64 : A library for getting files from web servers
libcurl.i686 : A library for getting files from web servers
nginx.x86_64 : A high performance web server and reverse proxy server
pcp-pmda-weblog.x86_64 : Performance Co-Pilot (PCP) metrics from web server logs
python3-tornado.x86_64 : Scalable, non-blocking web server and tools
```

```
[root@localhost ~]# dnf search all 'web server'
Updating Subscription Management repositories.

This system is registered with an entitlement server, but is not receiving updates. You can use subscription-manager to assign subscriptions.

Last metadata expiration check: 1:09:39 ago on Sun 21 Sep 2025 10:44:18 AM CEST.
==================================== Summary & Description Matched: web server ====================================
nginx.x86_64 : A high performance web server and reverse proxy server
pcp-pmda-weblog.x86_64 : Performance Co-Pilot (PCP) metrics from web server logs
python3-tornado.x86_64 : Scalable, non-blocking web server and tools
=========================================== Summary Matched: web server ===========================================
libcurl.x86_64 : A library for getting files from web servers
libcurl.i686 : A library for getting files from web servers
========================================= Description Matched: web server =========================================
freeradius.x86_64 : High-performance and highly configurable free RADIUS server
git-instaweb.noarch : Repository browser in gitweb
http-parser.i686 : HTTP request/response parser for C
http-parser.x86_64 : HTTP request/response parser for C
httpd.x86_64 : Apache HTTP Server
mod_auth_openidc.x86_64 : OpenID Connect auth module for Apache HTTP Server
```

`dnf info` prints detailed information about a package
```
[root@localhost ~]# dnf info httpd
Installed Packages
Name         : httpd
Version      : 2.4.62
Release      : 4.el9_6.4
Architecture : x86_64
Size         : 59 k
Source       : httpd-2.4.62-4.el9_6.4.src.rpm
Repository   : @System
From repo    : rhel-9-for-x86_64-appstream-rpms
Summary      : Apache HTTP Server
URL          : https://httpd.apache.org/
License      : ASL 2.0
Description  : The Apache HTTP Server is a powerful, efficient, and extensible
             : web server.
```

`dnf provides <search>` displays packages that provides the search value it may be a package or a path
```
[root@localhost ~]# dnf provides httpd
httpd-2.4.51-7.el9_0.x86_64 : Apache HTTP Server
Repo        : rhel-9-for-x86_64-appstream-rpms
Matched from:
Provide    : httpd = 2.4.51-7.el9_0


[root@localhost ~]# dnf provides /var/www
httpd-filesystem-2.4.51-7.el9_0.noarch : The basic directory layout for the Apache HTTP Server
Repo        : rhel-9-for-x86_64-appstream-rpms
Matched from:
Filename    : /var/www
```

### DNF groups

Groups are collections of related software that are installed together. There are two kinds of package groups:
- Regular groups: Collections of packages
- Environment groups: Collections of regular groups

