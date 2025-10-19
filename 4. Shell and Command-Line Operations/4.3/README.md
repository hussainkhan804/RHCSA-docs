# 4.3 Shell Variables and History

## Environment variables
- PATH - Directories where executable programs are located
- HOME - User's home directory
- USER - Current user name
- SHELL - Current shell
- export - Make variable available to child processes

## Persistent variables via .bash_profile
- .bash_profile - Executed for login shells
- .bashrc - Executed for interactive non-login shells
- .bash_logout - Executed when login shell exits

## History and command recall
- history - Show command history
- !n - Execute command number n from history
- !! - Execute previous command
- !string - Execute last command starting with string