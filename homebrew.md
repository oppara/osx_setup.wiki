# homebrew

* [本家](http://mxcl.github.com/homebrew/)
* [Homebrew 使い方メモ](http://w.koshigoe.jp/study/?%5Bsystem%5D%5Bosx%5D+Homebrew+%BB%C8%A4%A4%CA%FD%A5%E1%A5%E2)

## インストール

    $ sudo xcode-select --switch /Applications/Xcode.app
    $ /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
    $ SRC=$HOME/src/github.com/oppara 
    $ mkdir -p $SRC 
    $ cd $SRC 
    $ git clone git@github.com:oppara/osx_setup.git 
    $ cd osx_setup
    $ export HOMEBREW_CASK_OPTS="--appdir=/Applications" 
    $ brew bundle



