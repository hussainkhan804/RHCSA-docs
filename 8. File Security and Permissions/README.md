# File Security and Permissions

## 8.1 Standard Permissions

### Read/write/execute for user, group, others
- Read (r) - 4 in numeric notation
- Write (w) - 2 in numeric notation
- Execute (x) - 1 in numeric notation
- Format: ugo (user/group/others) or 3 digits (755, 644, etc.)

### Numeric (chmod 755) and symbolic permissions
- chmod 755 file - Set permissions using numeric notation
- chmod u+rwx,g+rx,o+rx file - Set permissions using symbolic notation
- chmod u=rwx,g=rx,o=rx file - Set exact permissions using symbolic notation

## 8.2 Advanced Permissions

### SetUID, SetGID, Sticky bit
- SetUID (4xxx) - Program executes with permissions of file owner
- SetGID (2xxx) - Program executes with permissions of file group
- Sticky bit (1xxx) - Files in directory can only be deleted by owner

### Access Control Lists (ACLs)
- setfacl -m u:user:permissions file - Set ACL for user
- setfacl -m g:group:permissions file - Set ACL for group
- getfacl file - Display ACLs for file
- setfacl -x u:user file - Remove ACL for user

### File links: hard links and soft links
- ln file link - Create hard link
- ln -s file link - Create symbolic (soft) link
- Hard links point to same inode, soft links point to file path
- Hard links cannot cross filesystems, soft links can