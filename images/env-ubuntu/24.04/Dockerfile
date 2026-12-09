FROM ubuntu:24.04

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update

# compilers and tools
RUN apt-get install -y \
    ccache \
    clang \
    clang-14 \
    clang-15 \
    clang-16 \
    clang-17 \
    clang-18 \
    clang-19 \
    clang-format \
    g++ \
    g++-9 \
    g++-10 \
    g++-11 \
    g++-12 \
    g++-13 \
    g++-14 \
    git \
    python3 \
    curl \
    ca-certificates \
    valgrind

# For uv
ADD https://astral.sh/uv/install.sh /uv-installer.sh
RUN sh /uv-installer.sh && rm /uv-installer.sh
ENV PATH="/root/.local/bin/:$PATH"

# for 3rd-parties
RUN apt-get install -y \
    autoconf \
    automake \
    cmake \
    intltool \
    libtool \
    m4 \
    make \
    meson \
    pkg-config \
    uuid-dev

# for roc
RUN apt-get install -y \
    doxygen \
    gengetopt \
    graphviz \
    libasound2-dev \
    libbenchmark-dev \
    libcpputest-dev \
    libpulse-dev \
    libsndfile-dev \
    libsox-dev \
    libspeexdsp-dev \
    libssl-dev \
    libunwind-dev \
    libuv1-dev \
    pulseaudio \
    ragel \
    scons

# for pipewire
RUN apt-get install -y \
    libpipewire-0.3-dev \
    libspa-0.2-dev \
    pipewire \
    pipewire-bin \
    wireplumber \
    dbus

