# homebrew

* [本家](http://mxcl.github.com/homebrew/)
* [Homebrew 使い方メモ](http://w.koshigoe.jp/study/?%5Bsystem%5D%5Bosx%5D+Homebrew+%BB%C8%A4%A4%CA%FD%A5%E1%A5%E2)

## インストール

    % /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
    % git clone git@github.com:oppara/dotfiles.git
    % cd dotfiles
    % brew bundle

[brew-file: Brewfileを扱うbrewallを改名した](http://rcmdnk.github.io/blog/2014/08/26/computer-mac-homebrew/)

## GCCで困った場合
    % brew tap homebrew/versions 
    % brew install gcc48
    % gcc -dumpversion 
    
以下でgcc/g++のシンボリックリンクを変更する。

    % sudo ln -sf /usr/local/bin/gcc-4.8 /usr/bin/gcc
    % sudo ln -sf /usr/local/bin/g++-4.8 /usr/bin/g++

4.2に戻す場合は以下にある。

/usr/llvm-gcc-4.2/bin

元の設定は以下

    % ls -l  /usr/bin/g++
    lrwxr-xr-x  1 root  wheel  12  8  6 16:08 /usr/bin/g++ -> llvm-g++-4.2
    % ls -l /usr/bin/gcc
    lrwxr-xr-x  1 root  wheel  12  8  6 16:08 /usr/bin/gcc -> llvm-gcc-4.2


## ncurses のインストールではまった場合

    configure: error: C++ preprocessor "/lib/cpp" fails sanity check

以下で対応

    % sudo ln -s /usr/bin/g++ /usr/bin/g++-4.2
    % sudo ln -s /usr/bin/gcc /usr/bin/gcc-4.2

