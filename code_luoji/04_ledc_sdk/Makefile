CROSS_COMPILE ?= arm-linux-gnueabihf-
NAME		  ?= ledc

CC 		:= $(CROSS_COMPILE)gcc
LD		:= $(CROSS_COMPILE)ld
OBJCOPY := $(CROSS_COMPILE)objcopy
OBJDUMP := $(CROSS_COMPILE)objdump
CFLAGS_BARE 	:= -march=armv7-a -mfpu=neon-vfpv4 -mfloat-abi=hard -marm \
				   -fno-pie -fno-builtin -fno-strict-aliasing \
				   -fcommon -fno-stack-protector -fno-tree-vectorize

OBJS 	:= start.o main.o

$(NAME).bin:$(OBJS)
	$(LD) -Timx6ul.lds -o $(NAME).elf $^
	$(OBJCOPY) -O binary -S $(NAME).elf $@
	$(OBJDUMP) -D -m arm $(NAME).elf > $(NAME).dis

%.o:%.s
	$(CC) -Wall -nostdlib -c -O2 $(CFLAGS_BARE) -o $@ $<
	
%.o:%.S
	$(CC) -Wall -nostdlib -c -O2 $(CFLAGS_BARE) -o $@ $<
	
%.o:%.c
	$(CC) -Wall -nostdlib -c -O2 $(CFLAGS_BARE) -o $@ $<
	
clean:
	rm -rf *.o $(NAME).bin $(NAME).elf $(NAME).dis
	
	
