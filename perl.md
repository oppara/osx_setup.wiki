## plenv & perl-build

https://github.com/tokuhirom/plenv

    % brew install plenv 
    % brew install perl-build

To enable shims add to your profile:

  if which plenv > /dev/null; then eval "$(plenv init -)"; fi

list all available versions

    % plenv install -l

install perl

    % plenv install 5.18.0
    % plenv global 5.18.0
    % plenv rehash


    % plenv install-cpanm