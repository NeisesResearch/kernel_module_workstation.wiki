## Prerequisites
* Repo Tool
* Docker

## Procedure
1. Grab the tutorial repo
```
mkdir sel4-tutorials-manifest &&
cd sel4-tutorials-manifest &&
repo init -u https://github.com/SEL4PROJ/sel4-tutorials-manifest &&
repo sync
```
# creating a Tutorial directory
mkdir tutorial
cd tutorial
# initialising the build directory with a tutorial exercise
../init --plat pc99 --tut camkes-vm-linux
# building the tutorial exercise
ninja