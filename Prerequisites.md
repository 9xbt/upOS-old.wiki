# Linux prerequisites
- **make** (to run the build script)
- **nasm** (to assemble the os)
- **qemu** (to run the os)
- **mkisofs** (for making the iso)

To install these simply run the shell script for the distro you're using:
## Debian based distros
```shell
sudo apt-get install make
sudo apt-get install nasm
sudo apt-get install qemu
sudo apt-get install mkisofs
```

## Arch based distros
```shell
sudo pacman -S make
sudo pacman -S nasm
sudo pacman -S qemu
# note that if you use pacman you have to get cdrtools which contains mkisofs
sudo pacman -S cdrtools
```

# Windows prerequisites
- **nasm** (to assemble the os)
- **qemu** (to run the os)
- **cdrtools** (for making the iso)

Most of these can be found with a Google search.
(Note: I had to add all of them to the path before I could get it to work, most of them don't do by default.)