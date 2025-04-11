# PVC Restore from Backup
0. Ensure backup exists for PVC
1. Delete existing PVC if present
2. Restore PVC from backup
3. Using the menu, select "Create PV/PVC"

# Drive Mounting
1. `fdisk -l` to determine the partition
2. `mkfs -t ext4 /dev/nvme0np1` (or other device) to format the drive
3. `/dev/nvme0n1p1 /var/lib/longhorn ext4 defaults 0 1` in `/etc/fstab`
4. `mount -a`
5. Verify with `df -h`