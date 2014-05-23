## rbenv

https://github.com/sstephenson/rbenv

install

    % brew install rbenv ruby-build

~/.zshenv or ~/.bash_profile 
```shellscript
if test -x /usr/local/bin/rbenv; then
    eval "$(rbenv init -)"
    test -d "$HOME/.rbenv/bin" && PATH=$HOME/.rbenv/bin:$PATH
fi
```

list all available versions

    % rbenv install -l

install ruby

    % brew install openssl
    % CONFIGURE_OPTS="--with-openssl-dir=/usr/local --with-readline-dir=/usr/local --with-iconv-dir=/usr" rbenv install 2.0.0-p247
    % rbenv global 2.0.0-p247
    % rbenv rehash
    % ruby -v


## bundler

    % brew install rbenv-bundler

    % rbenv global 2.0.0-p247       # gemをインストールするバージョンを指定
    % gem install bundler
    % rbenv rehash

## gems

* bundler
* chef
* berkshelf
* middleman
* serverspec
* pit
* cucumber
* mechanize
* knife-solo
* capistrano
* geocoder
* calabash-cucumber
* sheet http://blog.glidenote.com/blog/2012/04/16/sheet/
