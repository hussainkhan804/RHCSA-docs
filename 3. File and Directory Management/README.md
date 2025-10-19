# File and Directory Management

## 3.1 Working with Directories

### Create, move, rename, and delete directories
- mkdir - Create directories
- mv - Move or rename directories
- rmdir - Remove empty directories
- rm -r - Remove directories and contents recursively

### Understanding absolute vs relative paths
- Absolute paths start with / (e.g., /home/user/documents)
- Relative paths are relative to current directory (e.g., ./documents, ../parent)

## 3.2 File Operations

### Create and edit files using touch, cat, nano, vi
- touch - Create empty files or update timestamps
- cat - Create, view, concatenate files
- nano - Simple text editor
- vi/vim - Advanced text editor

### File copying and moving (cp, mv)
- cp source destination - Copy files
- mv source destination - Move or rename files
- cp -r - Copy directories recursively

### Deletion (rm, rmdir)
- rm filename - Delete files
- rm -r directory - Delete directories and contents
- rmdir directory - Delete empty directories

## 3.3 Managing File Contents

### Viewing (cat, more, less)
- cat - Display entire file content
- more - Page through files (forward only)
- less - Page through files (forward and backward)

### Counting (wc)
- wc -l - Count lines
- wc -w - Count words
- wc -c - Count characters

### Searching (grep, find, locate)
- grep pattern file - Search for patterns in files
- find /path -name filename - Find files by name
- locate filename - Find files using database (updatedb refreshes database)