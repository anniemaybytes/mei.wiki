Since we're using `debian/buster64` Vagrant Box that does not ship with VirtualBox kernel module by default we first need to install it before attempting to provision. Installation process is as follows:

Get VirtualBox Guest Additions ISO for your VirtualBox release from: http://download.virtualbox.org/virtualbox

Enter vagrant shell by typing `vagrant ssh` and issue following commands:
```sh
sudo su
wget [:vbox_iso_url]
apt-get update
apt-get dist-upgrade
apt-get install build-essential module-assistant dkms
reboot
```
Wait for the machine to reboot manually and again type `vagrant ssh`. Continue with these commands:
```sh
sudo su
m-a prepare
mount [:vbox_iso_filename] /media/cdrom
sh /media/cdrom/VBoxLinuxAdditions.run
apt-get autoremove
apt-get autoclean
umount /media/cdrom
rm [:vbox_iso_filename]
```

Exit Vagrant SSH console and type `vagrant reload`.
