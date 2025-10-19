# Process and Job Management

## 9.1 Process Management

### ps, top, kill, nice, renice
- ps - Show current processes
- ps aux - Show all processes with detailed information
- top - Dynamic view of running processes
- kill PID - Terminate process by ID
- kill -SIGNAL PID - Send specific signal to process
- nice - Run command with modified priority
- renice - Change priority of running process

### Foreground/background jobs (fg, bg, jobs)
- jobs - List active jobs
- & - Run command in background
- fg - Bring job to foreground
- bg - Resume suspended job in background
- Ctrl+Z - Suspend running command
- Ctrl+C - Terminate running command

### Managing process priorities
- Processes have nice values from -20 (highest priority) to 19 (lowest priority)
- Default nice value is 0
- Only root can set negative nice values
- renice value PID to change priority

## 9.2 Scheduling Jobs

### One-time tasks: at, batch
- at time - Schedule command execution at specific time
- at -f script.sh time - Execute script at specified time
- batch - Execute commands when system load permits
- atq - List scheduled at jobs
- atrm job_number - Remove scheduled at job

### Recurring tasks: cron, crontab
- crontab -e - Edit user's crontab
- crontab -l - List user's crontab
- crontab -r - Remove user's crontab
- System cron jobs in /etc/crontab, /etc/cron.d/
- /etc/cron.daily, /etc/cron.weekly, /etc/cron.monthly - Periodic scripts

### Complex cron schedules
- * * * * * command - Format: minute hour day month day-of-week
- */5 * * * * - Every 5 minutes
- 0 2 * * * - Daily at 2 AM
- 0 2 * * 1-5 - Weekdays at 2 AM