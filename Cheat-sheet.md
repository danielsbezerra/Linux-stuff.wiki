# Dicas Linux

## Editar o ~/.bashrc para adicionar aliases
alias ls="ls -lhap --block-size=M"

alias cls="clear"

## Distribuição e versão
$ cat /etc/os-release

## mount.cifs
sudo apt-get install smbclient

sudo apt-get install cifs-utils

sudo mount.cifs //<ip>/<compartilhamento-windows> /mnt/<nome> -o user=dbezerra

## find
$ find ~ -name 'file-name'

# PATH
$ export PATH=$PATH:<added_path>