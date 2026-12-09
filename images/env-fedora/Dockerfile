FROM fedora:latest

# https://docs.astral.sh/uv/guides/integration/docker/
COPY --from=ghcr.io/astral-sh/uv:latest /uv /uvx /usr/local/bin/

# compilers and tools
RUN dnf install -y \
    ccache \
    gcc-c++ \
    git \
    python3

# For uv
ADD https://astral.sh/uv/install.sh /uv-installer.sh
RUN sh /uv-installer.sh && rm /uv-installer.sh
ENV PATH="/root/.local/bin/:$PATH"

# for 3rd-parties
RUN dnf install -y \
    autoconf \
    automake \
    cmake \
    intltool \
    libtool \
    libuuid-devel \
    m4 \
    make \
    pkgconfig

# for roc
RUN dnf install -y \
    alsa-lib-devel \
    cpputest-devel \
    doxygen \
    gengetopt \
    google-benchmark-devel \
    graphviz \
    libsndfile-devel \
    libunwind-devel \
    libuv-devel \
    openssl-devel \
    pulseaudio-libs-devel \
    ragel \
    scons \
    sox-devel \
    speexdsp-devel

# for fontconfig
ENV HOME=/home
RUN chmod a+wx /home
