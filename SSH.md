
When you log in to your account on a remote server, the remote server uses your public key to encrypt a challenge message and send it to your SSH client. Your SSH client must then prove that it can decrypt this message, which demonstrates that you have the associated private key.

Key pairs are generated with the `ssh-keygen` command, the default permissions are 600 and 644 for the private and public keys.
```
$ ssh-keygen
Generating public/private rsa key pair.
Enter file in which to save the key (/home/student/.ssh/id_rsa):
Created directory '/home/student/.ssh'.
Enter passphrase (empty for no passphrase):
Enter same passphrase again:
Your identification has been saved in /home/student/.ssh/id_rsa
Your public key has been saved in /home/student/.ssh/id_rsa.pub
The key fingerprint is:
SHA256:LxzfM29psaYXzboya4ahbRZtggmvQKiEiLBnwYMbRhg student@localhost.localdomain
The key's randomart image is:
+---[RSA 3072]----+
|E=               |
|=.+              |
|*+ +             |
|*.+ . .          |
|.+ .   oSo .   o |
|.   .  .+++.o o o|
|     . .ooo*+  * |
|      . ..= =+O  |
|         o ooXo. |
+----[SHA256]-----+
$ ls -l .ssh
total 8
-rw-------. 1 student student 2622 Sep 15 08:02 id_rsa
-rw-r--r--. 1 student student  583 Sep 15 08:02 id_rsa.pub
```

`Enter passphrase (empty for no passphrase):` A passphrase could be used to encrypt the private key. The passphrase is used locally to decrypt your private key before use, unlike the password which must be sent in clear text across the network for use.

The `ssh-copy-id` command can be used to copy the public key to remote systems, using this command you can specify your private key name and the command is intelligent enough to pass the public key.
```
$ ssh-copy-id -i .ssh/key-with-pass.pub user@remotehost
/usr/bin/ssh-copy-id: INFO: Source of key(s) to be installed: "/home/user/.ssh/
id_rsa.pub"
/usr/bin/ssh-copy-id: INFO: attempting to log in with the new key(s), to filter
out any that are already installed
/usr/bin/ssh-copy-id: INFO: 1 key(s) remain to be installed -- if you are prompted
now it is to install the new keys
user@remotehost's password: redhat
Number of key(s) added: 1
Now try logging into the machine, with: "ssh 'user@remotehost'"
and check to make sure that only the key(s) you wanted were added.
```

### Key manager

The `ssh-agent` key manager locally caches your passphrase on first use in a login session, and then provides the passphrase for all subsequent private key use in the same login session.

The Gnome graphical desktop environment can automatically start and configure the ssh-agent key manager, however for text environments the `ssh-agent` program must be started manually for each session.

There are two ways of using the agent:

#### Subshell

```
$ ssh-agent /bin/bash
$ echo $SHLVL  
2
$ ssh-add .ssh/id_ed25519  
Enter passphrase for .ssh/id_ed25519:    
Identity added: .ssh/id_ed25519 (ar2ro@local)
```

Now you can work with the key without entering the password untill you exit the agent session.

#### Using eval

`eval $(ssh-agent)` is used to start an agent, `ssh-agent` starts a background process
```
$ ssh-agent
SSH_AUTH_SOCK=/tmp/ssh-XXXXXXdSlEdF/agent.6645; export SSH_AUTH_SOCK;
SSH_AGENT_PID=6646; export SSH_AGENT_PID;
echo Agent pid 6646;
[student@localhost ~]$ ps -aux | grep ssh-agent
student     6646  0.0  0.0   9400  1584 ?        Ss   09:16   0:00 ssh-agent
```

This process prints out the commands needed to set the environment variables that allow other ssh programs to find and communicate with it, the `eval` then executes this output in the current shell.

Once the agent has started you can manually load your private key by using the `ssh-add` command.
```
$ ssh-add .ssh/id_ed25519
Identity added: .ssh/id_ed25519 (student@localhost.localdomain)
```

When you log out of a session that used an ssh-agent key manager, all cached passphrases are cleared from memory.

### Connection troubleshooting

The ssh command provides three verbosity levels with the `-v` `-vv` and `-vvv` options.
![[Pasted image 20250915093405.png]]
![[Pasted image 20250915093426.png]]
1. OpenSSH and OpenSSL versions.
2. OpenSSH configuration files.
3. Connection to the remote host.
4. Trying to authenticate the user on the remote host.
5. Authentication methods that the remote host allows.
6. Trying to authenticate the user by using the SSH key.
7. Using the /home/user/.ssh/id_rsa key file to authenticate.
8. The remote hosts accepts the SSH key.

If an attempted authentication method fails, the remote SSH server falls back to other allowed authentication methods, untill all the available methods are tried. This is why, for security reasons, you should disable password authentication (only after the public key has been copied to the server and ssh connection has been tried)

### Client configuration

Global configurations are stored in `/etc/ssh/ssh_config` while user specific configurations are stored in `~/.ssh/config`, these files can be used to preconfigure connection parameters such as users, keys, and ports for specific hosts.
```
$ cat ~/.ssh/config
host servera
  HostName servera.example.com
  User usera
  IdentityFile ~/.ssh/id_rsa_servera
  
host server
  HostName serverb.example.com
  User userb
  IdentityFile ~/.ssh/id_rsa_serverb

Host *
  IdentityFile ~/.ssh/lab_rsa
  StrictHostKeyChecking no
```

This way you would only need to type `ssh servera` in order to connect 

### Server configuration

The daemon configurations are stored in `/etc/ssh/sshd_config`, some of the common directives for this file are:
- `AllowTcpForwarding` Permitss SSH port forwarding.
- `ForwardX11`: Permits X11 forwarding.
- `PermitRootLogin`: Permits the root user to log in through an SSH connection. Typically, should be set to `no`.
- `Port`: Sets the port number the OpenSSH daemon (`sshd`) listens on for incoming connection requests. (Default is `22`.)

### Securing SSH

There're some things you can do to enhance SSH's security:
- Use a different port for SSH than the default port 22.
- Disable root logins via SSH.
- [Manage TCP Wrappers](file:///home/ar2ro/Documents/study/linux/linux+_pearson/17-%20Chapter_16_Looking_at_Access_and_Authentication_Methods.html#R_c16-fea-0026).

