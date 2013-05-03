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
    % brew install --universal gettext
    % brew install readline
    % brew install wget
    % brew install lv
    % brew install xz
    % brew install https://raw.github.com/oppara/osx_setup/master/homebrew/Library/Formula/vim.rb --with-features=huge --enable-interp=python,python3,ruby
    % brew install hg
    % brew install mercurial
    % brew install jsl
    % brew install libxml2
    % brew link libxml2
    % brew install https://raw.github.com/oppara/osx_setup/master/homebrew/Library/Formula/screen.rb
    % brew install cmigemo
    % brew install --zsh-completion git-now
    % brew install git-ftp
    % brew install hub
    % brew install the_silver_searcher
    % brew install imagemagick
    % brew install libvpx icu4c libmcrypt
    % brew install https://raw.github.com/oppara/osx_setup/master/homebrew/Library/Formula/t1lib.rb
    % brew install autoconf
    % brew install re2c
    % brew install jq
    % brew install tig
    % brew install memcached
    % brew install nkf

## GCC
    % brew tap homebrew/versions 
    % brew install gcc48
    % gcc -dumpversion 
    