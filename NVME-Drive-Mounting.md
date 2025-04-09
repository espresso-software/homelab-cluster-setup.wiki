1. `fdisk -l` to determine the partition
2. `mkfs -t ext4 /dev/nvme0np1` (or other device) to format the drive
3. `/dev/nvme0n1p1 /var/lib/longhorn ext4 defaults 0 1` in `/etc/fstab`
4. `mount -a`
5. Verify with `df -h`