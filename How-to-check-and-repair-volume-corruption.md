This article is a good guide: https://linuxconfig.org/how-to-force-fsck-to-check-filesystem-after-system-reboot-on-linux

We need two passes to check filesystems, one for `/opt` and one for the root volume.

## Checking /opt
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