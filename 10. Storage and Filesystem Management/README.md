# Storage and Filesystem Management

## 10.1 Disk and Filesystem Basics

### Disk partitions (fdisk, parted)
- fdisk /dev/sdX - Traditional partitioning tool
- parted /dev/sdX - Modern partitioning tool supporting GPT
- lsblk - List block devices
- parted -l - List partition information
- mkfs - Create filesystem on partition

### Mounting/unmounting filesystems
- mount /dev/sdXn /mount/point - Mount filesystem
- umount /mount/point or umount /dev/sdXn - Unmount filesystem
- mount -a - Mount all filesystems in /etc/fstab
- /etc/fstab - Filesystem table for automatic mounting

### Filesystem types: ext4, xfs, vfat
- ext4 - Fourth extended filesystem, journaling, widely used
- xfs - High-performance filesystem, good for large files
- vfat - Compatible with Windows, limited to 4GB files

## 10.2 Logical Volume Management (LVM)

### PV, VG, LV concepts
- Physical Volume (PV) - Physical storage device
- Volume Group (VG) - Collection of physical volumes
- Logical Volume (LV) - Virtual partition created from volume group

### Creating, extending, and reducing LVMs
- pvcreate /dev/sdX - Create physical volume
- vgcreate vg_name /dev/sdX - Create volume group
- lvcreate -L size -n lv_name vg_name - Create logical volume
- lvextend -L +size /dev/vg_name/lv_name - Extend logical volume
- resize2fs /dev/vg_name/lv_name - Resize filesystem

### LVM snapshots and migration
- lvcreate -s -L size -n snap_name /dev/vg_name/lv_name - Create snapshot
- vgchange -a y vg_name - Activate volume group
- pvmove /dev/old_disk - Move physical extents to other PVs

### Thin provisioning, striping, merging VGs
- Thin provisioning - Allocate space as needed
- Striping - Distribute data across multiple PVs for performance
- vgmerge vg1 vg2 - Merge volume groups

## 10.3 Disk Encryption and RAID

### Encrypting disks using LUKS
- cryptsetup luksFormat /dev/sdX - Format disk for encryption
- cryptsetup luksOpen /dev/sdX name - Open encrypted device
- cryptsetup luksClose name - Close encrypted device
- /etc/crypttab - Configuration for encrypted devices

### RAID levels (0, 1, 5, 6, 10)
- RAID 0 - Striping, increased performance, no redundancy
- RAID 1 - Mirroring, high redundancy, 50% capacity loss
- RAID 5 - Striping with parity, good balance of performance and redundancy
- RAID 6 - Two parity blocks, can survive two disk failures
- RAID 10 - Mirrored stripes, good performance and redundancy

### Software RAID configuration using mdadm
- mdadm --create --verbose /dev/md0 --level=1 --raid-devices=2 /dev/sdX /dev/sdY
- mdadm --detail /dev/md0 - Show RAID details
- /proc/mdstat - Show RAID status

## 10.4 Quotas and Filesystem Repair

### User/group disk quotas on EXT4/XFS
- quotacheck -cug /mount/point - Create quota files
- quotaon /mount/point - Enable quotas
- edquota username - Edit user quotas
- repquota /mount/point - Report quotas

### Checking and repairing filesystems (fsck, xfs_repair)
- fsck /dev/sdX - Check and repair filesystem
- fsck -f /dev/sdX - Force filesystem check
- xfs_repair /dev/sdX - Repair XFS filesystem
- e2fsck /dev/sdX - Check ext filesystem

### VDO and Stratis storage management
- VDO (Virtual Data Optimizer) - Red Hat storage optimization
- Stratis - Simplified local storage management
- Both technologies provide advanced storage features