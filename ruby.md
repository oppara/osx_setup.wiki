## anyenv + rbenv


install

    % anyenv install rbenv
    % exec $SHELL -l


list all available versions

    % rbenv install -l

install ruby

    % brew install openssl
    % CONFIGURE_OPTS="--with-openssl-dir=/usr/local --with-readline-dir=/usr/local --with-iconv-dir=/usr" \
    rbenv install 2.4.2

    % rbenv global 2.4.2
    % rbenv rehash
    % ruby -v
    % rbenv versions


## gems

    % gem install bundler
    % rbenv rehash

* capistrano
* serverspec
* highline
* ansible_tools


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

## nokogiri

    % bundle config build.nokogiri --use-system-libraries