# Introduction

At long last, I have managed to get a CUDA installation working reliably alongside our ROS environments without breaking things (so far). Here are the steps you need to take:

# Prep

Of course you need to make sure that you have the essentials

`sudo apt-get install build-essential`

Before we begin purge all drivers from your computer. This is important so as to not have any residual libraries

`sudo apt-get purge nvidia-*`

Download new drivers by going to [the CUDA download area](https://developer.nvidia.com/cuda-downloads) and download the CUDA 8.0 '.run' drivers for Debian/Ubuntu. It should be of the style:

`cuda_7.5.18_linux.run`

Separately extract new CUDA and nVidia drivers:
```
mkdir ~/Downloads/nvidia_installers;
cd ~/Downloads
./cuda_7.5.18_linux.run -extract=~/Downloads/nvidia_installers;
```

"Blacklisting" the nouveau file will make it so that nothing goes unstable from its removal, but will never be used  while you have an nVidia driver. Create the file that will do this by creating a file called `/etc/modprobe.d/blacklist-nouveau.conf` and filling it with the two lines: `blacklist nouveau` and `option nouveau modset=0`. You can do this with the following commands:
```
sudo cat /etc/modprobe.d/blacklist-nouveau.conf
echo "blacklist nouveau" >> /etc/modprobe.d/blacklist-nouveau.conf
echo "options nouveau modset=0" >> /etc/modprobe.d/blacklist-nouveau.conf
```

Add this to your machine's driver list:
`sudo update-initramfs -s`

**All commands from this point fowa**

# Installing the drivers and CUDA

Restart your computer. nothing should have changed, but the image of your login screen may look distorted with nouveau blacklisted and no current nVidia driver. Type `Alt`+`Ctrl`+`F1` to change to headless mode, and login with your usual username and password. 