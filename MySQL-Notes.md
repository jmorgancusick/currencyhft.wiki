## Connecting to remote MySQL DB

`mysql -u sdd -p -h currencyhft.com`

**Note:** use given password in slack


## Installation and Other  Notes

* [Install MySQL on Ubuntu](https://www.digitalocean.com/community/tutorials/how-to-install-mysql-on-ubuntu-14-04)

    `sudo apt-get install mysql-server`

* [Create new user and grant permissions](https://www.digitalocean.com/community/tutorials/how-to-create-a-new-user-and-grant-permissions-in-mysql)

    `CREATE USER 'newuser'@'localhost' IDENTIFIED BY 'password';`

    `GRANT ALL PRIVILEGES ON * . * TO 'newuser'@'localhost';`

    `FLUSH PRIVILEGES;`

* [Granting user access from any IP address](http://stackoverflow.com/questions/8348506/grant-remote-access-of-mysql-database-from-any-ip-address)

    `'newuser'@'%'`

    **Note:** The ip address after the @ is the address **FROM WHICH** the MySQL connection is coming. '%' functions as a wildcard.

* [Bind MySQL to non-localhost address](http://stackoverflow.com/questions/1673530/error-2003-hy000-cant-connect-to-mysql-server-on-127-0-0-1-111)

    `sudo emacs -nw /etc/mysql/mysql.conf.d/mysqld.cnf`

* [Restart MySQL Service](https://dev.mysql.com/doc/refman/5.7/en/using-systemd.html)

    `sudo systemctl stop mysql`

    `sudo systemctl start mysql`

* [Complete MySQL Uninstall](http://askubuntu.com/a/172516)

## Debugging remote access from any IP address

* May need [both local and remote users](http://stackoverflow.com/questions/10236000/allow-all-remote-connections-mysql) for remote access from any ip

* [commenting out bind address and skip-networking DID NOT WORK](https://easyengine.io/tutorials/mysql/remote-access/)

## Solution: 

Forgot to port forward virtualbox NAT for MySQL (port 3306). Don't require any iptables changes. Keep bind address as 0.0.0.0 and wildcard permissions as %