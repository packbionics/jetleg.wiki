We recommend using __Ubuntu 22.04 LTS__ as your development OS.   
macOS *may* work as well, but Windows users should consider dual-booting Ubuntu to ensure software compatibility

If you already have Ubuntu 22.04 or you are using macOS, skip to [Install ROS](https://github.com/packbionics/jetleg/wiki/Setting-up-your-Development-Environment/_edit#install-ros)

## Set Up Linux Environment

We advise choosing 1 of 3 methods of running Ubuntu on your system:

1. [Dual Boot Windows and Linux](https://github.com/packbionics/jetleg/wiki/How-to-Dual-Boot-Windows-and-Linux) (Best Performance)
2. Set up a virtual machine running Linux (Most Versatile)
3. Run your development environment in a Docker container (most limiting)

## Install ROS

To facilitate communication between the separate components of the Jetleg software architecure, we use [ROS 2 Humble](http://docs.ros.org/en/humble/). Please follow the tutorial for installing Humble found [here](http://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debians.html).

## Git/GitHub
Git should already be installed on Ubuntu.
One should generate ssh keys to allow for pushing on the terminal:

1. Generate ssh key pair:  
```bash
ssh-keygen
```
**Note:** When creating your key pair, you may choose to leave the default options. If you choose to add a passphrase, make sure to store it for safekeeping. The rest of these instructions assume you use the default options.


2. Copy the output of the following command (your public key) to "SSH Keys" in the GitHub settings:  
```bash
sudo cat ~/.ssh/id_rsa.pub
```

![](https://user-images.githubusercontent.com/59701038/132082816-f6d636f4-a1f6-4db2-b0a1-589999a25036.png)

If you do not like messing around the terminal with Git, you can also install nifty Git Clients such as Sublime Merge, GitHub Desktop, etc.

## Docker

We use Docker to easily package our software to run on the Jetson Nano as well as to set up a consistent testing environment. [To install Docker, follow the instructions :)](https://docs.docker.com/engine/install/ubuntu/#install-using-the-repository)
