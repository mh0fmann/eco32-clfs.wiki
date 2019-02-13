# Preparations
Before you start building your custom linux distribution for the ECO32 you need do download and build a various number of packages and tools so make sure you follow this guide step by step and don't skip any!

### 1. Create the folder structure and initial shell variables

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
mkdir -p ${CLFS}/{eco32,tools,packages}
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