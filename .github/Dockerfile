ARG ARCH=aarch64
FROM ghcr.io/monkeyx-net/portmaster-build-templates/portmaster-builder:${ARCH}-latest
ARG ARCH
USER root

RUN apt-get update && apt-get install -y \
    libwayland-bin \
    software-properties-common \
    && add-apt-repository ppa:ubuntu-toolchain-r/test -y \
    && apt-get update && apt-get install -y \
    gcc-12 \
    g++-12 \
    && update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-12 100 \
    && update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-12 100 \
    && rm -rf /var/lib/apt/lists/*

COPY deps/ /tmp/deps/
RUN if [ "$ARCH" = "aarch64" ]; then \
        mv /tmp/deps/python3.11 /opt/python3.11 \
        && rm -f /opt/python3.11/pyvenv.cfg \
        && PYTHONHOME=/opt/python3.11 /opt/python3.11/bin/python3 -m ensurepip --upgrade \
        && PYTHONHOME=/opt/python3.11 /opt/python3.11/bin/python3 -m pip install --upgrade pip \
        && (PYTHONHOME=/opt/python3.11 /opt/python3.11/bin/python3 -m pip install --break-system-packages scons zstandard \
            || PYTHONHOME=/opt/python3.11 /opt/python3.11/bin/python3 -m pip install scons zstandard); \
    else \
        add-apt-repository ppa:deadsnakes/ppa -y \
        && apt-get update && apt-get install -y python3.11 python3.11-venv python3.11-distutils && rm -rf /var/lib/apt/lists/* \
        && python3.11 -m ensurepip --upgrade \
        && (python3.11 -m pip install --break-system-packages scons zstandard || python3.11 -m pip install scons zstandard); \
    fi \
    && rm -rf /tmp/deps

COPY dotnet/ /usr/share/dotnet/
ENV DOTNET_ROOT=/usr/share/dotnet
ENV PATH="/usr/share/dotnet:/root/.local/bin:${PATH}"
WORKDIR /workspace