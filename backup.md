## variables
 * $BACKUPUSER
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

* uncomment the line starting by #AuthorizedKeyFiles
* add /etc/ssh/authorized_keys to AuthorizedKeyFiles list.
