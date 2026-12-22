# Docker images

The 64-bit Linux VMs (squeak.cog.spur) for x86_64 and ARM64 are published as a
headless Docker image, `ghcr.io/opensmalltalk/vm`.

The arguments of `docker run` go to the VM:

```bash
docker run --rm -v "$PWD":/work ghcr.io/opensmalltalk/vm Squeak.image script.st
```

## Tags

| Tag | What it is |
|---|---|
| `latest` | The latest build, updated with each commit |
| `YYYYMMDDHHMM` | Each release, and some release candidates |

Release 202606270913 is for x86_64 only (see
[below](#release-202606270913-and-older)).

## Building an image on top of it

A distribution can build its own image on top of it. The entry point of this
image is the `vm` command, which runs the VM without display or sound.

```dockerfile
FROM ghcr.io/opensmalltalk/vm:latest

COPY Squeak.image Squeak.changes SqueakV60.sources /opt/myapp/

ENTRYPOINT ["vm", "/opt/myapp/Squeak.image"]
```

To load code into it when building, run a script that saves the image in a
previous stage and copy the result:

```dockerfile
FROM ghcr.io/opensmalltalk/vm:latest AS load

COPY Squeak.image Squeak.changes SqueakV60.sources load.st /opt/myapp/
RUN vm /opt/myapp/Squeak.image /opt/myapp/load.st


FROM ghcr.io/opensmalltalk/vm:latest

COPY --from=load /opt/myapp /opt/myapp

ENTRYPOINT ["vm", "/opt/myapp/Squeak.image"]
```

With such an image, VM options can be set through the environment variables the
VM reads (`SQUEAK_MEMORY`, `SQUEAK_PLUGINS`, `SQUEAK_ENCODING`, `SQUEAK_TEXTENC`,
`SQUEAK_PATHENC`, `SQUEAK_NOEVENTS`), or with `--entrypoint` and the whole command.

## Heartbeat thread priority

The VM warns on startup that it could not raise the priority of its heartbeat
thread. To allow it, run the container with `--ulimit rtprio=2:2`, or in Docker
Compose:

```yaml
    ulimits:
      rtprio:
        soft: 2
        hard: 2
```

## How the images are built

The [Build Docker image](../../.github/workflows/docker.yml) workflow builds the
images from the [Dockerfile](Dockerfile) in this directory and publishes them.
When it runs and what it publishes each time is summarized at the top of the
workflow.

### Making a release

1. Create the tag and run the VM builds with it, as usual.
2. Optionally, to try the image before the release: when both "Build for Linux
   (x86)" and "Build for Linux (ARMv8)" have finished, run "Build Docker image"
   with the same tag, and open a Smalltalk image with it on both architectures.
   The workflow only checks that the VM answers to `-version`, which does not run
   any Smalltalk code.
3. Publish the release candidate as a release. This builds its image.

### Release 202606270913 and older

Their ARMv8 VM crashes in Docker when it opens a Smalltalk image, because it
cannot run its machine code from /dev/shm. The workflow would publish that VM,
so do not run it with those tags. Build and push them by hand, for x86_64 only:

```bash
docker buildx build --platform linux/amd64 --build-arg VM_RELEASE=202606270913 --push -t ghcr.io/opensmalltalk/vm:202606270913 deploy/docker
```

### Fixing a bug in the Docker image

The fix goes to the Dockerfile. No new release is needed, and the VM is not
compiled again for the releases already published.

1. Merge the fix into Cog. `latest` is updated automatically.
2. Run "Build Docker image" with the tag of each release to fix, including older
   ones. It replaces that image with one that has the same VM and the fix.

When an image is built again:

- All images are built with the Dockerfile that is in Cog at that moment, so an
  older release also gets any other change made to it since.
- Users get the fixed image when they pull it again, and images built `FROM` it
  have to be rebuilt.
- To depend on an exact image, use its digest: `ghcr.io/opensmalltalk/vm@sha256:…`.

### Fixing a bug in the VM

The VMs of a release are compiled from the commit of its tag, so building its
Docker image again does not fix them. Merge the fix into Cog, which updates
`latest`, and make a new release.
