# Backup with duply / duplicity on Debian / Ubuntu
## sftp
### variables
 * backup_host: the host where your files will be backed up.
 * production_host: the host where the files you want to back up are.
 * BACKUP_USER: the restricted user we will create on the backup-host

You should replace all occurences of $backup_host, $production_host and $BACKUP_USER with your values.

### packages
```apt install duply python-pexpect```

### ssh passwordless access
```ssh-keygen -t ed25519```

For security reasons, do not use authorized_keys file inside the backup user's home. Use a centralized file.
```
root@$production_host:~$ 
root@$backup_host:~$ mkdir -p /etc/ssh/authorized_keys
```

Copy/paste the public key  into /etc/ssh/authorized_keys

### Create backup user
```
root@$backup_host:~$ useradd $BACKUP_USER
```
Edit /etc/password: remove the home path, replace `/bin/bash` by `/usr/lib/openssh/sftp-server`
```
$BACKUP_USER:x:1005:1006:::/usr/lib/openssh/sftp-server
```

* Create an sftp folder owned by root:
```root@$backup_host:~$ mkdir -p /var/sftp```
* Make sure permissions on this folder are 755.
* Inside sftp folder, create a folder owned by $BACKUP_USER
```
root@$backup_host:~$ mkdir -p /var/sftp/$BACKUP_USER
root@$backup_host:~$ chown $BACKUP-USER:$BACKUP_USER /var/sftp/$BACKUP_USER
```

In /etc/ssh/sshd_config:

* make sure this line is present: ```Subsystem       sftp    internal-sftp```
* add this at the end of the file:
```
Match User $BACKUP_USER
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
root@$backup_host:~$ ssh $BACKUP_USER@$backup_host
This service allows sftp connections only.
Connection to backup-host closed.
```
Try so sftp into the $BACKUP_USER account from your production host.
```
root@$backup_host:~$ sftp $BACKUP_USER@$backup_host
Connected to $backup_host.
sftp> 
```
## duply
```
mkdir -p /etc/duply/main
chmod 700/etc/duply/main
touch /etc/duply/main/conf
```
Contents of `conf`:
```
GPG_KEY=disabled
  
SOURCE=/
TARGET=pexpect+sftp://$BACKUP_USER@$BACKUP_HOST/$BACKUP_USER

MAX_AGE=2Y
MAX_FULLS_WITH_INCRS=2
MAX_FULLBKP_AGE=3M
DUPL_PARAMS="$DUPL_PARAMS--full-if-older-than $MAX_FULLBKP_AGE"

VERBOSITY=warning
ARCH_DIR=/var/cache/duplicity/duply_main/
```

Create pre file, a script that will be run before conf.

```touch /etc/duply/main/pre```

Contents of pre:
```
#!/bin/bash
su - postgres -c 'pg_dumpall --file=/var/backups/postgresql.dump'
```

## Running scheduled backups

Create file /etc/cron.daily/duply with the following contents:

```
#!/bin/bash
duply main purge --force > /tmp/duply.out
duply main purgeIncr --force >> /tmp/duply.out
duply main backup >> /tmp/duply.out
```
Make the file executable:

```chmod 755/etc/cron.daily/duply```