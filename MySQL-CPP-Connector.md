The database API file is called [api.h](https://github.com/jmcusick/currencyhft/blob/master/node/src/sql/api.h) and should be used to access the MySQL database. Include in C++ files using:

`#include "sql/api.h"`

This wiki page will dissect the C++ and MySQL connection. The two are binded by Oracle's [MySQL Connector/C++](https://dev.mysql.com/doc/connector-cpp/en/).

## Include MySQL Connector/C++

~~~
#include "mysql_connection.h"

#include <cppconn/driver.h>
#include <cppconn/exception.h>
#include <cppconn/resultset.h>
#include <cppconn/statement.h>
#include <cppconn/prepared_statement.h>
~~~

## Connect to the database

Credentials are read from the ~/Documents/sdd/credentials.txt file located outside the currencyhft folder. The file consists of the host, username, password and database (in that order) separated by new lines. The API then creates a connection using the driver (both private variables). The database schema is also set.

~~~
try{
  driver = get_driver_instance();
  
  con.reset(driver->connect(host, user, pass));
  con->setSchema(db);

  cout << "Connected to DB" << endl;
	  
} 
catch(sql::SQLException &e){
  printError(e);
  con.reset();
  return 1;
}
~~~

## Execute Call (Prepared Statements)

Prepared statements are a great way to avoid SQL injection. The below example shows how to use a preparedStatement to execute a SQL query. Note that pstmt is a private variable.

~~~
pstmt.reset(con->prepareStatement("select * from stock where id=?"));
pstmt->setString(1,id);
      
res.reset(pstmt->executeQuery());
~~~

Prepared statements **cannot** be used to select variable MySQL tables or columns. For this, we can use whitelists.

## Execute Call (Whitelist)

If prepared statements cannot be used, check all your user inputs against a whitelist. Even better, use the whitelist version of the variable, not the user inputted one like below (i.e., "select * from "+tablesWhiteList[0]" would have been better).

~~~
// ...

if(!hasTable(table)){
  cout << "No table named: " << table << " Exists in tablesWhiteList" << endl;
  return NULL; 
}

// DANGER: ENSURE THIS VARIABLE IS SAFE
pstmt.reset(con->prepareStatement("select * from "+table));

// ...

string tablesWhiteList[1] = {"stock"};

bool hasTable(string tableName){
  for(int i = 0; i < numTables; i++){
    if(tableName.compare(tablesWhiteList[i]) == 0){
      return true;
    }
  }
  return false;
}
~~~

## Retrieve Results

Results are retrieved using the res variable (private variable).

* res->next() returns the next row


**Note: ** pstmt->getMoreResults() may be redundant, but it also may check for more MySQL pages. If a large result is sent from the MySQL server, I believe it may be paged, in which case pstmt would get the next page (or result set). In fact, this may not be a suffienct check for more results. The if test may also need to look at the update count. See [this](https://msdn.microsoft.com/en-us/library/aa285219(v=vs.60).aspx) for more details.

~~~
unordered_map<string, double> *rows = new unordered_map<string, double>();

for(;;){
  while (res->next()) {
    (*rows)[res->getString("id")] = res->getDouble("close");
  }
  if (pstmt->getMoreResults()){
    res.reset(pstmt->getResultSet());
    continue;
  }
  break;
}
~~~

# Raw Notes

## Some Raw Notes for now, will clean up later

mysql connector

https://dev.mysql.com/downloads/connector/cpp/

sudo mv ~/Downloads/mysql-connector-c++-1.1.8-linux-ubuntu16.10-x86-64bit/include/* /usr/include

sudo mv ~/Downloads/mysql-connector-c++-1.1.8-linux-ubuntu16.10-x86-64bit/lib/* /usr/lib/

sudo apt-get install libboost-all-dev

[example code](https://dev.mysql.com/doc/connector-cpp/en/connector-cpp-tutorials-background.html)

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