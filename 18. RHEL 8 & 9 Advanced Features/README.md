# RHEL 8 & 9 Advanced Features

## 18.1 Container Management with Podman

### Understanding containers and container images
Podman is a daemonless container engine for developing, managing, and running OCI containers. Key concepts include:

- Containers vs virtual machines
- Container images and registries
- Pod concept for managing multiple containers
- Rootless containers for enhanced security

### Working with podman
- podman run - Run a container from an image
- podman pull - Pull an image from a registry
- podman ps - List running containers
- podman images - List available images
- podman stop - Stop a running container
- podman rm - Remove a container
- podman build - Build an image from a Dockerfile

## 18.2 Managing Software with Software Collections

### Introduction to Software Collections (SCL)
Software Collections allows installing and using multiple versions of software on the same system without conflicts:

- Multiple versions of runtime languages
- Different versions of databases
- Isolation of collections from system packages
- Using scl command to manage collections

## 18.3 System Roles and Automation

### Using Ansible with system roles
Red Hat System Roles is a collection of Ansible roles for managing Linux systems:

- Configuration management
- Role-based system administration
- Consistent configuration across systems

## 18.4 Kernel Management and Tuning

### Understanding kernel parameters
- /proc filesystem and sysctl parameters
- Tuning network parameters
- Performance optimization
- Hardware-specific kernel configuration

## 18.5 Advanced Storage Features

### Stratis and VDO storage solutions
- Stratis: Simplified local storage management
- VDO: Virtual Data Optimizer for space efficiency
- LVM thin provisioning
- File system snapshots and cloning