OPENOCD = openocd
CC = arm-none-eabi-gcc
OBJCOPY = arm-none-eabi-objcopy
CFLAGS  = -mcpu=cortex-m3 -mthumb -O0 -g -Wall -nostdlib -mfloat-abi=soft
LDLIBS  = -lgcc

all: furuta_diag.hex

furuta_diag.elf: main.c startup_stm32f103.s stm32f103c8.ld
	$(CC) $(CFLAGS) -T stm32f103c8.ld -o $@ main.c startup_stm32f103.s $(LDLIBS)

furuta_diag.hex: furuta_diag.elf
	$(OBJCOPY) -O ihex $< $@

flash: furuta_diag.hex
	$(OPENOCD) \
		-f interface/stlink.cfg \
		-f target/stm32f1x.cfg \
		-c "program furuta_diag.hex verify reset exit"

clean:
	rm -f furuta_diag.elf furuta_diag.hex
