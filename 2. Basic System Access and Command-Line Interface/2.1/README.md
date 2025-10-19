# 2.1 Access Methods

## SSH remote login and configuration
Secure Shell (SSH) provides encrypted communication between systems. Key configuration files include:
- /etc/ssh/sshd_config (server configuration)
- ~/.ssh/config (client configuration)
- ~/.ssh/authorized_keys (public keys for authentication)

Common SSH commands:
- ssh user@hostname - Connect to remote system
- ssh-keygen - Generate SSH key pairs
- ssh-copy-id - Copy public key to remote server

## Local console access (tty, terminal)
- TTY (teletypewriter) refers to local or virtual console interfaces
- TTY devices are accessed via /dev/tty1, /dev/tty2, etc.
- Terminal emulators provide GUI-based console access (gnome-terminal, konsole)