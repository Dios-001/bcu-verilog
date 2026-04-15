software: installing toolchain and running software
required: os - linux, arch- x86

1. Create docker container for installing toolchain 
docker build --platform=linux/amd64 -t riscv32i-env .
riscv32-unknown-elf-objdump -d $(SRC).elf
docker run -it \
  --name riscv_dev \
  -v $(pwd):/workspace \
  riscv32i-env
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

# now the path is set and compiler installed, create a process for conversion of c file to hex file 
 install hexdump to convert elf to hex 
 ```
 apt update
apt install bsdmainutils -y
```
```
 riscv32-unknown-elf-objcopy -O binary test.elf test.bin
 hexdump -v -e '1/4 "%08x\n"' test.bin > test.hex
 1/4 "%08x\n"
 ```

👉 Read:
```
1/4 → 4 bytes at a time (32-bit instruction)
%08x → print as 8-digit hex
\n → new line per instruction
```


build script .sh file or make: 


