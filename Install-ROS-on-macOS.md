### Overview

Although not officially supported, running a virtual machine with UTM or VMWare Fusion works decently well.

Download Ubuntu server ISO here:

(M1) https://cdimage.ubuntu.com/releases/20.04/release/ubuntu-20.04.5-live-server-arm64.iso

(Intel) https://releases.ubuntu.com/20.04/ubuntu-20.04.5-desktop-amd64.iso

### UTM (preferred for M1)

1) Make sure you have [brew](https://brew.sh/) installed
2) `brew install --cask utm`
3) Install the downloaded OS from the iso file, make sure you enabled experimental GPU acceleration with OpenGL
4) Run `sudo apt install tasksel && sudo tasksel install ubuntu-desktop` to install GNOME (the display manager)

### VMWare (preferred for Intel)

1) Request a license to VMWare Fusion following this guide: https://its.umich.edu/computing/computers-software/software-services/software-information/vmware
2) M1: Download the preview here: https://customerconnect.vmware.com/downloads/get-download?downloadGroup=FUS-PUBTP-22H2, Intel: Download the regular version
3) Install the downloaded OS from the iso file, make sure you enable 3D acceleration