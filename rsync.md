From ext4 to ext4
```sudo rsync -aHAXx --delete --info=progress2 /media/ciaostella_share_x2026/nas /mnt/ciaostella_share/```

From ext4 to exFAT

`sudo rsync -rtv --modify-window-1 --delete --exclude='*:Zone.Identifier' /media/ciaostella_share /media/ciaostella_share_mirror` 


```
@reboot /usr/bin/perl /etc/idrivecron.pl
#15 7 * * * rsync -rtv --modify-window-1 --delete /media/ciaostella_share /media/ciaostella_share_mirror > /home/wkotzan/ciaostella-mirror.log
0 20 * * * PGPASSWORD=StonksOnRails pg_dump -h localhost -U postgres stock_trend_finder_production > /mnt/ciaostella_share/nas/users/wkotzan/backup/stock_trend_finder_data/postgres_backup/stock_trend_finder_ciaostella_backup.sql
0 20 * * * rsync -av --delete /var/development/stock_trend_finder_data /mnt/ciaostella_share/nas/users/wkotzan/backup/stock_trend_finder_data
#25 4 * * MON zip -r /media/ciaostella_share/nas/users/wkotzan/backup/U2020-ciaostella/ciaostella-git-server-backup.zip /srv/git
#0 4 * * * su wkotzan -c "/home/wkotzan/backup-hoaproxy.bash"
0 2 * * 2-6 su wkotzan -c "/home/wkotzan/backup-wp-alpha.bash"

# This was a test
#31 * * * * tar -czf /home/wkotzan/backup-script-test/greenspudtrades-spina-files.tar.gz /var/www/greenspudtrades-spina/storage
```


When backing up to an exFAT filesystem, you must strip away all flags that try to copy native Linux permissions, ownership, links, or special device files. Because exFAT cannot store this metadata, attempting to copy it will flood your terminal with errors.
## Direct Solution
The ideal rsync command structure for an exFAT backup drive is:

sudo rsync -rtv --modify-window=1 --delete /path/to/source/ /mnt/seagate_expansion/

## The Breakdown of exFAT-Safe Options

* -r (Recursive): Copies all directories and subdirectories. [1, 2, 3]
* -t (Times): Preserves the modification timestamps. This is critical because rsync uses timestamps to determine if a file has changed since the last backup. [4, 5]
* -v (Verbose): Displays the names of the files being transferred so you can see the progress. [6, 7]
* --modify-window=1 (The exFAT Savior): Linux tracking handles time down to the nanosecond, but exFAT only records timestamps in 2-second intervals. Without this flag, rsync will think the files have different times and will waste hours completely re-copying every single file every time you run the script. Setting the window to 1 tells rsync to treat times within 1 second of each other as a perfect match. [8, 9]
* --delete: Keeps your backup a true mirror by deleting files on the external drive if you have deleted them from the main source drive. [10, 11, 12]

## What is Missing (and Why)
Notice that we dropped the standard -a (Archive) flag entirely. By breaking it down to just -rt, we intentionally left out: [13]

* -p, -g, -o: Drops permissions, groups, and owners (handled by your fstab mount options instead).
* -l: Drops symlinks. By default, rsync will skip symlinks on exFAT. If you want to copy the actual files that symlinks point to instead of skipping them, add the -L flag to the command above. [14, 15, 16, 17]

If you are interested, we can:

* Write a pre-flight script that tests if the exFAT drive is mounted before pushing data.
* Estimate your transfer speed limits over the USB 3.0 interface.

Let me know if you would like to piece this into a single executable script!

