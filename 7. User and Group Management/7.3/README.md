# 7.3 Group Management

## groupadd, gpasswd, usermod -aG
- groupadd [options] groupname - Create new group
- gpasswd [options] groupname - Administer group membership
- usermod -aG groupname username - Add user to supplementary group
- groupdel groupname - Delete group

## Primary and supplementary groups
- Primary group is assigned during user creation (default for new files)
- Supplementary groups provide additional privileges
- groups username - Show group memberships
- newgrp groupname - Change primary group for current session