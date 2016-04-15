1) Ajouter les composants "non-free" dans /etc/apt/sources.list :+1: 

    deb http://ftp.us.debian.org/debian/ jessie main contrib  non-free
    deb http://security.debian.org/ jessie/updates main contrib non-free

2) Update apt:
`sudo apt-get update`

3) Installer les packages nécessaire :
`apt-get install linux-headers-$(uname -r|sed 's,[^-]*-[^-]*-,,') broadcom-sta-dkms`

4) Unload les modules pas nécessaires :
`modprobe -r b44 b43 b43legacy ssb`

5) Load wl module: 
`modprobe wl`

Reboot, Enjoy !!!


NOTES: 
Pour connaitre le modèle de sa carte Wifi : 
`lspci -nn | grep -i wireless`

