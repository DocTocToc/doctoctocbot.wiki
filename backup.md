## variables
 * $BACKUP-USER
 * backup-host
 * production-host

## packages
```apt install duply python-pexpect```

## ssh passwordless access
```ssh-keygen -t ed25519```

For security reasons, do not use authorized_keys file inside the backup user's home. Use a centralized file.
```
root@production-host:~$ 
user@backup-host:~$ mkdir -p /etc/ssh/authorized_keys
```

Copy/paste the public key  into /etc/ssh/authorized_keys

In /etc/ssh/sshd_config:

* make sure this line is present: ```Subsystem       sftp    internal-sftp```

```
Match User $BACKUP-USER
    AuthorizedKeysFile /etc/ssh/authorized_keys
    ChrootDirectory /var/sftp/
    ForceCommand internal-sftp
    AuthorizedKeysFile /etc/ssh/authorized_keys
    PermitTunnel no
    AllowAgentForwarding no
    X11Forwarding no
    AllowTcpForwarding no
```