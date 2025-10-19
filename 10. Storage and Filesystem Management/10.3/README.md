# 10.3 Disk Encryption and RAID

## Encrypting disks using LUKS
- cryptsetup luksFormat /dev/sdX - Format disk for encryption
- cryptsetup luksOpen /dev/sdX name - Open encrypted device
- cryptsetup luksClose name - Close encrypted device
- /etc/crypttab - Configuration for encrypted devices

## RAID levels (0, 1, 5, 6, 10)
- RAID 0 - Striping, increased performance, no redundancy
- RAID 1 - Mirroring, high redundancy, 50% capacity loss
- RAID 5 - Striping with parity, good balance of performance and redundancy
- RAID 6 - Two parity blocks, can survive two disk failures
- RAID 10 - Mirrored stripes, good performance and redundancy

## Software RAID configuration using mdadm
- mdadm --create --verbose /dev/md0 --level=1 --raid-devices=2 /dev/sdX /dev/sdY
- mdadm --detail /dev/md0 - Show RAID details
- /proc/mdstat - Show RAID status