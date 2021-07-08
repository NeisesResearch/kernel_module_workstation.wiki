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
2. Create a project directory
```
mkdir tutorial
cd tutorial
../init --plat pc99 --tut camkes-vm-linux --solution
```
3. Enter the Docker instance and navigate to the tutorial_build directory, which is a sibling directory of tutorial
```
cmake -DKernelHugePage=OFF . &&
ninja
```