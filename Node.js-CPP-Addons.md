Node.js and C++ are connected via a Node.js C++ addon. [Query.cpp](https://github.com/jmcusick/currencyhft/blob/master/node/src/query.cpp) serves as a good reference, showing how the connection is done on this server. See [here](https://nodejs.org/api/addons.html) for Node.js C/C++ Addon documentation and hello world examples.


## Expose C++ functions to Node.js

To expose functions to Node.js, use the NODE_SET_METHOD function.

~~~
#include <node.h>

void init(Local<Object> exports) {
  NODE_SET_METHOD(exports, "exchange", Exchange);
  NODE_SET_METHOD(exports, "table", Table);
}

NODE_MODULE(addon, init)
~~~

## Fetch C++ Arguments

Objects are passed (both arguments and return) via the V8 JavaScript Engine. Arguments have to be explicitly retrieved and cast from the v8::FunctionCallbackInfo class to c++. The isolate variable is necessary. 

~~~
void Exchange(const v8::FunctionCallbackInfo<v8::Value>& args) {
  v8::Isolate* isolate = args.GetIsolate();
  
  if (args.Length() != 1) {
    isolate->ThrowException(v8::String::NewFromUtf8(isolate, "Wrong number of arguments"));
    return;
  }

  if (!args[0]->IsString()) {
    isolate->ThrowException(v8::String::NewFromUtf8(isolate, "Wrong arguments"));
    return;
  }

  v8::String::Utf8Value param1(args[0]->ToString());
  std::string id = std::string(*param1);

  // ...

}
~~~

## Prepare C++ Return Objects

Again, objects have to be passed via the V8 JavaScript Engine. The below example shows how to explicitly cast a hashmap (unordered_map) into a JSON object for Node.js and the front-end. Return objects have to be constructed using the Local object.

~~~
void Exchange(const v8::FunctionCallbackInfo<v8::Value>& args) {

  // ...

  unordered_map<std::string, double> *rows;

  // ...

  int i = 0;

  // Create a v8 array
  Local<Array> result = Array::New(isolate);
  
  for(unordered_map<std::string, double>::iterator itr = rows->begin(); itr != rows->end(); itr++, i++){

    // Creates a new Object on the V8 heap
    Local<Object> obj = Object::New(isolate);

    // Set fields of the object
    obj->Set(String::NewFromUtf8(isolate, "id"),
	     String::NewFromUtf8(isolate, itr->first.data()));  // use String.data() function
    obj->Set(String::NewFromUtf8(isolate, "close"),
	     Number::New(isolate, itr->second));

    // Add the object to the array
    result->Set(i, obj); 
  }

  // Set the C++ function's return value
  args.GetReturnValue().Set(result);

}
~~~

## Compile

[Node-gyp](https://github.com/nodejs/node-gyp) is used to compile and build the c++ file into a usable binary. Separate binaries could be used for organization, but well designed object-oriented programming in c++ should prevent the team from needing more than one binary.

Configuration can be found in the [bindigy.gpy](https://github.com/jmcusick/currencyhft/blob/master/node/src/binding.gyp) file. The sources array must be editing to compile additional source files.

**Run the following command from ~/Documents/sdd/currencyhft/node/src directory:**

`node-gyp configure build`

For testing purposes, one can compile without node-gyp using the below command. **Do not do this** if you want to test with the Node.js server. A new small test JavaScript file can be created alongside this compilation to test files in a separate environment. **WARNING:** this command may be outdated.

`g++ -o a.out -std=c++11 -I/usr/include -I/usr/include/cppconn main.cpp -lmysqlcppconn`


## Call C++ from Node.js

C++ is called from the [Node.js server](https://github.com/jmcusick/currencyhft/blob/master/node/app.js).

~~~
// first include the compiled c++ binary
const addon = require('./src/build/Release/addon'); 

// ...

// directly call a method in the c++ binary
ret = addon.exchange(exchangeID);
~~~

## Troubleshooting Notes:

* Carefully check your c++ namespaces. The namespaces used in this wiki are:

~~~
namespace demo {

using v8::FunctionCallbackInfo;
using v8::Isolate;
using v8::Local;
using v8::Object;
using v8::String;
using v8::Value;
using v8::Number;
using v8::Array;

using namespace std;

  // ...

}
~~~