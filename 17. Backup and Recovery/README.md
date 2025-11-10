# Backup and Recovery

## 17.1 Backup strategies and tools

### Using tar for archiving
tar (Tape ARchive) is the standard tool for creating archives in Linux. Common options include:

- c: Create a new archive
- x: Extract an archive
- t: List the contents of an archive
- v: Verbose output (show files being processed)
- f: Specify the archive filename
- z: Compress with gzip
- j: Compress with bzip2
- J: Compress with xz

Examples:
- tar -cvf archive.tar /path/to/directory - Create an uncompressed archive
- tar -czvf archive.tar.gz /path/to/directory - Create a gzipped archive
- tar -xzvf archive.tar.gz - Extract a gzipped archive
- tar -tzvf archive.tar.gz - List contents without extracting

### rsync for file synchronization
rsync provides efficient file copying and synchronization:
- rsync -av source/ destination/ - Archive mode with verbose output
- rsync -avz source/ destination/ - Archive mode with compression
- rsync -av --delete source/ destination/ - Synchronize and delete extra files
- rsync -av user@host:/path/to/source/ /local/destination/ - Remote sync

### Other backup tools and methods
- dd for disk cloning and low-level operations
- dump and restore for filesystem backups
- cpio for copying files from and to archives
- Amanda, Bacula, and other enterprise backup solutions

## 17.2 Recovery procedures

### System recovery and rescue procedures
- Using rescue mode from installation media
- Restoring from backup archives
- Filesystem check and repair with fsck
- Recovering from boot loader issues
- Restoring individual files vs full system recovery