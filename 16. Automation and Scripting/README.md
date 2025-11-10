# Automation and Scripting

## 16.1 Shell Scripting Basics

### Writing and executing shell scripts
Shell scripts are text files containing a series of commands that are executed by the shell. Key elements include:

- Shebang line: #!/bin/bash to specify the interpreter
- Variables: Assign values with VAR=value (no spaces around =)
- Functions: Reusable blocks of code
- Conditionals: if-then-else statements
- Loops: for, while, until constructs

### Variables, functions, and control structures
- Local vs global variables
- Special variables: $0, $1-$9, $@, $#, $?, $$
- Reading user input: read command
- Exit codes and error handling
- Command substitution: $(command) or `command`

### Script debugging and best practices
- Debug mode: bash -x script.sh
- Set options: set -e (exit on error), set -u (exit on undefined variable)
- Comments and documentation
- Proper permissions: chmod +x script_name

## 16.2 Advanced Scripting Concepts

### Text processing and data manipulation
- awk and sed for text processing
- grep for pattern matching
- Regular expressions
- String manipulation techniques
- Array handling in bash

### Scheduling and automation
- Cron jobs using crontab
- Systemd timers as an alternative to cron
- At command for one-time scheduling
- Anacron for systems that are not always on