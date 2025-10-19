# 7.1 Local Users and Passwords

## useradd, passwd, usermod, userdel
- useradd [options] username - Create new user account
- passwd username - Set or change password
- usermod [options] username - Modify existing user account
- userdel [options] username - Delete user account

Common options for useradd:
- -m - Create home directory
- -s - Set shell
- -c - Add comment (full name)
- -u - Set user ID

## Password policies and expiration
- chage - Change password aging information
- passwd -e - Force password change at next login
- /etc/login.defs - Default settings for password aging