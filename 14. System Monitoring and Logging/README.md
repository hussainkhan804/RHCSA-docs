# System Monitoring and Logging

## 14.1 System logging with rsyslog and journald

### Understanding the systemd journal
The systemd journal (journald) collects and stores log messages from the kernel, system services, and applications. Key commands include:

- journalctl - Query and display messages from the systemd journal
- journalctl -f - Follow the journal similar to tail -f
- journalctl -u servicename - View logs for a specific service
- journalctl --since "2023-01-01" --until "2023-01-02" - View logs for a specific time range
- journalctl -n 100 - View the last 100 log entries

### Configuring rsyslog
rsyslog is the enhanced system logging facility that works alongside journald. Configuration files include:
- /etc/rsyslog.conf - Main configuration file
- /etc/rsyslog.d/ - Additional configuration files
- /etc/syslog-ng/ - Alternative logging system configuration

Facilities and priorities:
- Facilities: auth, cron, daemon, kern, local0-7, etc.
- Priorities: debug, info, notice, warning, err, crit, alert, emerg

### Log file locations and rotation
- /var/log/messages - General system messages (RHEL 7)
- /var/log/syslog - System log file (on some systems)
- /var/log/secure - Authentication-related messages
- /var/log/httpd/ - Apache web server logs
- /etc/logrotate.d/ - Log rotation configuration files

## 14.2 Performance monitoring tools

### Process and system monitoring
- ps - Report a snapshot of current processes
- top - Display dynamic real-time view of running processes
- htop - Enhanced interactive process viewer
- vmstat - Report virtual memory statistics
- iostat - Report CPU and I/O statistics
- sar - System activity reporter

### Resource management and analysis
- df - Report file system disk space usage
- du - Estimate file space usage
- free - Display amount of free and used memory
- uptime - Show system load averages
- who - Show who is logged in
- w - Show who is logged in and what they're doing