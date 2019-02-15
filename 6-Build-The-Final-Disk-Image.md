In this step we will create the final disk image that can be used to boot the system build in this guide

### 1 Create the disk image
```
${CLFS}/eco32/build/bin/mkdisk ${CLFS}/disk.img 50M
```

### 2 partition the disk image

Copy the disk.part partition configuration file provided in this repository to the clfs directory and navigate to it.

Create the partitions on the disk image:
```
${CLFS}/eco32/build/bin/mkpart ${CLFS}/disk.img ${CLFS}/disk.part
```