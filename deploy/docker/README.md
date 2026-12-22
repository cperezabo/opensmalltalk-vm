# Building and publishing the Docker images

How to use the images is described in the [main README](../../README.md#docker).
This document is for those who maintain and release them.

The [Build Docker image](../../.github/workflows/docker.yml) workflow builds the
images from the [Dockerfile](Dockerfile) in this directory and publishes them as
`ghcr.io/opensmalltalk/vm`. It does not compile the VM: it packages the Linux
VMs (x86_64 and ARMv8) that the other workflows upload to the GitHub releases.

## When each image is built

| Tag | When | How |
|---|---|---|
| `edge` | After each successful build of the Linux x86_64 or ARMv8 VMs on Cog | Automatically, from the "latest-build" release |
| `YYYYMMDDHHMM` | When a release is published | Automatically. By hand for a release candidate, or to build it again, running the workflow with that tag |
| `latest` | Each time the image of the release marked as "Latest" on GitHub is built | Automatically, it is the same image |

Pull requests that change this directory or the workflow build and test the
image, but do not publish it.

## Making a release

1. Create the tag and run the VM builds with it, as usual.
2. Optionally, to try the image before the release: when both "Build for Linux
   (x86)" and "Build for Linux (ARMv8)" have finished, run "Build Docker image"
   with the same tag, and open a Smalltalk image with it on both architectures.
   The workflow only checks that the VM answers to `-version`, which does not run
   any Smalltalk code.
3. Publish the release candidate as a release. This builds its image and, if it is
   marked as "Latest", also publishes it as `latest`.

## Release 202606270913 and older

Their ARMv8 VM crashes in Docker when it opens a Smalltalk image, because it
cannot run its machine code from /dev/shm. Do not run the workflow with those
tags: it would publish that VM. Build and push them by hand, for x86_64 only:

```bash
docker buildx build --platform linux/amd64 --build-arg VM_RELEASE=202606270913 --push -t ghcr.io/opensmalltalk/vm:202606270913 -t ghcr.io/opensmalltalk/vm:latest deploy/docker
```

## Fixing a bug in the Docker image

The fix goes to the Dockerfile. No new release is needed, and the VM is not
compiled again for the releases already published.

1. Merge the fix into Cog. `edge` is updated automatically.
2. Run "Build Docker image" with the tag of each release to fix, including older
   ones. It replaces that image with one that has the same VM and the fix.
   `latest` is updated only with the tag of the release marked as "Latest".

Take into account that:

- All images are built with the Dockerfile that is in Cog at that moment, so an
  older release also gets any other change made to it since.
- Users get the fixed image when they pull it again, and images built `FROM` it
  have to be rebuilt.
- To depend on an exact image, use its digest: `ghcr.io/opensmalltalk/vm@sha256:…`.

## Fixing a bug in the VM

The VMs of a release are compiled from the commit of its tag, so building its
Docker image again does not fix them. Merge the fix into Cog, which updates
`edge`, and make a new release.

If the new release is a fix for an older version, publish it without marking it as
"Latest", so that `latest` stays on the current release.
