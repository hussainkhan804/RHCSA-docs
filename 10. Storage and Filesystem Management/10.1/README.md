# 10.1 Disk and Filesystem Basics

## Disk partitions (fdisk, parted)
- fdisk /dev/sdX - Traditional partitioning tool
- parted /dev/sdX - Modern partitioning tool supporting GPT
- lsblk - List block devices
- parted -l - List partition information
- mkfs - Create filesystem on partition

## Mounting/unmounting filesystems
- mount /dev/sdXn /mount/point - Mount filesystem
- umount /mount/point or umount /dev/sdXn - Unmount filesystem
- mount -a - Mount all filesystems in /etc/fstab
- /etc/fstab - Filesystem table for automatic mounting

## Filesystem types: ext4, xfs, vfat
- ext4 - Fourth extended filesystem, journaling, widely used
- xfs - High-performance filesystem, good for large files
- vfat - Compatible with Windows, limited to 4GB files