[1] [https://www.alibabacloud.com](https://www.alibabacloud.com/blog/594337)
[2] [https://www.cherryservers.com](https://www.cherryservers.com/blog/how-to-use-rsync-on-linux-to-synchronize-local-and-remote-directories)
[3] [https://support.oakland.edu](https://support.oakland.edu/TDClient/33/Support-Center/KB/ArticleDet?ID=258)
[4] [https://icl-rcs-user-guide.readthedocs.io](https://icl-rcs-user-guide.readthedocs.io/en/latest/rds/transferringdata/rsync-and-scp/)
[5] [https://www.techtarget.com](https://www.techtarget.com/searchdatabackup/tutorial/Tutorial-Use-Linux-rsync-backup-to-protect-files)
[6] [https://www.interserver.net](https://www.interserver.net/tips/kb/how-to-use-rsync-utility-in-linux-to-manage-files-over-network/)
[7] [https://www.tecmint.com](https://www.tecmint.com/copy-large-files-faster-linux/)
[8] [https://community.spiceworks.com](https://community.spiceworks.com/t/how-to-get-rsync-to-tell-you-what-has-changed-about-a-file-before-transfer/324184)
[9] [https://serverfault.com](https://serverfault.com/questions/463357/rsync-copies-unmodified-files-between-different-file-systems)
[10] [https://www.digitalocean.com](https://www.digitalocean.com/community/tutorials/how-to-use-rsync-to-sync-local-and-remote-directories)
[11] [https://skynethosting.net](https://skynethosting.net/blog/large-files-to-a-vps/)
[12] [https://ahmedmansouri.medium.com](https://ahmedmansouri.medium.com/14-essential-rsync-tips-that-will-save-your-life-in-linux-c3946c7ad87c)
[13] [https://www.digitalocean.com](https://www.digitalocean.com/community/tutorials/how-to-use-rsync-to-sync-local-and-remote-directories)
[14] [https://depts.washington.edu](https://depts.washington.edu/sociolab/labmembers/documents/rsync-handout.pdf)
[15] [https://linuxize.com](https://linuxize.com/post/how-to-mount-an-exfat-drive-on-ubuntu/)
[16] [https://www.baeldung.com](https://www.baeldung.com/linux/rsync-copy-symlinks)
[17] [https://blog.mbedded.ninja](https://blog.mbedded.ninja/programming/operating-systems/linux/programs/rsync/)

You should leave off the -u (update) flag because it actively breaks a true backup mirror when files are edited or rolled back.
## Why -u Destroys a True Mirror
The -u flag instructs rsync to skip any file on the destination drive that has a modification time newer than the file on the source drive. While that sounds helpful, it introduces two critical flaws into a backup system:
## 1. It Fails to Handle Rolled-Back Files
If you accidentally overwrite data or mess up a document on your primary drive, your recovery plan might involve restoring an older version of that file from an external source or a git history.

* With -u: The broken file on your backup drive now has a newer timestamp than your restored, older source file. rsync -u will skip it, leaving your backup corrupted with the broken version.
* Without -u: rsync relies purely on file size and modification time differences to make them match. It will correctly overwrite the backup file with your restored source file.

## 2. Conflict with exFAT Timestamp Limits
As mentioned earlier, exFAT handles time in 2-second intervals while Linux uses nanoseconds.

* Due to rounding errors during a file transfer, a file written to the exFAT drive can occasionally end up with a timestamp that appears 1 second newer than the Linux source file.
* If you use -u, rsync will see that 1-second discrepancy, assume the backup disk has a "newer" modified version, and never update that file again, even if you make massive changes to the source file later.

## When Is -u Actually Used?
The update flag is intended for two-way synchronization, where you are actively modifying files on both drives (like a USB stick you take between home and work) and you want to prevent your work at home from accidentally overwriting newer work done at the office.
For a dedicated, one-way data preservation mirror, you want the backup drive to be a flawless, passive clone of the source. Dropping -u ensures that whatever exists on your main drive is exactly what ends up on your backup.
If you are interested, we can:

* Add a dry-run flag (-n) to your script so you can safely test the transfer logic without changing any data.
* Set up a log file wrapper to record exactly which files get updated during each mirror run.

Let me know if you are ready to wrap these safe options into a automated script file!


