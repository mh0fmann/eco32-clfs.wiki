In this step we will finally build the kernel itself.

### 1 Build the Linux kernel
Create a folder named 12-linux under ${CLFS}/build and enter it:
```
mkdir -p ${CLFS}/build/12-linux
cd ${CLFS}/build/12-linux
```

Clone the ECO32 Linux port from github:
```
git clone https://github.com/mh0fmann/eco32-linux ./
```