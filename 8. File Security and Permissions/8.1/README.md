# 8.1 Standard Permissions

## Read/write/execute for user, group, others
- Read (r) - 4 in numeric notation
- Write (w) - 2 in numeric notation
- Execute (x) - 1 in numeric notation
- Format: ugo (user/group/others) or 3 digits (755, 644, etc.)

## Numeric (chmod 755) and symbolic permissions
- chmod 755 file - Set permissions using numeric notation
- chmod u+rwx,g+rx,o+rx file - Set permissions using symbolic notation
- chmod u=rwx,g=rx,o=rx file - Set exact permissions using symbolic notation