#Welcome to the [remastersys-ubuntu](https://github.com/wallisonalves/remastersys-ubuntu-trusty-tahr) wiki!

# Remastersys For [Ubuntu](https://www.ubuntu.com/)

## Tutorial, copy and paste the following commands in the terminal:

`git clone https://github.com/wallisonalves/remastersys-ubuntu-trusty-tahr.git`

`sudo dpkg -i $HOME/remastersys-ubuntu-trusty-tahr/packaged/remastersys_3.0.6_all.deb`

`sudo apt-get -f install`

### Or

`git clone https://github.com/wallisonalves/remastersys-ubuntu-trusty-tahr.git`

`dpkg -b /$HOME/remastersys-ubuntu-trusty-tahr/ready-to-pack ~/`

`sudo dpkg -i remastersys_3.0.6_all.deb`

`sudo apt-get -f install`

### Or

### Download the package [remastersys_3.0.6_all.deb](https://raw.githubusercontent.com/wallisonalves/remastersys-ubuntu-trusty-tahr/master/packaged/remastersys_3.0.6_all.deb) and double-click on the package that will be opened by the package manager!

### Now to use the program to look in the application menu or type in the terminal:

`sudo remastersys`

## and see examples

> ubuntu@ubuntu:~$ sudo remastersys

> Usage of remastersys 3.0.6 is as follows:

> sudo remastersys backup|clean|dist [cdfs|iso] [filename.iso]

> Examples:

> sudo remastersys backup (to make a livecd/dvd backup of your system)

> sudo remastersys backup custom.iso (to make a livecd/dvd backup and call the iso custom.iso)

> sudo remastersys clean (to clean up temporary files of remastersys)

> sudo remastersys dist (to make a distributable livecd/dvd of your system)

> sudo remastersys dist cdfs (to make a distributable livecd/dvd filesystem only)

> sudo remastersys dist iso custom.iso (to make a distributable iso named custom.iso but only if the cdfs is already present)

> cdfs and iso options should only be used if you wish to modify something on the cd before the iso is created. An example of this would be to modify the isolinux portion of the livecd/dvd

> ubuntu@ubuntu:~$

# Ready!

# But remember the program is for personal use only and not to create a remastering!!!
