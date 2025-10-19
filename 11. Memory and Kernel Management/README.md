# Memory and Kernel Management

## 11.1 Swap Space

### Creating and extending swap partitions/files
- mkswap /dev/sdXn - Format partition as swap
- swapon /dev/sdXn - Enable swap partition
- swapoff /dev/sdXn - Disable swap partition
- fallocate -l size /swapfile - Create swap file
- swapon /swapfile - Activate swap file

### Swappiness configuration
- /proc/sys/vm/swappiness - Current swappiness value
- sysctl vm.swappiness=value - Set swappiness temporarily
- In /etc/sysctl.conf: vm.swappiness=value for persistence
- Lower values favor RAM usage, higher values favor swap

## 11.2 Kernel and Boot Configuration

### Kernel installation and removal
- rpm -ivh kernel-package.rpm - Install new kernel
- package-cleanup --oldkernels --count=2 - Remove old kernels
- /boot directory contains kernel images (vmlinuz), initramfs, and System.map

### Modifying GRUB2 parameters
- /etc/default/grub - Main GRUB configuration file
- grub2-mkconfig -o /boot/grub2/grub.cfg - Generate new GRUB config
- grub2-set-default menu_entry - Set default boot entry
- grub2-editenv list - List boot environment variables

### Handling kernel panic and recovery
- Kernel panic occurs when system cannot recover from error
- kdump service captures crash information
- Boot to rescue mode to fix system issues

## 11.3 Kernel Modules and Kdump

### Module management (lsmod, modprobe)
- lsmod - List loaded kernel modules
- modprobe module_name - Load kernel module
- modprobe -r module_name - Remove kernel module
- /etc/modules-load.d/ - Configure modules to load at boot
- /lib/modules/$(uname -r)/ - Location of kernel modules

### Kernel parameter tuning (sysctl)
- sysctl -a - List all kernel parameters
- sysctl parameter=value - Set parameter temporarily
- /etc/sysctl.conf - Permanent sysctl settings
- sysctl -p - Apply sysctl.conf settings

### Configuring crash dump (Kdump)
- systemctl enable kdump - Enable kdump service
- systemctl start kdump - Start kdump service
- /etc/kdump.conf - Kdump configuration file
- vmcore files contain crash dump information