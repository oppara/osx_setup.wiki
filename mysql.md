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


## usage

To connect:

    % mysql -uroot

To have launchd start mysql at login:

    % ln -sfv /usr/local/opt/mysql/*.plist ~/Library/LaunchAgents

Then to load mysql now:

    % launchctl load ~/Library/LaunchAgents/homebrew.mxcl.mysql.plist

Or, if you don't want/need launchctl, you can just run:

    % mysql.server start