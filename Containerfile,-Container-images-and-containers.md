podman build Containerfile .
podman build Dockerfile .

// podman  build uses code sourced from the buildah project to build container images.

// Edit "/etc/containers/registries.conf" file to update the registries that podman should look for :

[registries.search]
registries = ['container-registry.oracle.com', 'docker.io', 'registry.access.redhat.com', 'registry.redhat.io']

// Why not docker?

If you are a Docker user, you understand that there is a daemon process that must be run to service all of your Docker commands.