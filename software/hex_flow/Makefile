SRC ?= test

all:
	riscv32-unknown-elf-gcc $(SRC).c -o $(SRC).elf -nostdlib -nostartfiles -march=rv32i -mabi=ilp32
	riscv32-unknown-elf-objcopy -O binary $(SRC).elf $(SRC).bin
	hexdump -v -e '1/4 "%08x\n"' $(SRC).bin > $(SRC).hex

clean:
	rm -f *.elf *.bin *.hex



riscv32-unknown-elf-objdump -d $(SRC).elf