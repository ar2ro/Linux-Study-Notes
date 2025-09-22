
Each user has an entry in the `/etc/shadow` file which only the root user can read. Each entry has nine colon-separated fields.
```
student:$6$rounds=100000$e7RpSexzeXNwbt7g$2ePGHCuxqPKucYunxKt.UDSW4r2fiXfVMaNiA.kHPJyHTprEK1Y2d3KayNVXAE5JeQYG9zKxYzoCEc93HSFY8/:20349:0:99999:7:::
```

1. Username
2. Criptographically hashed user password
3. Days from epoch (1970-01-01UTC) when the password was last changed.
4. Minimum days since last password change before user can change it again.
5. Maximum days without password change before the password expires. An empty field means password never expires.
6. The number of days ahead to warn the user that their password will expire.
7. The number of days without activity, starting with the day that the password expired, before the account is automatically locked.
8. The day when the account expires in days since the epoch. An empty field means that the account never expires.
9. Empty field, reserved for future use.

The second field, the hashed password, stores three or four pieces of information separated by a dollar sign:
`$6$rounds=100000$e7RpSexzeXNwbt7g$2ePGHCuxqPKucYunxKt.UDSW4r2fiXfVMaNiA.kHPJyHTprEK1Y2d3KayNVXAE5JeQYG9zKxYzoCEc93HSFY8/`
1. `$6$` Identifies the hashing algorithm. For example, `$1$` is for MD5, `$2a$` is for Blowfish, `$2y$` is for a variant of Blowfish, `$5$` is for SHA-256, and `$6$` is for SHA-512.
2. `rounds=100000`: This is an optional **parameter** for the algorithm. In this case, it specifies the number of rounds the hashing function should perform, which increases the computational cost for an attacker trying to crack the password.
3. `$e7RpSexzeXNwbt7g` This is the **salt**, a random string added to the password before hashing to make it unique and prevent dictionary attacks and pre-computation attacks like rainbow table lookups, making each hashed password unique even if two users have the same password.
4. `$2eP....SFY8/` This is the **hashed password**. It's the final, encrypted string that represents the password after being combined with the salt and processed by the hashing algorithm.

When a user tries to log in, the system takes the password they entered, combines it with the salt stored in `/etc/shadow`, and then hashes it using the specified algorithm. The resulting hash is then compared to the stored hashed password. This method enables the system to determine whether the user typed the correct password without storing that password in a usable form for logging in.

### Password aging

![[Pasted image 20250918143200.png]]

`chage` "change age" is used to implement password aging policy.
An example of implementing the diagram using the `chage` command
```
# chage -d 0 -m 0 -M 90 -W 7 -I 14 dev
```

`-d 0` is used to force a password change in the next login

The expiration date is set with the `-E` option which set the date or number of days since epoch on which the user's account will no longer be accessible. The can be expressed in the format YYYY-MM-DD (or the format more commonly used in your area). A user whose account is locked must contact the system administrator before being able to use the system again.

For example the following can be used to set an account to expire in 180 days:
`chage -E $(date -d +180days +%Y-%m-%d)`

The `-l` option allows to display the password aging policy for a given user
```
[root@localhost ~]# chage -l dev  
Last password change                                    : Sep 18, 2025  
Password expires                                        : Dec 17, 2025  
Password inactive                                       : Dec 31, 2025  
Account expires                                         : never  
Minimum number of days between password change          : 0  
Maximum number of days between password change          : 90  
Number of days of warning before password expires       : 7
```

Default password aging options are defined in `/etc/logins.defs` with the options
- `PASS_MAX_DAYS`
- `PASS_MIN_DAYS`
- `PASS_WARN_AGE`
### Locking an account

The `-L` option used with `usermod` puts a `!` infront of the encrypted password in the `/etc/passwords` file effectively disabling the password.
```
[root@localhost ~]# usermod -L dev
[root@localhost .ssh]# cat /etc/shadow | grep dev
dev:!$6$rounds=100000$wPSD9WMsyUVF7XYV$vB0WMfX2H1Dx3/8L6teUoLKZFMDIHmj.8wO2aNGzSSyh8SpO3j6Bhe8tlrMEFPPrjD0iLDA8VJ4GYzMEYRyLH1:20350:0:90:7:14::
```

`-L` only disables the password, the user could still login using ssh keys
```
~ ► ssh dev@192.168.122.92
dev@192.168.122.92's password:
Permission denied, please try again

~ ► ssh -i .ssh/insecure dev@192.168.122.92
Last login: Sat Sep 20 13:40:02 2025 from 192.168.122.1
[dev@localhost ~]$
```

The `-U` option can later be used to unlock the password, removing the `!` on `/etc/shadow`

In order to effectively lock the account you should set an expire date with the `-e` option which also accepts days from epoch or YYYY-MM-DD format. An input of `-1` or an empty string will blank the account expiration field in `/etc/shadow` so the account will be available with no date limit. Insteat, a value of `1` will lock the account (not even ssh logins will be available)
```
[root@localhost .ssh]# usermod -e 0 dev
[root@localhost .ssh]# cat /etc/shadow | grep dev
dev:$6$rounds=100000$wPSD9WMsyUVF7XYV$vB0WMfX2H1Dx3/8L6teUoLKZFMDIHmj.8wO2aNGzSSyh8SpO3j6Bhe8tlrMEFPPrjD0iLDA8VJ4GYzMEYRyLH1:20350:0:90:7:14:0:
[root@localhost .ssh]#
```

```
~ ► ssh dev@192.168.122.92
dev@192.168.122.92's password:
Your account has expired; please contact your system administrator.
Connection closed by 192.168.122.92 port 22

~ ► ssh -i .ssh/insecure dev@192.168.122.92
Your account has expired; please contact your system administrator.
Connection closed by 192.168.122.92 port 22
```

It's usefull to set a future date for an employee with leaving date:
`[root@localhost ~]# usermod -L -e 2026-08-10 dev`

## References

- chage(1)
- usermod(8)
- shadow(5)
- crypt(3)
- login.defs(5)