# "Visual Studio Code is unable to watch for file changes in this large workspace"
vim /proc/sys/fs/inotify/max_user_watches
# Add to the end of the file 
fs.inotify.max_user_watches=524288alias ll='ls -alF'
# Make happen!
sudo sysctl -p


# ~/.bashrc aliases
alias la='ls -A'
alias l='ls -CF'
alias cls='clear'
alias ls='la -lhap --block-size=M'