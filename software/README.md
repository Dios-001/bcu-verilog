software: installing toolchain and running software
required: os - linux, arch- x86

1. Create docker container for installing toolchain 
```docker run -it --name my_x86_container -v my_data:/data ubuntu:22.04 bash```

then update the system
```
cd home
apt-get update && apt install make

```

install dependencies

```
apt-get install autoconf automake autotools-dev curl libmpc-dev \
        libmpfr-dev libgmp-dev gawk build-essential bison flex texinfo \
    gperf libtool patchutils bc zlib1g-dev git libexpat1-dev
```

2. installing toolchain (riscv32i)
create directory to store bin folder
```
sudo mkdir /opt/riscv32i
sudo chown root:root /opt/riscv32i
```

clone riscv toolchain repo
```
git clone https://github.com/riscv/riscv-gnu-toolchain riscv-gnu-toolchain-rv32i
cd riscv-gnu-toolchain-rv32i
git checkout 411d134
git submodule update --init --recursive
```

build 
```
mkdir build; cd build
../configure --with-arch=rv32i --prefix=/opt/riscv32i
make -j$(nproc)
```

verify and set path:

```
 ls /opt/riscv32i/bin
 export PATH=/opt/riscv32i/bin:$PATH
 ```