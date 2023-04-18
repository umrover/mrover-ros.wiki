### Overview

Although not officially supported, running a virtual machine with VMWare Fusion or UTM works decently well.

Download Ubuntu server ISO here:

(M1) https://cdimage.ubuntu.com/releases/20.04/release/ubuntu-20.04.5-live-server-arm64.iso

(Intel) https://releases.ubuntu.com/20.04/ubuntu-20.04.5-desktop-amd64.iso

### VMWare Fusion Pro (recommended)

1) Request an account for the VMWare IT Academy following this guide: https://its.umich.edu/computing/computers-software/software-services/software-information/vmware
2) Visit this link and request a license for VMWare Fusion Pro (version 13.x as of writing): https://itacademy.vmware.com/catalog?pagename=Software-Licenses-Repository
3) Download VMWare Fusion **Pro** from https://www.vmware.com/products/fusion/fusion-evaluation.html and install it
4) Install the downloaded OS from the .iso file
5) ADVANCED: Enable "Accelerate 3D Graphis" under "Settings > Display" for the VM. In the VM install the latest Mesa drivers `sudo add-apt-repository ppa:kisak/kisak-mesa && sudo apt update && sudo apt upgrade`. Also install the latest Linux kernel `sudo add-apt-repository ppa:cappelikan/ppa && sudo apt update && sudo apt install mainline`. Kernel version `6.2.11` worked as of writing this. Note the header apt package may fail to install but that is okay.

### UTM (second open source option)

1) Make sure you have [brew](https://brew.sh/) installed
2) `brew install --cask utm`
3) Open the UTM application (through launchpad or `cmd-space` then search UTM)
4) Select the plus button then click virtualize, then click other then click browse then choose the iso file you downloaded
5) Enable GPU acceleration and then launch the VM and let ubuntu server install
6) Run `sudo apt update && sudo apt install tasksel && sudo tasksel install ubuntu-desktop` to install GNOME (the display manager)
7) Run `sudo reboot` after that finishes
8) If you boot to a blinking cursor, shut down the VM, go to settings, find the USB disk drive, and delete it. Then start the VM again. Let us know if you need help with this step.