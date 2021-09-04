We recommend using __Ubuntu 20.04 LTS__ as your development OS.   
macOS *may* work as well. But Windows users should consider dual-booting Ubuntu to ensure software compatibility

If you already have Ubuntu 20.04 or you are using macOS, skip to [Git/GitHub](https://github.com/packbionics/jetleg/wiki/Setting-up-your-development-environment#gitgithub)

## Windows Dual Booting
0. __Back up your stuff__ 
* Copy important documents to a secure location that won't get destroyed by a system failure
1. __Check how much free storage you have__
* We recommend allocating at least 64GB to Ubuntu   
* If your system does not have enough storage, let the team know and we will work something out for you  
2. __Shrink your drive__
* This can be done via "Disk Management" on Windows (search "create and format hard disk partitions")
* Right click on C: and then "Shrink Volume". Do not shrink more than you have in empty space 
* You are now left with some empty space on the hard drive for installing Ubuntu
3. __Create an Ubuntu bootable USB__
* Plug a USB stick (>4GB) into your machine
* Go to the [Ubuntu downloads page](https://ubuntu.com/download/desktop)
* Download the Ubuntu 20.04 LTS image
* Install [Rufus](https://rufus.ie/en/), which helps create the bootable USB
* Create the bootable USB by launching Rufus.  
  Select the image you downloaded in "Boot selection", ensure "Partition Scheme" is GPT, and "Target System" is UEFI. 
4. __Boot your machine on the Ubuntu USB__
* In Windows, search "Advanced startup options"
* Select "Restart now" under "Advanced startup
* Select "Use a device" as your boot option
* Select your bootable USB. It may be displayed as "UEFI <USB Name>"
* Upon restart, you will be greeted by some options in "GRUB". Select the "Install Ubuntu" option:

![](https://user-images.githubusercontent.com/59701038/132083399-764f9eaa-9a64-4115-8857-12248bc910eb.png)

5. __Install Ubuntu__
* The first few steps are straightforward. 
* For "Installation type", you should be able to choose "Install Ubuntu alongside Windows Boot Manager"
* Once everything is installed, you will need to remove the USB and reboot the machine

6. __Closing Remarks__
* Now that you have installed dual boot :fireworks: , you will need to specify your operating system upon each restart.
* Every time the machine boots, the GRUB menu will prompt you to select the operating system
* Sometimes Windows does weird stuff and your GRUB menu disappears, leaving you with only Windows boot option.  
  To fix, type the [following](https://askubuntu.com/a/1029386) into an Windows Administrator Command Prompt:  
  ```bcdedit /set {bootmgr} path \EFI\ubuntu\grubx64.efi```
* Dual booting causes weird stuff to happen with Windows time. To fix, run the [following](https://askubuntu.com/a/1126332) in the terminal:  
  ```sudo timedatectl set-local-rtc 1 --adjust-system-clock```

## Git/GitHub
Git should already be installed on Ubuntu.
One should generate ssh keys to allow for pushing on the terminal:

1. Create `.ssh` directory in home  
```mkdir -p $HOME/.ssh```
2. Change permissions to `0700` (read/write/execute only for owner)  
```chmod 0700 $HOME/.ssh```
3. Generate ssh key pair:  
```ssh-keygen```
4. Copy the output of the following command (your public key) to "SSH Keys" in the GitHub settings:  
```sudo cat ~/.ssh/id_rsa.pub```

![](https://user-images.githubusercontent.com/59701038/132082816-f6d636f4-a1f6-4db2-b0a1-589999a25036.png)

## Docker
1. [To install Docker, follow the instructions :)](https://docs.docker.com/engine/install/ubuntu/#install-using-the-repository)

## Webots