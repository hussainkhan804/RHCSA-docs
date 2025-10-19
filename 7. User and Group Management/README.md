# User and Group Management

## 7.1 Local Users and Passwords

### useradd, passwd, usermod, userdel
- useradd [options] username - Create new user account
- passwd username - Set or change password
- usermod [options] username - Modify existing user account
- userdel [options] username - Delete user account

Common options for useradd:
- -m - Create home directory
- -s - Set shell
- -c - Add comment (full name)
- -u - Set user ID

### Password policies and expiration
- chage - Change password aging information
- passwd -e - Force password change at next login
- /etc/login.defs - Default settings for password aging

## 7.2 Profile and Environment Files

### /etc/profile, ~/.bash_profile, and .bashrc
- /etc/profile - System-wide environment and startup programs
- ~/.bash_profile - User-specific environment for login shells
- ~/.bashrc - User-specific settings for interactive non-login shells
- ~/.bash_logout - Commands executed when login shell exits

### Global vs user-specific environment settings
- Global settings in /etc affect all users
- User-specific settings in home directories affect individual users
- Variables set with export are available to child processes

## 7.3 Group Management

### groupadd, gpasswd, usermod -aG
- groupadd [options] groupname - Create new group
- gpasswd [options] groupname - Administer group membership
- usermod -aG groupname username - Add user to supplementary group
- groupdel groupname - Delete group

### Primary and supplementary groups
- Primary group is assigned during user creation (default for new files)
- Supplementary groups provide additional privileges
- groups username - Show group memberships
- newgrp groupname - Change primary group for current session