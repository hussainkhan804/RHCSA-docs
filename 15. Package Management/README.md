# Package Management

## 15.1 Managing packages with DNF

### Understanding DNF repositories
DNF (Dandified YUM) is the next-generation package manager for RHEL 8+. Key concepts include:

- Repositories: Locations where packages are stored
- Repository configuration files in /etc/yum.repos.d/
- Package groups for installing related packages
- Transaction-based package management

### DNF commands for package management
- dnf install package_name - Install a package
- dnf remove package_name - Remove a package
- dnf update - Update all packages
- dnf update package_name - Update specific package
- dnf list --installed - List installed packages
- dnf list available - List available packages
- dnf search keyword - Search for packages containing keyword
- dnf info package_name - Show information about a package
- dnf history - Show transaction history

### Repository configuration and management
- dnf repolist - List configured repositories
- dnf config-manager --enable repo_name - Enable a repository
- dnf config-manager --disable repo_name - Disable a repository
- /etc/dnf/dnf.conf - Main DNF configuration file
- /etc/yum.repos.d/ - Directory for repository configuration files

## 15.2 Managing software with RPM

### RPM package management
RPM (Red Hat Package Manager) is the underlying package format and management tool:

- rpm -ivh package.rpm - Install an RPM package
- rpm -e package_name - Erase/remove an RPM package
- rpm -qa - Query all installed packages
- rpm -q package_name - Query if a package is installed
- rpm -qi package_name - Get detailed information about a package
- rpm -ql package_name - List files installed by a package
- rpm -qf /path/to/file - Find which package owns a file
- rpm -Uvh package.rpm - Upgrade an RPM package