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

    % brew install rbenv ruby-build rbenv-bundler openssl
    % CONFIGURE_OPTS="--with-openssl-dir=/usr/local --with-readline-dir=/usr/local --with-iconv-dir=/usr" rbenv install 2.2.5
    % rbenv global 2.2.5
    % rbenv rehash
    % ruby -v


## bundler

    % brew install rbenv-bundler

    % rbenv global 2.2.5       # gemをインストールするバージョンを指定
    % gem install bundler
    % rbenv rehash

## gems

    % gem install bundler bundle  -no-ri --no-rdoc


* ansible_tools
* capistrano
* serverspec
* pit
* middleman
* chef
* berkshelf
* cucumber
* mechanize
* knife-solo
* geocoder
* calabash-cucumber
* sheet http://blog.glidenote.com/blog/2012/04/16/sheet/
