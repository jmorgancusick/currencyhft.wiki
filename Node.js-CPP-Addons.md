Node.js and C++ are connected via a Node.js C++ addon.


## Call C++

C++ is called from the [Node.js server](https://github.com/jmcusick/currencyhft/blob/master/node/app.js).

~~~
// first include the compiled c++ binary
const addon = require('./src/build/Release/addon'); 

// ...

// directly call a method in the c++ binary
ret = addon.table(tableName);
~~~

## Fetch C++ Arguments

## Prepare C++ Return Objects



[Hello world example](https://nodejs.org/api/addons.html) from node.js documentation.


## Compile

Configuration can be found in the [bindigy.gpy](https://github.com/jmcusick/currencyhft/blob/master/node/src/binding.gyp) file.

`node-gyp configure build`

Run this command from ~/Documents/sdd/currencyhft/node/src