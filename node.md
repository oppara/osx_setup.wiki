http://nodejs.org/

## nodenv
- https://github.com/OiNutter/nodenv
- https://github.com/OiNutter/node-build

install

    % git clone git://github.com/OiNutter/nodenv.git ~/.nodenv
    % git clone git://github.com/OiNutter/node-build.git ~/.nodenv/plugins/node-build

~/.zshenv or ~/.bash_profile

    if test -d "$HOME/.nodenv/bin"; then
        export PATH=$HOME/.nodenv/bin:$PATH
        eval "$(nodenv init -)"
     fi



install node

    % nodenv install 0.10.12
    % nodenv global 0.10.12
    % nodenv rehash

## homebrew

install

    % brew install node

/usr/local/share/npm/bin をパスに追加しておく

## npm

    % npm i -g yarn
    % npm i -g eslint eslint-cli grunt-cli eslint_d
    % npm i -g eslint-config-airbnb eslint-plugin-import eslint-plugin-react eslint-plugin-jsx-a11y
    % npm i -g hicat
    % npm i -g htmlhint
    % npm i -g js-beautify 
    % npm i -g jsonlint
    % npm i -g grunt-cli 

[textlint](https://github.com/textlint/textlint)

    % npm i -g textlint textlint-rule-max-ten 
    % npm i -g textlint-rule-preset-japanese textlint-rule-no-mix-dearu-desumasu
    % npm i -g textlint-rule-spellcheck-tech-word textlint-rule-prh

更新

    % npm up -g