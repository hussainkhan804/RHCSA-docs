# 9.1 Process Management

## ps, top, kill, nice, renice
- ps - Show current processes
- ps aux - Show all processes with detailed information
- top - Dynamic view of running processes
- kill PID - Terminate process by ID
- kill -SIGNAL PID - Send specific signal to process
- nice - Run command with modified priority
- renice - Change priority of running process

## Foreground/background jobs (fg, bg, jobs)
- jobs - List active jobs
- & - Run command in background
- fg - Bring job to foreground
- bg - Resume suspended job in background
- Ctrl+Z - Suspend running command
- Ctrl+C - Terminate running command

## Managing process priorities
- Processes have nice values from -20 (highest priority) to 19 (lowest priority)
- Default nice value is 0
- Only root can set negative nice values
- renice value PID to change priority