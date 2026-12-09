FROM debian:stable

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update

RUN apt-get install -y \
    autoconf \
    automake \
    ccache \
    cmake \
    g++ \
    gengetopt \
    git \
    intltool \
    libtool \
    make \
    meson \
    pkg-config \
    qemu-user \
    ragel \
    scons \
    wget \
    xz-utils

ARG VERSION

# toolchain
RUN TOOLCHAIN="aarch64-none-linux-gnu"; \
    ARCH="x86_64"; \
    ARCHIVE="arm-gnu-toolchain-${VERSION}-${ARCH}-${TOOLCHAIN}"; \
    MIRROR="https://gitlab.arm.com/api/v4/projects/tooling%2Fgnu-toolchains-for-arm/packages/generic/gnu-toolchain"; \
    cd /tmp && \
    wget -O "${ARCHIVE}.tar.xz" "${MIRROR}/${VERSION}/${ARCHIVE}.tar.xz" && \
    wget -O "${ARCHIVE}.tar.xz.sha256asc" "${MIRROR}/${VERSION}/${ARCHIVE}.tar.xz.sha256asc" && \
    sha256sum -c "${ARCHIVE}.tar.xz.sha256asc" && \
    tar -C /opt -xJf "${ARCHIVE}.tar.xz" && \
    rm "${ARCHIVE}.tar.xz" "${ARCHIVE}.tar.xz.sha256asc" && \
    mv /opt/${ARCHIVE} /opt/toolchain

# libc
RUN cp -a /opt/toolchain/aarch64-none-linux-gnu/libc/lib/* \
    /opt/toolchain/aarch64-none-linux-gnu/lib && \
    cp -a /opt/toolchain/aarch64-none-linux-gnu/libc/lib64/* \
    /opt/toolchain/aarch64-none-linux-gnu/lib64

# sysroot
RUN ln -s /opt/toolchain/aarch64-none-linux-gnu \
    /opt/sysroot

# path
ENV PATH="/opt/toolchain/bin:${PATH}"
