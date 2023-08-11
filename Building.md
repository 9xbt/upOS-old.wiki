# Building
Building iDOS requires a script, it's not included with the repo because it can vary from computer to computer.

# Building on Linux
Before you can build it, you should set up a Makefile script. It should look like this:

```Makefile
all:
        make build
	qemu-system-x86_64 -cdrom kernel.iso

build:
	nasm -f bin -o kernel.bin src/kernel.asm
	mv kernel.bin bin/kernel.bin
	mkisofs -b kernel.bin -no-emul-boot -o kernel.iso bin/
	
clean:
	rm -rvf kernel.bin
	rm -rvf kernel.iso
```

To build, just run `make all` and it will automatically build & run.

# Building on Windows
Before you can build it, you should set up a batch script. It should look like this:

```Batch
nasm -f bin -o kernel.bin src/kernel.asm
move /Y kernel.bin bin
mkisofs -b kernel.bin -no-emul-boot -o kernel.iso bin/
qemu-system-x86_64 -cdrom kernel.iso
```

To build, simply run the batch file from explorer or cmd.