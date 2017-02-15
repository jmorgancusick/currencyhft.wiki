* [Install MySQL on Ubuntu](https://www.digitalocean.com/community/tutorials/how-to-install-mysql-on-ubuntu-14-04)

    `sudo apt-get install mysql-server`

* [Create new user and grant permissions](https://www.digitalocean.com/community/tutorials/how-to-create-a-new-user-and-grant-permissions-in-mysql)

    `CREATE USER 'newuser'@'localhost' IDENTIFIED BY 'password';`

    `GRANT ALL PRIVILEGES ON * . * TO 'newuser'@'localhost';`

    `FLUSH PRIVILEGES;`

* [Granting user access from any IP address](http://stackoverflow.com/questions/8348506/grant-remote-access-of-mysql-database-from-any-ip-address)

    `'newuser'@'%'`

    **Note:** The ip address after the @ is the address **FROM WHICH** the MySQL connection is coming. '%' functions as a wildcard.