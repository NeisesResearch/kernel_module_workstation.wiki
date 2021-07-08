original tutorial: https://docs.sel4.systems/Tutorials/camkes-vm-linux

## Prerequisites
1. Get the Docker tool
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
3. Ensure Nested Virtualization is enabled. If `cat /sys/module/kvm_intel/parameters/nested` does not return 'Y' please see "Enabling Nested Virtualization" below.
4. Ensure Virtualization is enabled in your BIOS: https://bce.berkeley.edu/enabling-virtualization-in-your-pc-bios.html

## Enabling Nested Virtualization
1. First ensure qemu-kvm is updated.
```
sudo apt-get update &&
sudo apt install qemu-kvm
```
2. Ensure your user is in the kvm group. If there is no output from `groups | grep kvm` then do `ls -l /dev/kvm` to see something like
```
crw-rw----+ 1 root kvm 10, 232 Jun 30 09:13 /dev/kvm
```
3. In this case you would add yourself to the "kvm" group. You will need to log out and log back in for this to take effect.
```
sudo usermod -aG kvm my_username
```
4. Enable nested virtualization: https://www.linux-kvm.org/page/Nested_Guests
```
echo "options kvm-intel nested=Y" >> /etc/modprobe.d/kvm_intel.conf
```
5. Reset the kvm module
```
modprobe -r kvm-intel &&
modprobe kvm &&
modprobe kvm-intel
```
6. Check whether nested virtualization is truly enabled.
```
cat /sys/module/kvm_intel/parameters/nested
```

# Procedure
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
3. Enter the Docker instance
```
THIS_DIR=`pwd` &&
git clone https://github.com/seL4/seL4-CAmkES-L4v-dockerfiles.git myDockerFiles &&
cd myDockerFiles &&
make user HOST_DIR=`THIS_DIR`
```
4. Navigate to the tutorial_build directory. Configure the project not to use huge pages (CPU dependent) and build
```
cmake -DKernelHugePage=OFF . &&
ninja
```
5. Not in the docker instance, execute the following simulation command:
```
sudo ./simulate --machine q35,accel=kvm,kernel-irqchip=split --mem-size 2G --extra-cpu-opts "+vmx" --extra-qemu-args="-enable-kvm -device intel-iommu,intremap=off -net nic,model=e1000"
```


