# PVC Restore from Backup
0. Ensure backup exists for PVC
1. Delete existing PVC if present
2. Restore PVC from backup
3. Using the menu, select "Create PV/PVC"

# Drive Mounting
1. Determine the partition
```bash
fdisk -l
```
2. If needed, create a partition
```bash
sudo parted -s /dev/nvme0n1 mklabel gpt mkpart primary 0% 100%
```
2. Format the drive
```bash
mkfs -t ext4 /dev/nvme0n1p1
```
3. Update `/etc/fstab`
```bash
echo "/dev/nvme0n1p1 /var/lib/longhorn ext4 defaults 0 1" >> /etc/fstab
``` 
4. 
```bash
systemctl daemon-reload
```
5. 
```bash
mount -a
```
6. Verify with 
```bash
df -h
```