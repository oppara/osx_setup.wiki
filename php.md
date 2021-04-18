https://github.com/oppara/osx_setup/blob/master/setup.d/php.sh

[macOS 11.0 Big Sur Apache Setup: Multiple PHP Versions | Grav CMS](https://getgrav.org/blog/macos-bigsur-apache-multiple-php-versions)

## [Composer](https://getcomposer.org/)

```
% composer selfupdate
% composer global update
% composer global show -s  
```

## [PHPStan](https://github.com/phpstan/phpstan)

```
% phpstan analyse src tests
```

## PHP-CS-Fixer

[PHP-CS-Fixer Configurator](https://mlocati.github.io/php-cs-fixer-configurator/)

## phpcs

[php-fig-rectified/psr2r-sniffer](https://github.com/php-fig-rectified/psr2r-sniffer)

```
% composer global require fig-r/psr2r-sniffer
% ln -s $HOME/.composer/vendor/fig-r/psr2r-sniffer/PSR2R $HOME/.composer/vendor/squizlabs/php_codesniffer/src/Standards/. 
% phpcs -i 
% phpcs --standard=PSR2R -e 

namespace関連のチェック
% phpcs -p --colors --standard=PSR2R \
    --sniffs=PSR2R.Namespaces.UnusedUseStatement,PSR2R.Namespaces.UseInAlphabeticalOrder \
    /path/to/target
```




## vim

関数辞書の書き出し

    % php -r '$f=get_defined_functions();echo join("\n",$f["internal"]);' | sort > php.dict

