In this step we will build all the target tools that will be present on the Linux system.

### 1 Build and install Busybox

Create a folder named 11-busybox under ${CLFS}/build and enter it:

```
mkdir -p ${CLFS}/build/11-busybox
cd ${CLFS}/build/11-busybox
```

Extract the downloaded package and enter it:

```
tar -xf ${CLFS}/packages/busybox-1.28.2.tar.bz2
cd busybox-1.28.2
```