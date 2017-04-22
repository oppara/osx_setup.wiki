#php

[PHP 5.6/5.5/5.4/5.3 for OS X 10.6/10.7/10.8/10.9/10.10 as binary package](http://php-osx.liip.ch/)

    % curl -s https://php-osx.liip.ch/install.sh | bash -s 5.6
    % sudo  sh -c "echo 'date.timezone = Asia/Tokyo' > /usr/local/php5/php.d/99-my.ini"
    % export PATH=/usr/local/php5/bin:$PATH

## composer

```
% cd ~/bin
% curl -sS https://getcomposer.org/installer | php
% mv composer.phar composer
% export PATH="$PATH:$HOME/.composer/vendor/bin"

% composer global require stecman/composer-bash-completion-plugin dev-master
% composer global require phpunit/phpunit
% composer global require phpunit/phpunit-skeleton-generator
% composer global require friendsofphp/php-cs-fixer
% composer global require squizlabs/php_codesniffer
% composer global require "fxp/composer-asset-plugin:^1.2.0"


% composer selfupdate
% composer global update
% composer global show -s  
```

Wordpress
```
% curl  "https://raw.githubusercontent.com/wp-cli/builds/gh-pages/phar/wp-cli.phar" -o ~/bin/wp
% chmod 0755 ~/bin/wp

% composer global require "wp-coding-standards/wpcs:*"                                                                                                                                                      
% phpcs --config-set installed_paths ~/.composer/vendor/wp-coding-standards/wpcs/ 
% phpcs -i
```

## vim

関数辞書の書き出し

    % php -r '$f=get_defined_functions();echo join("\n",$f["internal"]);' | sort > php.dict

## php4.4.9

iconv周りの修正
```diff
diff --git a/ext/iconv/iconv.c b/ext/iconv/iconv.c
index dc3b799..62fb3ca 100644
--- a/ext/iconv/iconv.c
+++ b/ext/iconv/iconv.c
@@ -84,7 +84,7 @@ ZEND_GET_MODULE(iconv)
 #endif

 #ifdef HAVE_LIBICONV
-#define iconv libiconv
+#define iconv iconv
 #endif

 /* {{{ prototypes */
```


### gettext
- 0.17を使う。0.18 は、_zif_setlocale なんたらかんたらとmake時に怒られる。
- with-libiconv-prefixを設定する
- 以下のパッチをあてる。

```diff
diff --git a/gettext-tools/gnulib-lib/stpncpy.c b/gettext-tools/gnulib-lib/stpncpy.c
index ca53ebb..5a97b84 100644
--- a/gettext-tools/gnulib-lib/stpncpy.c
+++ b/gettext-tools/gnulib-lib/stpncpy.c
@@ -31,7 +31,7 @@
 /* Copy no more than N bytes of SRC to DST, returning a pointer past the
    last non-NUL byte written into DST.  */
 char *
-__stpncpy (char *dest, const char *src, size_t n)
+__stncpy (char *dest, const char *src, size_t n)
 {
   char c;
   char *s = dest;
```

ホーム内にインストールする

    CFLAGS="-arch x86_64" CCFLAGS="-arch x86_64" CXXFLAGS="-arch x86_64" LDFLAGS="-arch x86_64" ./configure --prefix=~/usr  --with-libiconv-prefix=/usr  --without-emacs

## xdebug

設定 php.ini
```ini
zend_extension="/usr/local/php/xdebug.so"
; ; debug結果をファイルに書き込む
; xdebug.profiler_enable=1
; ; より詳細にdebugしたい場合 xdebug.profiler_enableかどちから
; xdebug.profiler_enable_trigger=1
; ; 結果のファイルの保存先 (default:tmp)
; xdebug.profiler_output_dir=/tmp
```

## 5系のpear

    % sudo pear upgrade-all
    % sudo pear config-set auto_discover 1
    % sudo pear channel-discover pear.phing.info
    % sudo pear install --alldeps phing/phing

    % sudo pear install pear.piece-framework.com/stagehand_testrunner
    % sudo pear install phpunit/DbUnit
    % sudo pear install phpunit/PHPUnit_Selenium
    % sudo pear install phpunit/PHPUnit_Story
    % sudo pear install phpunit/PHPUnit_SkeletonGenerator

CakePHP2系は、phpunit4系未対応

    % sudo pear install -o phpunit/PHPUnit-3.7.30

## 5系のpecl

    % sudo pecl install apc

設定 php.ini
```ini
extension=apc.so
apc.enabled=1
apc.shm_size=128M
apc.ttl=7200
apc.user_ttl=7200
apc.enable_cli=1

```

or

Zend OPcache

    % git clone https://github.com/zendtech/ZendOptimizerPlus.git

設定 php.ini
```ini
opcache.fast_shutdown=1
opcache.enable_cli=1
```
