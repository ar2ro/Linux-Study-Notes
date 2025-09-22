
The **crond** daemon handles recurring jobs scheduled to run repeatedly. Each user has a personal crontab file, crond reads all of these files and a set of system-wide files.

If a scheduled job is not written to use redirection, crond emails any generated output or errors to the job owner.

`crontab` is used to manage scheduled jobs:
- `-l` List the jobs for the current user
- `-r` Remove all jobs for the current user
- `-e` Edit jobs for the current user
- `filename` Remove all jobs, and replace them with jobs defined in `filename`, uses stdin if no file is specified.
- `-u` Allows a priviliged user to manage jobs for another user
## Creating jobs

![[Pasted image 20250921080852.png]]
- For user's crontab the `user-name` field is not used
- The `*` character includes every possible instance of the field.
- For days of the week 0 and 7 means sunday
- Ranges can be specified with `x-y`
- Lists can be specified with `x,y`, lists can also include ranges like `5,10-13,17`
- Intervals are indicated with `*/x` for example `*/7` in the minutes colum runs a job every seven minutes
- For month and days of the week a 3-letter abbreviation can be used `Mon, Tue, Jan, Feb`

If a range specified for the hours, all hours within that range will match, for example: `*/5 9-16 * Jul 5 echo "Chime"`
This will run every five minutes between 09:00 and 16:55

If the command field contains an unescaped `%` character, this is treated as a newline character and everything after it passes to the command as stdin.

There may be environment variables declarations inside the crontab file, with a `NAME=value` format, these affects all lines after the line where they're declared. Standard variable settings include `SHELL` and `MAILTO`

***

**NOTE:** `crontab` should never be used to manage system jobs. System jobs should run from system accounts rather than from user accounts and they're scheduled with system-wide crontab files instead of with the `crontab` command.

Entries in the system-wide crontab files are similar to the user's crontab entries but they have an extra field to specify the user that runs the command.

System jobs are defined in `/etc/crontab` however this file should not be edited directly, both, packages and administrators requiring recurring system jobs should create custom crontab files inside the `/etc/cron.d` directory to prevent overrides to `/etc/crontab`.
```
[root@localhost etc]# ls -l | grep cron
-rw-r--r--.  1 root root       541 Jun 20 14:23 anacrontab
drwxr-xr-x.  2 root root        21 Jun 20 14:23 cron.d
drwxr-xr-x.  2 root root         6 Mar 23  2022 cron.daily
-rw-r--r--.  1 root root         0 Jun 20 14:23 cron.deny
drwxr-xr-x.  2 root root        22 Sep 20 20:30 cron.hourly
drwxr-xr-x.  2 root root         6 Mar 23  2022 cron.monthly
-rw-r--r--.  1 root root       451 Mar 23  2022 crontab
drwxr-xr-x.  2 root root         6 Mar 23  2022 cron.weekly
```

`/etc/cron.{daily,hourly,monthly,weekly}` are repositories for scripts to run every hour, day, week, and month. These directories contain executable shell scripts, not crontab files.

## Ensure job execution

`/etc/anacrontab` ensures that scheduled jobs always rin and are not skipped accidentally because the system was turned off or hibernated, instead the job is launched when the system becomes ready. A delay might occur before the job starts, if specified in the `Delay in minutes` parameter in `/etc/anacrontab`

```
[root@localhost etc]# cat anacrontab
# /etc/anacrontab: configuration file for anacron

# See anacron(8) and anacrontab(5) for details.

SHELL=/bin/sh
PATH=/sbin:/bin:/usr/sbin:/usr/bin
MAILTO=root
# the maximal random delay added to the base delay of the jobs
RANDOM_DELAY=45
# the jobs will be started during the following hours only
START_HOURS_RANGE=3-22

#period in days   delay in minutes   job-identifier   command
1       5       cron.daily              nice run-parts /etc/cron.daily
7       25      cron.weekly             nice run-parts /etc/cron.weekly
@monthly 45     cron.monthly            nice run-parts /etc/cron.monthly
```
- **period in days**: Defines interval in days for the job to run. `1` executes the job daily, `7` executes it weekly, and so on. This field also accept macro values like `@weekly` or `@monthly`
- **delay in minutes**: crond must wait "x" minutes before it starts the job.
- **job identifier**: Identifies the unique name of the job in the log messages.
- **command**: The command to be executed.

**NOTE:** the `START_HOURS_RANGE` variable specifies the time interval for the jobs to run, when a job does not run within this time interval on a particular day, it must wait until the next day for execution.

Files in  `/var/spool/anacron` determine the daily, weekly and monthly jobs, when **crond** starts a job from `/etc/anacrontab`, it updates the timestamps of those files, which can be used to determine the last time that the job executed.
```
[root@localhost ~]# ls -l /var/spool/anacron/*
-rw-------. 1 root root 9 Sep 21 07:47 /var/spool/anacron/cron.daily
-rw-------. 1 root root 9 Sep 20 22:24 /var/spool/anacron/cron.monthly
-rw-------. 1 root root 9 Sep 20 22:04 /var/spool/anacron/cron.weekly

[root@localhost ~]# cat /var/spool/anacron/*
20250921
20250920
20250920
```

## Systemd timer

I don't understand this, [check it out here](file:///home/ar2ro/Documents/study/linux/RH199_RHCSA_Rapid_Track_en_9.3/scheduling.xhtml#schedulingsystem-_systemd_timer) and then [this](file:///home/ar2ro/Documents/study/linux/RH199_RHCSA_Rapid_Track_en_9.3/scheduling.xhtml#scheduling-tempfiles-lecture)

