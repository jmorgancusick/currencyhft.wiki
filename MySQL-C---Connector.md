## Some Raw Notes for now, will clean up later

mysql connector

https://dev.mysql.com/downloads/connector/cpp/

sudo mv ~/Downloads/mysql-connector-c++-1.1.8-linux-ubuntu16.10-x86-64bit/include/* /usr/include

sudo mv ~/Downloads/mysql-connector-c++-1.1.8-linux-ubuntu16.10-x86-64bit/lib/* /usr/lib/

sudo apt-get install libboost-all-dev

[example code](https://dev.mysql.com/doc/connector-cpp/en/connector-cpp-tutorials-background.html)


# More Raw Notes

## install node

OPTION 2
http://www.hostingadvice.com/how-to/install-nodejs-ubuntu-14-04/

~~~
sudo apt-get install nodejs
sudo apt-get install npm
sudo ln -s /usr/bin/nodejs /usr/bin/node
~~~



## mysql c++ connector

https://dev.mysql.com/downloads/connector/cpp/

### Manually: download the bianry then...

~~~
sudo mv ~/Downloads/mysql-connector-c++-1.1.8-linux-ubuntu16.10-x86-64bit/include/* /usr/include

sudo mv ~/Downloads/mysql-connector-c++-1.1.8-linux-ubuntu16.10-x86-64bit/lib/* /usr/lib/
~~~

### Option 2: (still need boost for manual) -- THIS WORKS

~~~
sudo apt-get install libboost-all-dev
sudo apt-get install libmysqlcppconn-dev
~~~

**Don't forget credentials file!**


`g++ -o a.out -I/usr/include -I/usr/include/cppconn main.cpp -lmysqlcppconn`


`-std=c++11`

if more mysql connector problems build form source

bug cant call setString

`g++ -o a.out -I/usr/include -I/usr/include/cppconn -std=c++11 apiTest.cpp -lmysqlcppconn`

`node-gyp configure build`

maybe position of -l matterS?
	

move the things i installed (cppconnector) to /usr/local not /usr/lib