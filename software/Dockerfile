FROM --platform=linux/amd64 ubuntu:22.04

ENV DEBIAN_FRONTEND=noninteractive

# Install dependencies
RUN apt-get update && apt-get install -y \
    build-essential bsdmainutils git curl \
    autoconf automake autotools-dev \
    libmpc-dev libmpfr-dev libgmp-dev \
    gawk make bison flex texinfo gperf libtool \
    patchutils bc zlib1g-dev libexpat1-dev \
     xxd \
    && rm -rf /var/lib/apt/lists/*

# Create toolchain directory
RUN mkdir -p /opt/riscv32i
WORKDIR /opt

# Clone toolchain
RUN git clone https://github.com/riscv/riscv-gnu-toolchain

WORKDIR /opt/riscv-gnu-toolchain

# Configure (RV32I, no QEMU for stability)
RUN ./configure --prefix=/opt/riscv32i --with-arch=rv32i --with-abi=ilp32 --disable-qemu

# Build toolchain (this is heavy)
RUN make -j$(nproc)

# Add toolchain to PATH
ENV PATH="/opt/riscv32i/bin:${PATH}"

# Workspace
WORKDIR /workspace

CMD ["/bin/bash"]