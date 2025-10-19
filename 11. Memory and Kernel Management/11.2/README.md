# 11.2 Kernel and Boot Configuration

## Kernel installation and removal
- rpm -ivh kernel-package.rpm - Install new kernel
- package-cleanup --oldkernels --count=2 - Remove old kernels
- /boot directory contains kernel images (vmlinuz), initramfs, and System.map

## Modifying GRUB2 parameters
- /etc/default/grub - Main GRUB configuration file
- grub2-mkconfig -o /boot/grub2/grub.cfg - Generate new GRUB config
- grub2-set-default menu_entry - Set default boot entry
- grub2-editenv list - List boot environment variables

## Handling kernel panic and recovery
- Kernel panic occurs when system cannot recover from error
- kdump service captures crash information
- Boot to rescue mode to fix system issues