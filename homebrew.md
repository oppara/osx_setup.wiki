# Homebrew

* [本家](https://brew.sh/)

## インストール

    % /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"


## Brew Bundle

Brewfile ファイル作成する。

    % brew bundle dump -f

Brewfile ファイルから一括インストールする。

    % export HOMEBREW_CASK_OPTS="--appdir=/Applications" 
    % brew bundle



