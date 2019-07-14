# Backup with duply / duplicity on Debian / Ubuntu

## variables
 * backup-host: the host where your files will be backed up.
 * production-host: the host where the files you want to back up are.
 * $BACKUP-USER: the restricted user we will create on the backup-host

## packages
```apt install duply python-pexpect```

## ssh passwordless access
```ssh-keygen -t ed25519```

For security reasons, do not use authorized_keys file inside the backup user's home. Use a centralized file.
```
root@production-host:~$ 
root@backup-host:~$ mkdir -p /etc/ssh/authorized_keys
```

Copy/paste the public key  into /etc/ssh/authorized_keys

### Create backup user
```
root@backup-host:~$ useradd $BACKUP-USER
```
Edit /etc/password: remove the home path, replace `/bin/bash` by `/usr/lib/openssh/sftp-server`
```
$BACKUP-USER:x:1005:1006:::/usr/lib/openssh/sftp-server
```

* Create an sftp folder owned by root:
```root@backup-host:~$ mkdir -p /var/sftp```
* Make sure permissions on this folder are 755.
* Inside sftp folder, create a folder owned by $BACKUP-USER
```
root@backup-host:~$ mkdir -p /var/sftp/$BACKUP-USER
root@backup-host:~$ chown $BACKUP-USER:$BACKUP-USER /var/sftp/$BACKUP-USER
```

In /etc/ssh/sshd_config:

* make sure this line is present: ```Subsystem       sftp    internal-sftp```
* add this at the end of the file:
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
### Test
Try to ssh into the $BACKUP-USER account. The connection should be closed immediately. If you can access a bash, there is something wrong and your setup is not secure.
```
root@backup-host:~$ ssh $BACKUP-USER account@backup-host
This service allows sftp connections only.
Connection to backup-host closed.
```
Try so sftp into the $BACKUP-USER account from your production host.
```
root@backup-host:~$ sftp $BACKUP-USER@backup-host