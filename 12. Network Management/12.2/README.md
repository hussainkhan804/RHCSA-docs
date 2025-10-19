# 12.2 Advanced Networking

## NIC teaming and bonding
- Teaming: Modern approach to link aggregation
- Bonding: Traditional approach to link aggregation
- Both provide redundancy and/or increased throughput
- Configuration in /etc/sysconfig/network-scripts/

## Routing and routing tables
- ip route show - Display routing table
- ip route add network via gateway - Add route
- ip route del network - Remove route
- route command - Alternative to ip route

## SSH configuration and security (port change, root login disable)
- /etc/ssh/sshd_config - Main SSH server configuration
- Port 2222 - Change SSH port
- PermitRootLogin no - Disable root login
- systemctl restart sshd - Apply changes
- SSH keys provide more secure authentication than passwords