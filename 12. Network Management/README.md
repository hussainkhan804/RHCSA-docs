# Network Management

## 12.1 Basic Network Configuration

### Configuring interfaces using nmcli and nmtui
- nmcli device - List network devices
- nmcli connection show - List connections
- nmcli connection add type ethernet con-name name ifname interface - Create connection
- nmcli connection up name - Activate connection
- nmtui - Text-based network configuration tool

### Assigning static/dynamic IPs (IPv4 & IPv6)
- For static IPv4: nmcli connection mod name ipv4.addresses ip/prefix
- For static IPv4: nmcli connection mod name ipv4.method manual
- For DHCP: nmcli connection mod name ipv4.method auto
- For IPv6: Similar commands with ipv6 instead of ipv4

## 12.2 Advanced Networking

### NIC teaming and bonding
- Teaming: Modern approach to link aggregation
- Bonding: Traditional approach to link aggregation
- Both provide redundancy and/or increased throughput
- Configuration in /etc/sysconfig/network-scripts/

### Routing and routing tables
- ip route show - Display routing table
- ip route add network via gateway - Add route
- ip route del network - Remove route
- route command - Alternative to ip route

### SSH configuration and security (port change, root login disable)
- /etc/ssh/sshd_config - Main SSH server configuration
- Port 2222 - Change SSH port
- PermitRootLogin no - Disable root login
- systemctl restart sshd - Apply changes
- SSH keys provide more secure authentication than passwords

## 12.3 Network Services

### DHCP, DNS, NTP (Chrony)
- DHCP: Dynamic Host Configuration Protocol, automatically assigns IP addresses
- DNS: Domain Name System, translates hostnames to IP addresses
- NTP/Chrony: Network Time Protocol, keeps system time synchronized

### FTP, NFS, SAMBA, AutoFS, iSCSI
- FTP: File Transfer Protocol for file sharing
- NFS: Network File System for Unix/Linux file sharing
- SAMBA: Protocol for Windows/Linux file sharing
- AutoFS: Automount filesystems on demand
- iSCSI: Internet Small Computer Systems Interface for storage networks