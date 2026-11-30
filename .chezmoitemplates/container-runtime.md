### Container runtime and storage

- This environment uses rootless Podman instead of Docker.
- The `docker` command is a Podman compatibility wrapper.
- Container commands and configurations must be compatible with rootless Podman.
- Treat all container writable layers and Podman-managed volumes, including named volumes, as transient and disposable.
- Persistent data must be stored in explicit bind mounts to the host filesystem.
- Named and anonymous volumes may be used for disposable caches and temporary data.
- Do not assume that containers, images or container-managed data survive automated cleanup.
- Development environments must be reproducible from their configuration.
- Do not modify or disable scheduled container cleanup without explicit permission.
