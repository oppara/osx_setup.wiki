https://github.com/oppara/osx_setup/blob/master/setup.d/php.sh

## php

[PHP 5.6/5.5/5.4/5.3 for OS X 10.6/10.7/10.8/10.9/10.10 as binary package](http://php-osx.liip.ch/)

    % curl -s https://php-osx.liip.ch/install.sh | bash -s 7.2
    % sudo  sh -c "echo 'date.timezone = Asia/Tokyo' > /usr/local/php5/php.d/99-my.ini"
    % export PATH=/usr/local/php5/bin:$PATH

## composer

```
% curl --silent --show-error https://getcomposer.org/installer | php -- --install-dir=/usr/local/bin --filename=composer

% composer selfupdate
% composer global update
% composer global show -s  
```

```
% composer global require hirak/prestissimo 
% composer global require stecman/composer-bash-completion-plugin dev-master
% composer global require squizlabs/php_codesniffer
% composer global require friendsofphp/php-cs-fixer
% composer global require phpunit/phpunit 
% composer global require phpmd/phpmd 
% composer global require phpstan/phpstan  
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

