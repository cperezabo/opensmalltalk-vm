# Headless OpenSmalltalk VM (squeak.cog.spur, 64-bit) for x86_64 and ARM64.
# It packages the Linux VMs that CI publishes as release assets; nothing is
# compiled here. VM_RELEASE is the release tag to take them from, e.g.
#   docker build --build-arg VM_RELEASE=latest-build -t opensmalltalk/vm deploy/docker

FROM --platform=$BUILDPLATFORM ubuntu:22.04 AS download

# The repository that has the release, so that a fork can package its own VMs.
ARG VM_REPOSITORY=OpenSmalltalk/opensmalltalk-vm
ARG VM_RELEASE=latest-build
ARG TARGETARCH

ADD https://github.com/${VM_REPOSITORY}/releases/download/${VM_RELEASE}/squeak.cog.spur_linux64x64.tar.gz /tmp/vm-amd64.tar.gz
ADD https://github.com/${VM_REPOSITORY}/releases/download/${VM_RELEASE}/squeak.cog.spur_linux64ARMv8.tar.gz /tmp/vm-arm64.tar.gz
RUN mkdir /opt/osvm && tar -xzf /tmp/vm-${TARGETARCH}.tar.gz -C /opt/osvm --strip-components 1


# The same distribution as the CI runners that build the VMs.
FROM ubuntu:22.04

# Links the image published to the GitHub container registry to this repository.
LABEL org.opencontainers.image.source=https://github.com/OpenSmalltalk/opensmalltalk-vm

# Why each dependency is installed:
#
# tini
#   Runs as PID 1 and starts the VM as its child. The kernel ignores signals
#   that PID 1 has no handler for, and the VM installs no SIGTERM handler, so
#   as PID 1 it would ignore docker stop until killed 10 s later. tini
#   forwards every signal to the VM and reaps orphaned processes, such as
#   those an image starts with OSProcess. An image that wants to clean up on
#   SIGTERM can still receive it (UnixOSProcessPlugin forwards signals to
#   Smalltalk semaphores).
#
# libuuid1
#   Linked by UUIDPlugin.
#
# libssl3
#   Loaded by SqueakSSL with dlopen at run time, so ldd does not show it.
#
# ca-certificates
#   The store SqueakSSL verifies servers against.
RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        tini \
        libuuid1 \
        libssl3 \
        ca-certificates \
    && rm -rf /var/lib/apt/lists/*

COPY --from=download /opt/osvm /opt/osvm

WORKDIR /work

# Without -vm-display-null the VM tries the framebuffer and exits; without
# -vm-sound-null it reports PulseAudio errors.
ENTRYPOINT ["tini", "--", "/opt/osvm/squeak", "-vm-display-null", "-vm-sound-null"]
