# Introduction to Linux and RHCSA

## 1.1 Objective and Overview

### RHCSA certification goals and exam format (EX200)
The Red Hat Certified System Administrator (RHCSA) certification validates your ability to perform basic system administration tasks on Red Hat Enterprise Linux (RHEL) systems. The exam (EX200) is a hands-on practical exam that tests your knowledge in real-world scenarios.

Key exam objectives include:
- Managing files and directories
- Managing users and groups
- Managing services and processes
- Configuring network settings
- Securing file access
- Managing partitions and filesystems
- Using command line tools effectively

### Comparison: RHEL 7 vs RHEL 8
RHEL 8 introduced several significant changes from RHEL 7:
- Systemd is now the default init system
- New package management with DNF replacing YUM
- Updated kernel and systemd components
- Improved security tools and policies
- Container tools are now part of base system
- Different default filesystem management (XFS as default)

### History of UNIX and Linux evolution
Linux evolved from UNIX systems developed in the 1970s. Key milestones include:
- 1969: UNIX developed at Bell Labs
- 1991: Linus Torvalds created Linux kernel
- Early 1990s: Multiple Linux distributions emerged
- 2000s: Enterprise adoption of Linux increased significantly

### Linux distributions overview (RHEL, CentOS, Fedora)
- RHEL: Enterprise-class, commercial Linux distribution with support
- CentOS: Community-driven distribution based on RHEL source code
- Fedora: Upstream community distribution with latest features and technologies

## 1.2 Installation and Boot Process

### Linux booting sequence (BIOS → GRUB2 → Kernel → Initramfs → Systemd)
1. BIOS/UEFI initializes hardware and loads bootloader
2. GRUB2 loads kernel and initial ramdisk
3. Kernel initializes hardware and mounts root filesystem
4. Systemd becomes PID 1 and starts system services

### Installing RHEL 8 on VMWare/VirtualBox
Best practices for RHEL installation:
- Minimum 2GB RAM, 20GB disk space
- Network configuration during installation
- Root password setup
- User account creation

### Troubleshooting boot and GRUB issues
Common issues and solutions:
- Using rescue mode
- Reinstalling GRUB
- Boot parameters in GRUB menu
- Recovery from password reset scenarios

### Default runlevels and targets in RHEL 8
Systemd uses targets instead of traditional runlevels:
- multi-user.target (equivalent to runlevel 3)
- graphical.target (equivalent to runlevel 5)
- rescue.target (equivalent to runlevel 1)