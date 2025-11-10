# Firewall and Security

## 13.1 Configuring firewalld

### Understanding zones and services
Firewalld is a dynamic firewall management tool that provides a more user-friendly way to configure iptables rules. Key concepts include:

- Zones: Define trust levels for network connections and interfaces
- Services: Predefined sets of ports and protocols
- Rich rules: More complex firewall rules with additional options

Common zones:
- public: For untrusted networks, only selected incoming connections allowed
- internal: For internal networks with trusted systems
- trusted: All network connections are accepted
- drop: All incoming network connections are dropped
- block: All incoming network connections are rejected

### Working with firewalld
- firewall-cmd --get-active-zones - List active zones
- firewall-cmd --get-zones - List all zones
- firewall-cmd --get-services - List all available services
- firewall-cmd --permanent --add-service=ssh - Add a service permanently
- firewall-cmd --reload - Reload firewall rules without losing state

### Service management in firewalld
To configure a service:
- firewall-cmd --permanent --add-service=https
- firewall-cmd --permanent --remove-service=https
- firewall-cmd --permanent --add-port=8080/tcp
- firewall-cmd --permanent --remove-port=8080/udp

## 13.2 SELinux Configuration

### Understanding SELinux modes and types
SELinux provides mandatory access controls in addition to traditional DAC (Discretionary Access Control). Modes include:

- Enforcing: SELinux security policy is enforced
- Permissive: SELinux reports violations but doesn't enforce policy
- Disabled: SELinux is completely turned off

### Setting and modifying SELinux contexts
- getenforce - Get current SELinux mode
- setenforce Permissive/Enforcing - Change SELinux mode temporarily
- sestatus - Get detailed SELinux status information
- semanage fcontext - Add or modify SELinux file contexts
- restorecon - Restore default SELinux contexts

### Troubleshooting SELinux issues
- Check /var/log/audit/audit.log for SELinux denials
- Use setroubleshoot and sealert for detailed analysis
- seinfo - Query SELinux policy information
- sestatus - Verify policy status and mode