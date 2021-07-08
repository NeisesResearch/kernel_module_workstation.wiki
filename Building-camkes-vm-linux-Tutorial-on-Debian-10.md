## Prerequisites
1. Get the Docker tool and sel4 specific config files
```
curl -fsSL https://get.docker.com -o get-docker.sh &&
chmod +x get-docker.sh &&
./get-docker.sh
```
2. Get the Repo tool
```
mkdir ~/bin &&
PATH=~/bin:$PATH && 
curl https://storage.googleapis.com/git-repo-downloads/repo > ~/bin/repo &&
chmod a+x ~/bin/repo
```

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