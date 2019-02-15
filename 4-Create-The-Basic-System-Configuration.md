In this step we will create a basic system configuration that the kernel expects to be present.
It will provide a very basic system that can be enhanced later on.

### 1 Create remaining basic folder structure

First we create the remaining basic folder structure we know form unix like systems:
```
mkdir -p ${CLFS}/sysroot/{dev,mnt,etc,proc,root,sys,var/{run/,log/,}}
```

We will add a second non-root user called eco so we need a home directory for it as well:
```
mkdir -p ${CLFS}/sysroot/home/eco
```

### 2 Create symlink between /etc/mtab and /proc/mounts
```
ln -svf ../proc/mounts ${CLFS}/sysroot/etc/mtab
```

### 3 Create basic system files

Create password for user root and eco
```
cat > ${CLFS}/sysroot/etc/passwd << "EOF"
root:$1$QQPxxLDJ$8myxaWN23RDrA8z9lUmCT.:0:0:root:/root:/bin/ash
eco:$1$K8QU.Smk$Yme6UbhodChaA.lz2Wubk1:1000:1000:eco:/home/eco:/bin/ash
EOF
```

**NOTE:** The username and password for these users are equal to their name!

Create the basic groups:
```
cat > ${CLFS}/sysroot/etc/group << "EOF"
root::0:
bin::1:
eco::1000:
EOF
```

Create the hostname:
```
cat > ${CLFS}/sysroot/etc/HOSTNAME << "EOF"
eco32linux
EOF
```

Create shells file:
```
cat > ${CLFS}/sysroot/etc/shells << "EOF"
/bin/sh
/bin/ash
EOF
```