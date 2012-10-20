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

## solution

    % curl http://nextmarvel.net/blog/downloads/fixBrewLionPostgres.sh | sh




