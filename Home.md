The goal is to quickly set up my dotfiles on any computer (college, library...) with Linux and an internet connection. 
To make vim work with its .vimrc, an additional requirement is the curl package. The first time vim is opened, there will be error messages and things may look weird as it installs all the plugins and the theme.

The instructions to get the dotfiles on the home directory, avoiding any conflicts, are

    git fetch --all
    git reset --hard origin/master
    git pull origin master

