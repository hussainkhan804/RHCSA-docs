# 13.2 SELinux Configuration

## Understanding SELinux modes and types
SELinux provides mandatory access controls in addition to traditional DAC (Discretionary Access Control). Modes include:

- Enforcing: SELinux security policy is enforced
- Permissive: SELinux reports violations but doesn't enforce policy
- Disabled: SELinux is completely turned off

## Setting and modifying SELinux contexts
- getenforce - Get current SELinux mode
- setenforce Permissive/Enforcing - Change SELinux mode temporarily
- sestatus - Get detailed SELinux status information
- semanage fcontext - Add or modify SELinux file contexts
- restorecon - Restore default SELinux contexts

## Troubleshooting SELinux issues
- Check /var/log/audit/audit.log for SELinux denials
- Use setroubleshoot and sealert for detailed analysis
- seinfo - Query SELinux policy information
- sestatus - Verify policy status and mode