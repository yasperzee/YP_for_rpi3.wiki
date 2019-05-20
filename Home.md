Welcome to the YP_for_rpi3 wiki!

# YoctoProject(YP) for Raspberry pi3 & UBUNTU
## UBUNTU 18.04 configuration for YP2.6 - THUD:
## UBUNTU 19.04 configuration for YP2.7 - WARRIOR:
## **Following list shows the required packages by function given a supported Ubuntu or Debian Linux distribution:**

**_Essentials: Packages needed to build an image on a headless system:_**

$ sudo apt-get install gawk wget git-core diffstat unzip texinfo gcc-multilib build-essential chrpath \    
socat cpio python python3 python3-pip python3-pexpect xz-utils debianutils iputils-ping

**_Documentation:_** Packages needed if you are going to build out the Yocto Project documentation manuals:

$ sudo apt-get install make xsltproc docbook-utils fop dblatex xmlto
                       
**_OpenEmbedded Self-Test(oe-selftest): Packages needed if you are going to run oe-selftest:_**
$ sudo apt-get install python-git

## Create folders and clone layers 

mkdir ~/yoctoproject
cd yoctoproject
git clone -b thud git://git.yoctoproject.org/poky.git poky-thud

cd poky-thud
git clone -b thud git://git.openembedded.org/meta-openembedded
git clone -b thud git://git.yoctoproject.org/meta-raspberrypi
git clone -b thud https://github.com/meta-qt5/meta-qt5

meta-rpi used as reference only, so not added to bblayers.conf
git clone -b thud git://github.com/jumpnow/meta-rpi

personal layer goes to  ~/projects/rpi
git clone https://github.com/yasperzee/meta-zee

## Initialize the byuild environment & run the first clean build
### Create build folder
mkdir  ~/yoctoproject/rpibuild/build/conf
copy bblayers.conf.ref from meta-zee/conf to rpibuild/build/conf and rename it to bblayers.conf
copy local.conf.ref from meta-zee/conf to rpibuild/build/conf and rename it to local.conf

source ~/yoctoproject/poky-thud/oe-init-build-env ~/yoctoproject/rpibuild/build

bitbake zee-rpi3-base-image

## BUILD TOOLCHAIN FOR QT5
________