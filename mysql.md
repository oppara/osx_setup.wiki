# MySQL

install

    % brew install --enable-memcached --with-blackhole-storage-engine --with-archive-storage-engine mysql

init

    % unset TMPDIR
    % mysql_install_db --verbose --user=`whoami` --basedir="$(brew --prefix mysql)" --datadir=/usr/local/var/mysql --tmpdir=/tmp

start

    % mysql.server start

stop

    % mysql.server stop

