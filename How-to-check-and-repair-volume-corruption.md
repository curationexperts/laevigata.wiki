This article is a good reference: https://linuxconfig.org/how-to-force-fsck-to-check-filesystem-after-system-reboot-on-linux

## 1. Reminder: This process will make services unavailable. Ensure you've informed stakeholders as appropriate, and turn off monitoring before proceeding.

We need two passes to check filesystems, one for `/opt` and one for the root volume.

## 2. Check and repair /opt
1. Shut down anything using the `/opt` disk. You can tell you've done this correctly when `lsof | grep "/opt"` returns empty. Here is an example session doing this. Note that the `lsof` command at the end does not return any values.
```
root@qa-etd:~# sudo systemctl stop solr
root@qa-etd:~# sudo systemctl stop tomcat7
root@qa-etd:~# sudo systemctl stop apache2
root@qa-etd:~# sudo systemctl stop sidekiq
root@qa-etd:~# sudo systemctl stop redis
root@qa-etd:~# sudo systemctl stop postgresql.service
root@qa-etd:~# sudo systemctl stop splunk
root@qa-etd:~# lsof | grep '/opt'
root@qa-etd:~#
```
2. Get the device name for `/opt`. In this case, the answer is `/dev/xvdf`
```
root@qa-etd:~# df -h | grep /opt
/dev/xvdf       493G  287G  184G  61% /opt
```
3. Unmount the `/opt` volume. Once it has been unmounted, it should no longer be visible in `df -h`:
```
root@qa-etd:~# umount /dev/xvdf
root@qa-etd:~# df -h | grep /opt
root@qa-etd:~#
```
4. Using the device name, run `fsck`:
```
root@qa-etd:~# fsck -f /dev/xvdf
fsck from util-linux 2.27.1
e2fsck 1.42.13 (17-May-2015)
Pass 1: Checking inodes, blocks, and sizes
Pass 2: Checking directory structure
Pass 3: Checking directory connectivity
Pass 4: Checking reference counts
Pass 5: Checking group summary information
/dev/xvdf: 530908/32768000 files (0.4% non-contiguous), 77159280/131072000 blocks
```

5. Check to make sure `fsck` ran as expected and that the volume is in a clean state:
```
root@qa-etd:~# tune2fs -l /dev/xvdf | grep "Filesystem state"
Filesystem state:         clean
root@qa-etd:~# tune2fs -l /dev/xvdf | grep "Last checked"
Last checked:             Thu Jul 16 15:08:29 2020
```

## 3. Check and repair the root disk

Remount + fsck

In aws console, find+record block device names for instance 

stop instance  (actions->instance state->stop) 
go to the root volume for the instance, open in new tab.  Take note of volume name  ('test restore from backup")

Select *only* *one* checkbox in instance list, for scratch system


Attach the same volume as /dev/sdg to scratch system

ssh in to scratch system

lsblk will list volumes including those attached but not mounted; df -h lists only mounted volumes  (note name change -- was /dev/sdg at aws, is xvd here

as root, 

fsck -nf /dev/xvdg1 (dry run)

fsck -f /dev/xvdg1

tune2fs -l /dev/xvdg1 |grep ...

Back to aws console
detach volume from scratch system
attach volume to original system as /dev/sda1
relaunch original system
1. Get the device name for the root disk from `df -h`. In this case, the answer is `/dev/xvda1`:
```
root@qa-etd:~# df -h
Filesystem      Size  Used Avail Use% Mounted on
udev            7.9G     0  7.9G   0% /dev
tmpfs           1.6G  8.6M  1.6G   1% /run
/dev/xvda1       49G   19G   31G  38% /
tmpfs           7.9G     0  7.9G   0% /dev/shm
tmpfs           5.0M     0  5.0M   0% /run/lock
tmpfs           7.9G     0  7.9G   0% /sys/fs/cgroup
tmpfs           1.6G     0  1.6G   0% /run/user/1004
```

2. As root, edit `/etc/fstab` and change the last number for the root disk from `0` to `1`:

Before:
```
root@qa-etd:~# cat /etc/fstab
LABEL=cloudimg-rootfs   /        ext4   defaults,discard        0 0
/dev/xvdf /opt ext4 defaults 0 0
```

After:
```
root@qa-etd:~# cat /etc/fstab
LABEL=cloudimg-rootfs   /        ext4   defaults,discard        0 1
/dev/xvdf /opt ext4 defaults 0 0
```

3. Reboot the system:
```
root@qa-etd:~# reboot
Connection to qa-etd.library.emory.edu closed by remote host.
Connection to qa-etd.library.emory.edu closed.
```

4. Check to make sure `fsck` ran as expected and that the volume is in a clean state:
```
root@qa-etd:~# tune2fs -l /dev/xvda1 | grep "Filesystem state"
Filesystem state:         clean
root@qa-etd:~# tune2fs -l /dev/xvda1 | grep "Last checked"
Last checked:             Thu Jul 16 15:08:29 2020
```

4. As root, edit `/etc/fstab` and change the last number for the root disk back from `1` to `0`

## 4. Notify stakeholders and re-enable monitoring.