### Overview

Although not officially supported, running a virtual machine with VMWare Fusion or UTM works decently well.

Download Ubuntu server ISO here:

(M1, choose 64-bit ARM server) https://cdimage.ubuntu.com/releases/focal/release/

(Intel, choose 64-bit AMD64 server) https://releases.ubuntu.com/focal/

### VMWare Fusion Pro (recommended)

1) Request an account for the VMWare IT Academy following this guide: https://its.umich.edu/computing/computers-software/software-services/software-information/vmware
2) Visit this link and request a license for VMWare Fusion Pro (version 13.x as of writing): https://itacademy.vmware.com/catalog?pagename=Software-Licenses-Repository
3) Download VMWare Fusion **Pro** from https://www.vmware.com/products/fusion/fusion-evaluation.html and install it
4) Install the downloaded OS from the .iso file
5) ADVANCED: Enable "Accelerate 3D Graphis" under "Settings > Display" for the VM. In the VM install the latest Mesa drivers `sudo add-apt-repository ppa:kisak/kisak-mesa && sudo apt update && sudo apt upgrade`. Also install the latest Linux kernel `sudo add-apt-repository ppa:cappelikan/ppa && sudo apt update && sudo apt install mainline`. Kernel version `6.2.11` worked as of writing this. Note the header apt package may fail to install but that is okay.

### UTM (second open source option)

1) Make sure you have [brew](https://brew.sh/) installed
2) Run `brew install --cask utm` from your terminal
3) Open the UTM application (through launchpad or `cmd-space` then search UTM)
4) Select the plus button, click virtualize, click other, click browse, then choose the iso file you downloaded. Continue
5) Launch the VM and let ubuntu server install
6) On the hardware page, set it to how much you want (suggested: around 3/4 to all of your computer's memory). Continue
7) On the storage page, set to 64GB, but if your computer doesn't have that much empty storage, set to at least 32GB. Continue
8) Shared Directory: Continue
9) Continue
10) Enter for install
11) Continue without updating
12) Select keyboard is English: Done
13) Network connection: Done
14) Proxy: Done
15) Ubuntu archive mirror: Done
16) Guided storage configuration: [X] Use entire disk and [X] Set up this disk as LVM group, arrow down to done
17) Storage configuration: Done
18) Confirm destructive action: Continue
19) Profile setup: Names can be whatever you want
20) Featured Server snap: don’t need to select any, can install later if needed. Done
21) Wait for “subiquity/Late/run” then arrow down to Reboot Now
22) If you boot to a blinking cursor, shut down the VM, go to settings (three lines with circles in top right), find the USB disk drive, and delete it. Then start the VM again
23) Enter username, then password (set during profile setup)
24) Run `sudo apt update && sudo apt install tasksel && sudo tasksel install ubuntu-desktop` to install GNOME (the display manager)
25) After installing packages (100%), run `sudo reboot`
26) Livepath, don’t need to set up: Next. Help improve, pick then click next. Privacy: Next