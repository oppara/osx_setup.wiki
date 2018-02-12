http://nodejs.org/

## anyenv + ndenv

install

    % anyenv install ndenv
    % exec $SHELL -l

list all available versions

    % ndenv install -l

install node

    % ndenv install v8.8.1
    % ndenv global v8.8.1
    % ndenv rehash
    % node --version
    % ndenv versions


## npm

    % npm i -g npm

    % npm i -g yarn
    % npm i -g eslint eslint-cli eslint_d
    % npm i -g eslint-config-airbnb eslint-plugin-import eslint-plugin-node 
    % npm i -g eslint-plugin-react eslint-plugin-jsx-a11y
    % npm i -g htmlhint
    % npm i -g js-beautify 
    % npm i -g jsonlint
    % npm i -g grunt-cli
    % npm i -g hicat 

    % npm i -g mocha chai mocha-sinon 

## yarn

    % brew install yarn --without-node
    # or
    % brew install yarn

## [textlint](https://github.com/textlint/textlint)

    % npm i -g textlint textlint-rule-max-ten 
    % npm i -g textlint-rule-preset-japanese textlint-rule-no-mix-dearu-desumasu
    % npm i -g textlint-rule-spellcheck-tech-word textlint-rule-prh

更新

    % npm up -g
