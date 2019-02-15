In this step we will build the Barebox bootloader which will be used to load the Linux kernel from disk to memory and start the boot process.

### 1 Build the Barebox Bootloader

Create a folder named 10-barebox under ${CLFS}/build and enter it:
```
mkdir -p ${CLFS}/build/10-barebox
cd ${CLFS}/build/10-barebox
```

Clone the project from github:
```
git clone https://github.com/mh0fmann/eco32-barebox ./
```

The default configuration is sufficient enough for this guide so we don't need to do any changes and can generate it directly:
```
make ARCH=eco32 defconfig
```

Since Barebox can not be used as an alternative stage 2 bootloader together with the ECO32 disk tools we will create a version of Barebox that can be loaded from a dedicated partition.
To do so we build Barebox bundled together with a partition boot record:
```
make ARCH=eco32 CROSS_COMPILE=${CLFS}/toolchain/bin/eco32-unknown-linux-gnu- barebox.pbootblk
```

### 2 Copy the mkimage tool to the toolchain

The kernel needs the mkimage tool in order to build U-Boot or Barebox compatible kernel image

Copy the mkimage to the toolchain directory:
```
cp scripts/mkimage ${CLFS}/toolchain/bin/eco32-unknown-linux-gnu-mkimage
```