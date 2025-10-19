# 11.3 Kernel Modules and Kdump

## Module management (lsmod, modprobe)
- lsmod - List loaded kernel modules
- modprobe module_name - Load kernel module
- modprobe -r module_name - Remove kernel module
- /etc/modules-load.d/ - Configure modules to load at boot
- /lib/modules/$(uname -r)/ - Location of kernel modules

## Kernel parameter tuning (sysctl)
- sysctl -a - List all kernel parameters
- sysctl parameter=value - Set parameter temporarily
- /etc/sysctl.conf - Permanent sysctl settings
- sysctl -p - Apply sysctl.conf settings

## Configuring crash dump (Kdump)
- systemctl enable kdump - Enable kdump service
- systemctl start kdump - Start kdump service
- /etc/kdump.conf - Kdump configuration file
- vmcore files contain crash dump information