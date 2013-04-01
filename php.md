#php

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
    zend_extension="/usr/local/php/xdebug.so"
    ; ; debug結果をファイルに書き込む
    ; xdebug.profiler_enable=1
    ; ; より詳細にdebugしたい場合 xdebug.profiler_enableかどちから
    ; xdebug.profiler_enable_trigger=1
    ; ; 結果のファイルの保存先 (default:tmp)
    ; xdebug.profiler_output_dir=/tmp


## 5系のpear

    % sudo pear config-set auto_discover 1
    % sudo pear install pear.phpunit.de/PHPUnit

    % sudo pear install pear.piece-framework.com/stagehand_testrunner

    % sudo pear channel-discover pear.phpmd.org
    % sudo pear channel-discover pear.pdepend.org
    % sudo pear install --alldeps phpmd/PHP_PMD

    % sudo pear install pear.phpunit.de/phpcpd

    % sudo pear install PHP_CodeSniffer

    % sudo pear channel-discover pear.cakephp.org
    % sudo pear install cakephp/CakePHP_CodeSniffer

    % cd /path/to/pear/PHP/CodeSniffer/Standards
    % sudo git clone https://github.com/klaussilveira/phpcs-psr PSR
	
    % sudo pear  install phpunit/PHPUnit_SkeletonGenerator

## 5系のpecl

    % sudo pecl install apc

設定 php.ini
    extension=apc.so
    apc.enabled=1
    apc.shm_size=128M
    apc.ttl=7200
    apc.user_ttl=7200
    apc.enable_cli=1
                                                                                       
## vim

関数辞書の書き出し

    % php -r '$f=get_defined_functions();echo join("\n",$f["internal"]);' | sort > php.dict