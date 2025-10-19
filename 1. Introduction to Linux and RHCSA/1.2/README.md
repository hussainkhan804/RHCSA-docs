# 1.2 Installation and Boot Process

## Linux booting sequence (BIOS → GRUB2 → Kernel → Initramfs → Systemd)
1. BIOS/UEFI initializes hardware and loads bootloader
2. GRUB2 loads kernel and initial ramdisk
3. Kernel initializes hardware and mounts root filesystem
4. Systemd becomes PID 1 and starts system services

## Installing RHEL 8 on VMWare/VirtualBox
Best practices for RHEL installation:
- Minimum 2GB RAM, 20GB disk space
- Network configuration during installation
- Root password setup
- User account creation

## Troubleshooting boot and GRUB issues
Common issues and solutions:
- Using rescue mode
- Reinstalling GRUB
- Boot parameters in GRUB menu
- Recovery from password reset scenarios

## Default runlevels and targets in RHEL 8
Systemd uses targets instead of traditional runlevels:
- multi-user.target (equivalent to runlevel 3)
- graphical.target (equivalent to runlevel 5)
- rescue.target (equivalent to runlevel 1)