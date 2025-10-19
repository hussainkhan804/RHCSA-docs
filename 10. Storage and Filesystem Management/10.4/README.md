# 10.4 Quotas and Filesystem Repair

## User/group disk quotas on EXT4/XFS
- quotacheck -cug /mount/point - Create quota files
- quotaon /mount/point - Enable quotas
- edquota username - Edit user quotas
- repquota /mount/point - Report quotas

## Checking and repairing filesystems (fsck, xfs_repair)
- fsck /dev/sdX - Check and repair filesystem
- fsck -f /dev/sdX - Force filesystem check
- xfs_repair /dev/sdX - Repair XFS filesystem
- e2fsck /dev/sdX - Check ext filesystem

## VDO and Stratis storage management
- VDO (Virtual Data Optimizer) - Red Hat storage optimization
- Stratis - Simplified local storage management
- Both technologies provide advanced storage features