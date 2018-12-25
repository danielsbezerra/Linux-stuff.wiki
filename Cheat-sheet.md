# Linux Tips

## How to change root password in Ubuntu
sudo -i
passwd

OR set a password for root user in a single go:

sudo passwd root

Test it your root password by typing the following command:
su -

## Add aliases in ~/.bashrc 
alias ls="ls -lhap --block-size=M"

alias cls="clear"

## Distribution and version
$ cat /etc/os-release

## mount.cifs
sudo apt-get install smbclient

sudo apt-get install cifs-utils

sudo mount.cifs //<server>/<compartilhamento-windows> /mnt/<nome> -o user=dbezerra

## find
$ find ~ -name 'file-name'

## which
$ which httpd

# PATH
$ export PATH=$PATH:<added_path>

# Install ifconfig, netroute etc. 
$ apt-get install net-tools

# APT-CACHE – 5 Useful Basic Commands
## List all available packages
$ apt-cache <package-name>

## Find out package name and description of software
$ apt-cache search <package-name>
E.g.: $ apt-cache search vsftpd

## Check package information
$ apt-cache show <package-name>
E.g.: $ apt-cache show netcat

## Check dependencies for specific package
$ apt-cache showpkg <package-name>
E.g.: $ apt-cache showpkg vsftpd

## Check statistics of cache
$ apt-cache stats