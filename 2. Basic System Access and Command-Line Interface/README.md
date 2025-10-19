# Basic System Access and Command-Line Interface

## 2.1 Access Methods

### SSH remote login and configuration
Secure Shell (SSH) provides encrypted communication between systems. Key configuration files include:
- /etc/ssh/sshd_config (server configuration)
- ~/.ssh/config (client configuration)
- ~/.ssh/authorized_keys (public keys for authentication)

Common SSH commands:
- ssh user@hostname - Connect to remote system
- ssh-keygen - Generate SSH key pairs
- ssh-copy-id - Copy public key to remote server

### Local console access (tty, terminal)
- TTY (teletypewriter) refers to local or virtual console interfaces
- TTY devices are accessed via /dev/tty1, /dev/tty2, etc.
- Terminal emulators provide GUI-based console access (gnome-terminal, konsole)

## 2.2 Getting Help

### Using man, info, help, and whatis
- man command - Displays manual pages
- info command - Provides more detailed documentation than man pages
- command --help - Shows brief usage information
- whatis command - Provides one-line description of a command

### Package documentation under /usr/share/doc
Location for installed package documentation:
- README files with package-specific information
- Change logs and version history
- Example configuration files

## 2.3 Linux Filesystem Hierarchy

### Understanding /bin, /etc, /home, /var, /usr
- /bin - Essential command binaries
- /etc - System configuration files
- /home - User home directories
- /var - Variable data (logs, spool files)
- /usr - Secondary hierarchy for user data

### Navigating using cd, ls, pwd, etc.
- cd - Change directory
- ls - List directory contents
- pwd - Print working directory
- mkdir/rmdir - Create/remove directories