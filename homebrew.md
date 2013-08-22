# homebrew

* [本家](http://mxcl.github.com/homebrew/)
* [Homebrew 使い方メモ](http://w.koshigoe.jp/study/?%5Bsystem%5D%5Bosx%5D+Homebrew+%BB%C8%A4%A4%CA%FD%A5%E1%A5%E2)

## インストール

    % ruby -e "$(curl -fsSkL raw.github.com/mxcl/homebrew/go)"

## Formula

Formula のアップデート

    % brew install --with-pcre git
    % brew update


[mac の zsh で日本語の濁点・半濁点付き仮名を正常に補完できる様にする](http://blog.asial.co.jp/1043)

    % brew tap waltarix/customs
    % brew install --disable-etcdir waltarix/customs/zsh
        # /ect/shellsに/usr/local/bin/zshを追加
    % chsh -s /usr/local/bin/zsh
    % brew install waltarix/customs/tmux

    % brew install --wrap-pbcopy-and-pbpaste --wrap-launchctl reattach-to-user-namespace
    % brew install zsh-completions 
    % brew install vim
    % brew install --universal gettext
    % brew install readline
    % brew install wget
    % brew install lv
    % brew install xz
    % brew install svn
    % brew install hg
    % brew install jsl
    % brew install libxml2
    % brew install cmigemo
    % brew install git-ftp
    % brew install hub
    % brew install the_silver_searcher
    % brew install imagemagick
    % brew install libvpx icu4c libmcrypt
    % brew install autoconf
    % brew install re2c
    % brew install jq
    % brew install tig
    % brew install memcached
    % brew install nkf
    
    % openssl version
    % brew install openssl
    % brew link openssl --force
    % exec $SHELL -l
    % openssl version

    % brew tap homebrew/dupes 
    % export CC=gcc
    % brew install --HEAD -f --use-llvm screen 

## GCC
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


## ncurses のインストールではまる

    configure: error: C++ preprocessor "/lib/cpp" fails sanity check

以下で対応

    % sudo ln -s /usr/bin/g++ /usr/bin/g++-4.2
    % sudo ln -s /usr/bin/gcc /usr/bin/gcc-4.2

## git-now

[gist](https://gist.github.com/oppara/6120377)