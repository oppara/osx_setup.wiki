## anyenv + pyenv

install

    % anyenv install pyenv
    % exec $SHELL -l

list all available versions

    % pyenv install -l

install python

    % export CFLAGS="-I$(xcrun --show-sdk-path)/usr/include -I$(brew --prefix openssl)/include -I$(brew --prefix readline)/include"
    % export LDFLAGS="-L$(brew --prefix openssl)/lib -L$(brew --prefix sqlite3)/lib -L$(brew --prefix readline)/lib"
    % export CPPFLAGS="-I$(brew --prefix sqlite3)/include"
    % pyenv install 3.3.3
    % unset CFLAGS 
    % unset LDLAGS
    % unset CPPFLAGS
    % pyenv global 3.3.3
    % pyenv rehash
    % python --version
    % pyenv versions

```
% sudo easy_install pip
% sudo pip install yamllint
```
