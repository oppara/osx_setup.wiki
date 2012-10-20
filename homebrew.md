# homebrew

* [本家](http://mxcl.github.com/homebrew/)
* [Homebrew 使い方メモ](http://w.koshigoe.jp/study/?%5Bsystem%5D%5Bosx%5D+Homebrew+%BB%C8%A4%A4%CA%FD%A5%E1%A5%E2)

## インストール

    % ruby -e "$(curl -fsSkL raw.github.com/mxcl/homebrew/go)"

## Formula

    % brew install --universal gettext
    % brew install readline
    % brew install --with-pcre git
    % brew install --disable-etcdir zsh
        # /ect/shellsに/usr/local/bin/zshを追加
    % chsh -s /usr/local/bin/zsh
    % brew install tmux
    % brew install --wrap-pbcopy-and-pbpaste --wrap-launchctl reattach-to-user-namespace
    % brew install wget
    % brew install lv
    % brew install hg
    % brew install mercurial
    % brew install jsl
    % brew install libxml2
    % brew link libxml2
    % brew installhttps://raw.github.com/oppara/osx_setup/master/homebrew/Library/Formula/screen.rb
    % brew install https://raw.github.com/oppara/osx_setup/master/homebrew/Library/Formula/cmigemo.rb
    % brew install https://raw.github.com/oppara/osx_setup/master/homebrew/Library/Formula/vim.rb --with-features=huge --enable-interp=python,python3,ruby
    % brew install git-now
    % brew install imagemagick
    % brew install libvpx libjpeg icu4c libmcrypt libpng freetype
    % brew install https://raw.github.com/oppara/osx_setup/master/homebrew/Library/Formula/t1lib.rb
    % brew install autoconf
    % brew install  re2c


## PostgreSQL

    % brew install postgresql

    # init
    % initdb /usr/local/var/postgres -E utf8

    # start
    % pg_ctl -D /usr/local/var/postgres -l /usr/local/var/postgres/server.log start

    # stop
    % pg_ctl -D /usr/local/var/postgres stop -s -m fast

http://nextmarvel.net/blog/2011/09/brew-install-postgresql-on-os-x-lion/


## MySQL

    % brew install --with-blackhole-storage-engine --with-archive-storage-engine mysql

    # init
    % unset TMPDIR
    % mysql_install_db --verbose --user=`whoami` --basedir="$(brew --prefix mysql)" --datadir=/usr/local/var/mysql --tmpdir=/tmp

    # start
    % mysql.server start

    # stop
    % mysql.server stop

