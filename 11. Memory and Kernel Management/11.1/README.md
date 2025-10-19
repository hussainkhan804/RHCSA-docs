# 11.1 Swap Space

## Creating and extending swap partitions/files
- mkswap /dev/sdXn - Format partition as swap
- swapon /dev/sdXn - Enable swap partition
- swapoff /dev/sdXn - Disable swap partition
- fallocate -l size /swapfile - Create swap file
- swapon /swapfile - Activate swap file

## Swappiness configuration
- /proc/sys/vm/swappiness - Current swappiness value
- sysctl vm.swappiness=value - Set swappiness temporarily
- In /etc/sysctl.conf: vm.swappiness=value for persistence
- Lower values favor RAM usage, higher values favor swap