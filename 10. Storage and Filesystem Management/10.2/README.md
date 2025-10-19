# 10.2 Logical Volume Management (LVM)

## PV, VG, LV concepts
- Physical Volume (PV) - Physical storage device
- Volume Group (VG) - Collection of physical volumes
- Logical Volume (LV) - Virtual partition created from volume group

## Creating, extending, and reducing LVMs
- pvcreate /dev/sdX - Create physical volume
- vgcreate vg_name /dev/sdX - Create volume group
- lvcreate -L size -n lv_name vg_name - Create logical volume
- lvextend -L +size /dev/vg_name/lv_name - Extend logical volume
- resize2fs /dev/vg_name/lv_name - Resize filesystem

## LVM snapshots and migration
- lvcreate -s -L size -n snap_name /dev/vg_name/lv_name - Create snapshot
- vgchange -a y vg_name - Activate volume group
- pvmove /dev/old_disk - Move physical extents to other PVs

## Thin provisioning, striping, merging VGs
- Thin provisioning - Allocate space as needed
- Striping - Distribute data across multiple PVs for performance
- vgmerge vg1 vg2 - Merge volume groups