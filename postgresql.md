# PostgreSQL

install

    % brew install postgresql

init

    % initdb /usr/local/var/postgres -E utf8

start

    % pg_ctl -D /usr/local/var/postgres -l /usr/local/var/postgres/server.log start

stop

    % pg_ctl -D /usr/local/var/postgres stop -s -m fast


## problem

http://nextmarvel.net/blog/2011/09/brew-install-postgresql-on-os-x-lion/

> psql: could not connect to server: Permission denied  
>    Is the server running locally and accepting  
>    connections on Unix domain socket "/var/pgsql_socket/.s.PGSQL.5432"?

or

> createuser: could not connect to database postgres: could not connect to server: Permission denied  
>     Is the server running locally and accepting  
>     connections on Unix domain socket "/var/pgsql_socket/.s.PGSQL.5432"?

### solution

    % curl http://nextmarvel.net/blog/downloads/fixBrewLionPostgres.sh | sh

## usage

To have launchd start postgresql at login:

    % ln -sfv /usr/local/opt/postgresql/*.plist ~/Library/LaunchAgents

Then to load postgresql now:

    % launchctl load ~/Library/LaunchAgents/homebrew.mxcl.postgresql.plist

Or, if you don't want/need launchctl, you can just run:

    % pg_ctl -D /usr/local/var/postgres -l /usr/local/var/postgres/server.log start


## 追加設定
デフォルトのpsqlの設定を追加する

    % sudo vi /path/to/postgresql.conf
    以下を追加
    unix_socket_directory = '/var/pgsql_socket/'

    % sudo chmod 0777 /var/pgsql_socket/