This article is a good guide: https://linuxconfig.org/how-to-force-fsck-to-check-filesystem-after-system-reboot-on-linux

We need two passes to check filesystems, one for `/opt` and one for the root volume.

## Check and repair /opt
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

## Check and repair the root disk