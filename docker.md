
Docker Desktop をインストールしておく

```shell
% brew install docker-desktop
```

## colima

[colima](https://github.com/abiosoft/colima/tree/main) で動かす

### インストール

```shell
% brew install colima
```

### 起動

```shell
% colima start
```

### コンテナを動かしてみる

```shell
% docker run --rm -d --name caddy -p 80:80 caddy
```

### docker compose

```shell
% docker compose up  
docker: unknown command: docker compose
```

docker-compose をインストールして `~/.docker/config.json` にパスを追加する。

```shell
% brew install docker-compose
==> Caveats
Compose is a Docker plugin. For Docker to find the plugin, add "cliPluginsExtraDirs" to ~/.docker/config.json:
  "cliPluginsExtraDirs": [
      "/opt/homebrew/lib/docker/cli-plugins"
  ]
```

## 補完

```shell
% _DOCKER_APP="/Applications/Docker.app/Contents/Resources/etc"
% ln -s ${_DOCKER_APP}/docker.bash-completion $(brew --prefix)/etc/bash_completion.d/docker
% ln -s ${_DOCKER_APP}/docker-compose.bash-completion $(brew --prefix)/etc/bash_completion.d/docker-compose
```

and add `autoload -Uz compinit; compinit` to ~/.zshrc