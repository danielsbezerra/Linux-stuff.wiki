# Linux Tips

## How to change root password in Ubuntu
sudo -i
passwd

OR set a password for root user in a single go:

sudo passwd root

Test it your root password by typing the following command:
su -

## Editar o ~/.bashrc para adicionar aliases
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

# PATH
$ export PATH=$PATH:<added_path>