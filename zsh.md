## ログインシェルの変更

```
$ sudo sh -c "echo '/opt/homebrew/bin/zsh' >> /etc/shells"
$ chsh -s '/opt/homebrew/bin/zsh'
```


## completions

Docker

```
% curl -fLo /usr/local/share/zsh-completions/_docker https://github.com/docker/docker/raw/master/contrib/completion/zsh/_docker
% curl -fLo /usr/local/share/zsh-completions/_docker-compose https://github.com/docker/compose/blob/master/contrib/completion/zsh/_docker-compose
% curl -fLo /usr/local/share/zsh-completions/_docker-machine https://raw.githubusercontent.com/docker/machine/master/contrib/completion/zsh/_docker-machine
% exec $SHELL -l
```
