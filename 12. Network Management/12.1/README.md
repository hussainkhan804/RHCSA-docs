# 12.1 Basic Network Configuration

## Configuring interfaces using nmcli and nmtui
- nmcli device - List network devices
- nmcli connection show - List connections
- nmcli connection add type ethernet con-name name ifname interface - Create connection
- nmcli connection up name - Activate connection
- nmtui - Text-based network configuration tool

## Assigning static/dynamic IPs (IPv4 & IPv6)
- For static IPv4: nmcli connection mod name ipv4.addresses ip/prefix
- For static IPv4: nmcli connection mod name ipv4.method manual
- For DHCP: nmcli connection mod name ipv4.method auto
- For IPv6: Similar commands with ipv6 instead of ipv4