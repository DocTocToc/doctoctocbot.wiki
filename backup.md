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
```$user@backup-host:~$ mkdir -p /etc/ssh/authorized_keys```