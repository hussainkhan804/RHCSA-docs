# 7.2 Profile and Environment Files

## /etc/profile, ~/.bash_profile, and .bashrc
- /etc/profile - System-wide environment and startup programs
- ~/.bash_profile - User-specific environment for login shells
- ~/.bashrc - User-specific settings for interactive non-login shells
- ~/.bash_logout - Commands executed when login shell exits

## Global vs user-specific environment settings
- Global settings in /etc affect all users
- User-specific settings in home directories affect individual users
- Variables set with export are available to child processes