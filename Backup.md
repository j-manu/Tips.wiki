### Duplicity

```bash
#!/bin/bash
#
# Simple script for creating backups with Duplicity.
# Full backups are made on the 1st day of each month or with the 'full' option.
# Incremental backups are made on any other days.
#
# USAGE: backup.sh [full]
#
# Restore
# Full restore
# duplicity -t 2013-12-13 scp://u79725@u79725.your-backup.de/storage/ tmp
# One File
# duplicity -t 2013-12-13 --file-to-restore db_backups/latest/6y_new_prod_2013-12-12_13h56m.Thursday.sql.gz scp://u79725@u79725.your-backup.de/storage/ latest.gz
# One directory
# duplicity -t 2013-12-13 --file-to-restore db_backups/latest/ scp://u79725@u79725.your-backup.de/storage/ tmp

# get day of the month
DATE=`date +%d`

# Set protocol (use scp for sftp and ftp for FTP, see manpage for more)
BPROTO=scp

# set user and hostname of backup account
BUSER='user'
BHOST='backupserver.com'

# Setting the password for the Backup account that the
# backup files will be transferred to.
# for sftp a public key can be used, see:
# http://wiki.hetzner.de/index.php/Backup
#BPASSWORD='Nj5fF6OsvnWTut7k'

# directories to backup (but . for /)
# if you want to include only specific directories use conf/duplicity-include-filelist.conf
BDIRS="storage"
LOGDIR='/var/log/duplicity'

# Setting the pass phrase to encrypt the backup files. Will use symmetrical keys in this case.
PASSPHRASE='RANDOM-HEX-PASS'
export PASSPHRASE

# encryption algorithm for gpg, disable for default (CAST5)
# see available ones via 'gpg --version'
ALGO=AES

##############################

if [ $ALGO ]; then
 GPGOPT="--gpg-options '--cipher-algo $ALGO'"
fi

if [ $BPASSWORD ]; then
 BAC="$BPROTO://$BUSER:$BPASSWORD@$BHOST"
else
 BAC="$BPROTO://$BUSER@$BHOST"
fi

# Check to see if we're at the first of the month.
# If we are on the 1st day of the month, then run
# a full backup. If not, then run an incremental
# backup.

if [ $DATE = 01 ] || [ "$1" = 'full' ]; then
 TYPE='full'
else
 TYPE='incremental'
fi

for DIR in $BDIRS
do
  if [ $DIR = '.' ]; then
    EXCLUDELIST='/root/backup_scripts/conf/duplicity-exclude.conf'
  else
    EXCLUDELIST="/root/backup_scripts/conf/duplicity-exclude-$DIR.conf"
  fi

  if [ -f $EXCLUDELIST ]; then
    EXCLUDE="--exclude-filelist $EXCLUDELIST"
  else
    EXCLUDE=''
  fi

  # first remove everything older than 2 months
  if [ $DIR = '.' ]; then
   CMD="duplicity remove-older-than 2M -v5 $BAC/system >> $LOGDIR/system.log"
  else
   CMD="duplicity remove-older-than 2M -v5 $BAC/$DIR >> $LOGDIR/$DIR.log"
  fi
  eval $CMD

  # do a backup
  if [ $DIR = '.' ]; then
    CMD="duplicity $TYPE -v5 $GPGOPT $EXCLUDE / $BAC/system >> $LOGDIR/system.log"
  else
    CMD="duplicity $TYPE -v5 $GPGOPT $EXCLUDE /$DIR $BAC/$DIR >> $LOGDIR/$DIR.log"
  fi
  eval  $CMD

done

CMD="duplicity remove-older-than 2M -v5 $BAC/misc_dirs >> $LOGDIR/misc_dirs.log"
eval $CMD
CMD="duplicity $TYPE -v5 $GPGOPT --include-globbing-filelist /root/backup_scripts/conf/duplicity-include-filelist.conf --exclude '**' / $BAC/misc_dirs >> $LOGDIR/misc_dirs.log"
eval $CMD

# Check the manpage for all available options for Duplicity.
# Unsetting the confidential variables
unset PASSPHRASE
unset FTP_PASSWORD

exit 0
```

```bash
# conf/duplicity-include-filelist.conf
/var/lib/mysql
/opt/nginx/conf
```


***
Mysql backup script - http://sourceforge.net/projects/automysqlbackup/

Enable latest setting

***

```bash
# rsync incremental backup
!/bin/sh
for BDIR in var etc home root usr
do
BACKUPDIR=$BDIR-`date +%A`
OPTS="--force --ignore-errors --delete-excluded --exclude-from=/root/backup_excludes --delete --backup --backup-dir=/storage/sys_files/incremental_backup/$BACKUPDIR -av"

export PATH=$PATH:/bin:/usr/bin:/usr/local/bin

# the following line clears the last weeks incremental directory
rm -rf /storage/sys_files/incremental_backup/$BACKUPDIR

# now the actual transfer
rsync $OPTS /$BDIR /storage/sys_files/backups/
done
```