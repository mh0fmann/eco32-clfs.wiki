# Preparations
Before you start building your custom linux distribution for the ECO32 you need do download and build a various number of packages and tools so make sure you follow this guide step by step and don't skip any!

### 1. Create the folder structure and initial shell variable

Create a folder somewhere on your drive where you have enough space to gather and build everything:
```
mkdir ~/clfs
```

Now we navigate to the folder and create a shell variable the will point to the directory we created so we can use it for upcoming paths.
```
cd ~/clfs
export CLFS=$(pwd)
```
From now on ${CLFS} points to the created directory.

Now it is time to create the basic folder structure for everything we needed during the build process:
```
mkdir -p ${CLFS}/{eco32,cross-tools,tools,packages,build}
```

### 2. Build the ECO32 Project
First we need to download or clone the ECO32 Project from github. It contains a variety of tools you need in order to build the disk image and the simulator to run everything.

Navigate to the newly created eco32 folder inside our clfs directory:
```
cd ${CLFS}/eco32
```

Clone the project:
```
git clone https://github.com/hgeisse/eco32 ./
```

Now we can build the project:
```
make -j 1
```

**NOTE:** It is absolutely necessary to build the project with not more than one thread or the build may fail due to dependencies while building the project. Issuing make with arguments -j 1 solves this issue.


### 3. Download various packages
Now we will download the rest of the packages we will need for the build.
The packages we need during the build are the following:
* GMP 6.1.2
* ISL 0.15
* MPC 1.0.3
* MPFR 3.1.3
* Busybox 1.28.2

Download all these packages to ${CLFS}/packages.

The Kernel, GCC, Binutils and musl-libc are not included here because we will obtain these directly from git.
The ports of these packages are not present in any upstream version. Using the source from git will give use the opportunity to build the latest ports and prevents complex patching of existing sources.

**NOTE:** Make sure to download the correct versions because these are confirmed to work. If you chose any other versions than the ones above it is at your own risk that something may not work!

# Build the cross toolchain

### 1 Extract and install the Linux headers

Create a folder name 01-linux-headers under ${CLFS}/build and enter it:
```
mkdir -p ${CLFS}/build/01-linux-headers
cd ${CLFS}/build/01-linux-headers
```

Clone the ECO32 Linux port from github:
```
git clone https://github.com/mh0fmann/eco32-linux ./
```

Now we can check and extract/install the linux headers:
```
make ARCH=eco32 headers_check
make ARCH=eco32 INSTALL_HDR_PATH=${CLFS}/tools headers_install
```

### 2 Build and install GMP
Create a folder name 02-gmp under ${CLFS}/build and enter it:
```
mkdir -p ${CLFS}/build/02-gmp
cd ${CLFS}/build/02-gmp
```

Extract the downloaded package and enter it:
```
tar -xf ${CLFS}/packages/gmp-6.1.2.tar.bz2
cd gmp-6.1.2
```

Configure the package to meet the required configuration:
```
./configure --prefix=${CLFS}/cross-tools --enable-cxx --disable-static
```

Now build and install GMP:
```
make
make install
```

### 3 Build and install MPFR
Create a folder name 03-mpfr under ${CLFS}/build and enter it:
```
mkdir -p ${CLFS}/build/03-mpfr
cd ${CLFS}/build/03-mpfr
```

Extract the downloaded package and enter it:
```
tar -xf ${CLFS}/packages/mpfr-3.1.3.tar.bz2
cd mpfr-3.1.3
```

Configure the package to meet the required configuration:
```
./configure --prefix=${CLFS}/cross-tools --disable-static --with-gmp=${CLFS}/cross-tools LDFLAGS="-Wl,-rpath,${CLFS}/cross-tools/lib"
```

Now build and install MPFR:
```
make
make install
```

### 4 Build and install MPC
Create a folder name 04-mpc under ${CLFS}/build and enter it:
```
mkdir -p ${CLFS}/build/04-mpc
cd ${CLFS}/build/04-mpc
```

Extract the downloaded package and enter it:
```
tar -xf ${CLFS}/packages/mpc-1.0.3.tar.gz
cd mpc-1.0.3
```

Configure the package to meet the required configuration:
```
./configure --prefix=${CLFS}/cross-tools --disable-static --with-gmp=${CLFS}/cross-tools --with-mpfr=${CLFS}/cross-tools LDFLAGS="-Wl,-rpath,${CLFS}/cross-tools/lib"
```

Now build and install MPC:
```
make
make install
```