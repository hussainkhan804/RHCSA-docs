# 18.1 Container Management with Podman

## Understanding containers and container images
Podman is a daemonless container engine for developing, managing, and running OCI containers. Key concepts include:

- Containers vs virtual machines
- Container images and registries
- Pod concept for managing multiple containers
- Rootless containers for enhanced security

## Working with podman
- podman run - Run a container from an image
- podman pull - Pull an image from a registry
- podman ps - List running containers
- podman images - List available images
- podman stop - Stop a running container
- podman rm - Remove a container
- podman build - Build an image from a Dockerfile