http://nodejs.org/

## nodenv
- https://github.com/OiNutter/nodenv
- https://github.com/OiNutter/node-build

install

    % git clone https://github.com/OiNutter/nodenv.git ~/.nodenv

~/.zshenv or ~/.bash_profile

    if test -d "/Users/oohara/.nodenv/bin"; then
        export PATH=$HOME/.nodenv/bin:$PATH
        eval "$(nodenv init -)"
     fi



install

    % brew install node

/usr/local/share/npm/bin をパスに追加しておく

## npm

    % npm install -g coffee-script
    % npm install -g recess connect uglify-js jshint
    % npm install -g mocha