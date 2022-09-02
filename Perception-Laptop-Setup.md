Some of the versions here are pinned. Make sure you update them if there are newer versions!

## Install Ubuntu

Download Ubuntu 20.04 from here: https://releases.ubuntu.com/20.04/ and make a bootable disk with Rufus: https://github.com/pbatard/rufus/releases (if you are on Windows)

### Update all Packages Post-Install

`sudo apt update && sudo apt upgrade`

## Install CUDA

https://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html#ubuntu-installation

`wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2004/x86_64/cuda-keyring_1.0-1_all.deb -O cuda_keyring.deb`

`sudo apt install ./cuda_keyring.deb`

`sudo apt update && sudo apt install cuda`

## Install ZED SDK

https://www.stereolabs.com/developers/release/

`wget https://download.stereolabs.com/zedsdk/3.7/cu117/ubuntu20 -O ZED_Installer`

`chmod +x ./ZED_Installer`

`./ZED_Installer`

Spam enter, all the default settings are good enough