```
% brew install python3
% python3 -V
% pip3 install yamllint
```


## python3 + virtualenv

```
% brew install python3
% python3 -V
% which pip3
% pip3 install virtualenv
```
```
% mkdir path/to/dev && cd $_
% virtualenv --python=/usr/local/bin/python3 --no-site-packages env

% source env/bin/activate
(env) % pip install boto3 
(env) % pip freeze
(env) % deactivate
```


## anyenv + pyenv

[2018年のPythonプロジェクトのはじめかた](https://qiita.com/sl2/items/1e503952b9506a0539ea)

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


