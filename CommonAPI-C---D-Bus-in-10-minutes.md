## CommonAPI C++ in 10 minutes (with D-Bus)

### Table of contents
[Step 1: Preparation / Prerequisites](#### Step 1: Preparation / Prerequisites)
[Step 2: Build the CommonAPI Runtime Library](#### Step 2: Build the CommonAPI Runtime Library)
[Step 3: Build the CommonAPI D-Bus Runtime Library](#### Step 3: Build the CommonAPI D-Bus Runtime Library)
[Step 4: Write the Franca file and generate code](#### Step 4: Write the Franca file and generate code)
[Step 5: Write the client and the service application](#### Step 5: Write the client and the service application)
[Step 6: Build and run](#### Step 6: Build and run)

#### Step 1: Preparation / Prerequisites

The following description is based on CommonAPI 3.1.9 and assumes that you use a standard Linux distribution (I tested it with Xubuntu 14.04) and that you have installed git and (CMake >=2.8).

#### Step 2: Build the CommonAPI Runtime Library

Start with fetching the source code of CommonAPI:

```bash
$ git clone https://github.com/GENIVI/common-api-runtime.git
Cloning into 'common-api-runtime'...
remote: Counting objects: 3959, done.
remote: Total 3959 (delta 0), reused 0 (delta 0), pack-reused 3959
Receiving objects: 100% (3959/3959), 3.11 MiB | 1.96 MiB/s, done.
Resolving deltas: 100% (2132/2132), done.
Checking connectivity... done.
```
The CommonAPI runtime library can now be built without any other dependencies:

```bash
$ cd common-api-runtime/
$ ls
AUTHORS  cmake  CMakeLists.txt  CommonAPI.pc.in  commonapi.spec.in  docx  doxygen.in  include  INSTALL  LICENSE  README  src
<.>/common-api-runtime$ mkdir build
<.>/common-api-runtime$ cd build
<.>/common-api-runtime/build$ cmake ..
-- The C compiler identification is GNU 4.8.2
-- The CXX compiler identification is GNU 4.8.2
-- Check for working C compiler: /usr/bin/cc
-- Check for working C compiler: /usr/bin/cc -- works
-- Detecting C compiler ABI info
-- Detecting C compiler ABI info - done
-- Check for working CXX compiler: /usr/bin/c++
-- Check for working CXX compiler: /usr/bin/c++ -- works
-- Detecting CXX compiler ABI info
-- Detecting CXX compiler ABI info - done
-- Project name: libcommonapi
-- This is CMake for Common API C++ Version 3.1.9.
-- CMAKE_INSTALL_PREFIX set to: /usr/local
-- BUILD_SHARED_LIBS is set to value: ON
-- MAX_LOG_LEVEL is set to value: DEBUG
-- USE_FILE is set to value: OFF
-- USE_CONSOLE is set to value: OFF
-- RPM packet version set to r0
-- Build type: Debug
-- Found PkgConfig: /usr/bin/pkg-config (found version "0.26") 
-- checking for module 'automotive-dlt >= 2.11'
--   package 'automotive-dlt >= 2.11' not found
-- Found Doxygen: /usr/bin/doxygen (found version "1.8.6") 
-- asciidoc found
-- Configuring done
-- Generating done
-- Build files have been written to: ./build
<.>/common-api-runtime/build$ make
Scanning dependencies of target CommonAPI
[ 10%] Building CXX object CMakeFiles/CommonAPI.dir/src/CommonAPI/Address.cpp.o
[ 20%] Building CXX object CMakeFiles/CommonAPI.dir/src/CommonAPI/ContainerUtils.cpp.o
[ 30%] Building CXX object CMakeFiles/CommonAPI.dir/src/CommonAPI/IniFileReader.cpp.o
[ 40%] Building CXX object CMakeFiles/CommonAPI.dir/src/CommonAPI/Logger.cpp.o
[ 50%] Building CXX object CMakeFiles/CommonAPI.dir/src/CommonAPI/LoggerImpl.cpp.o
[ 60%] Building CXX object CMakeFiles/CommonAPI.dir/src/CommonAPI/MainLoopContext.cpp.o
[ 70%] Building CXX object CMakeFiles/CommonAPI.dir/src/CommonAPI/Proxy.cpp.o
[ 80%] Building CXX object CMakeFiles/CommonAPI.dir/src/CommonAPI/ProxyManager.cpp.o
[ 90%] Building CXX object CMakeFiles/CommonAPI.dir/src/CommonAPI/Runtime.cpp.o
[100%] Building CXX object CMakeFiles/CommonAPI.dir/src/CommonAPI/Utils.cpp.o
Linking C shared library libCommonAPI.so
[100%] Built target CommonAPI
```
The output in your console should be similar to the extract of my output that it is the window above. Do not doubt when you see in your results that Doxygen or asciidoc is not found; it is only needed for the generation of the documentation. The package 'automotive-dlt' is only needed in case you want to get DLT log messages. As shown in the last two lines you should find libCommonAPI.so in your build directory.

***
:exclamation: The CommonAPI runtime library can be installed to /usr/local (or any other directory if you set the installation prefix) by calling make install. But I assume that in most of the cases this is not wanted; therefore this description explains the procedure completely without any installations.
***

#### Step 3: Build the CommonAPI D-Bus Runtime Library

Start again with cloning the source code of CommonAPI-D-Bus:

```bash
$ git clone https://github.com/GENIVI/common-api-dbus-runtime.git
Cloning into 'common-api-dbus-runtime'...
remote: Counting objects: 4549, done.
remote: Total 4549 (delta 0), reused 0 (delta 0), pack-reused 4549
Receiving objects: 100% (4549/4549), 1.03 MiB | 941.00 KiB/s, done.
Resolving deltas: 100% (3404/3404), done.
Checking connectivity... done.
```
The D-Bus runtime library cannot be built without further preparations. The reason is that CommonAPI-D-Bus doesn't use the standard libdbus library and needs a patched version. That means that you must first download, patch and build libdbus before the CommonAPI D-Bus runtime can be built. Let's start (3 of 10 minutes have already passed :simple_smile:). Get and unpack the actual libdbus library:

```bash
$ wget http://dbus.freedesktop.org/releases/dbus/dbus-1.10.10.tar.gz
$ tar -xzf dbus-1.10.10.tar.gz
$ cd dbus-1.10.10/
```

I discarded the output in the console. Now apply the patches in the CommonAPI D-Bus source directory, e.g. for the patch capi-dbus-add-send-with-reply-set-notify.patch it looks like:

```bash
<.>/dbus-1.10.10$ patch -p1 < ../common-api-dbus-runtime/src/dbus-patches/capi-dbus-add-send-with-reply-set-notify.patch
patching file dbus/dbus-connection.c
Hunk #1 succeeded at 3500 (offset 18 lines).
patching file dbus/dbus-connection.h
```

***
:exclamation: Please check if all these patches could be applied successfully. I tested it with D-Bus 1.6.x, 1.8.x and 1.10.x. For other versions I cannot guarantee that the patches work.
***

Now build libdbus with autotools and check if the so library has been created in the .libs-directory:

```bash
<.>/dbus-1.10.10$ ./configure
<.>/dbus-1.10.10$ make
```

***
:exclamation: Build libdbus with autotools. Otherwise you will miss some necessary files when you try to buld CommonAPI D-Bus.
***

Now it is possible to build the CommonAPI runtime library. Please note that you only use the uninstalled versions of CommonAPI and libdbus. First create the build directory and change to the build directory:

```bash
<.>/common-api-dbus-runtime$ mkdir build
<.>/common-api-dbus-runtime$ cd build
```
For the next step add the path to your D-Bus directory to the actual PKG_CONFIG_PATH environment variable, start CMake and call make as usual:

```bash
<.>/common-api-dbus-runtime/build$ export PKG_CONFIG_PATH="<my-dbus-path>/dbus-1.8.20"
<.>/common-api-dbus-runtime/build$ cmake -DUSE_INSTALLED_COMMONAPI=OFF -DUSE_INSTALLED_DBUS=OFF ..
<.>/common-api-dbus-runtime/build$ make
```

If everything was successful (it should be!) you should find libCommonAPI-DBus.so in your build directory. Make sure that there are no empty spaces in the path of your working directory.

#### Step 4: Write the Franca file and generate code

After all these preparations we start seriously to write a true CommonAPI application (more precisely two applications). We want to write one service which offers the method sayHello and one client which calls this method. For CommonAPI services the description of offered interfaces is done by means of Franca IDL. Don't worry if you don't know Franca IDL, you will learn it very fast.

First create some directories and open a new empty ASCII file with the name HelloWorld.fidl:

```bash
$ mkdir project
$ cd project/
<.>/project$ mkdir fidl
<.>/project$ cd fidl
<.>/project/fidl$ vi HelloWorld.fidl
```

Now create the following interface:

```java
package commonapi

interface HelloWorld {
  version {major 1 minor 0}
  method sayHello {
    in {
      String name
    }
    out {
      String message
    }
  }
}
```

Ready! A service which instantiates the interface *HelloWorld* provides the function *sayHello* which can be called.

The next step is to generate code. For that we need the code generators. The source code of the code generators is available in the tools repositories. You could now clone the repository and build the generators yourself. This is not particularly difficult, but requires the installation of *Maven*, which is not familiar to everyone. Therefore it is the fastest way to download the built code generator as binary from github. There are four versions (Linux, Windows and 64bit variants). Type uname -m if you don't know if you have a 32bit or 64bit version of Linux (you get i686 or x86_64). For the further description we assume that you have the 32bit version of Linux.

Copy the zip-files into a directory (e.g. *cgen*) and unpack them. Then you should find the executables of the code generators in *cgen/commonapi-generator* and *cgen/commonapi_dbus_generator*, respectively.

Finally generate code (CommonAPI code with the commonapi-generator and CommonAPI D-Bus code with the commonapi-dbus-generator; the SOME/IP code generator is not needed at the moment, we assume that the cgen directory is in your project directory):

```bash
<.>/project$ ./cgen/commonapi-generator/commonapi-generator-linux-x86 -sk ./fidl/HelloWorld.fidl
<.>/project$ ./cgen/commonapi_dbus_generator/commonapi-dbus-generator-linux-x86 ./fidl/HelloWorld.fidl
```

If everything worked, the generated code will be in the new directory *src-gen*. The option *-sk* generates a default implementation of your interface instance in the service.

#### Step 5: Write the client and the service application

Now we can start to write the *Hello World* application. Create new subdirectories *src* and *build* in the *project* directory and change to *src*. There create 4 files: The client code *HelloWorldClient.cpp*, one file for the main-function of the service *HelloWorldService.cpp* and 2 files (header and source) for the implementation of the generated skeleton for the stub (we call it *HelloWorldStubImpl.hpp* and *HelloWorldStubImpl.cpp*).

Let's begin with the client. Create a new file *HelloWorldClient.cpp* with the editor of your choice and type:

```cpp
// HelloWorldClient.cpp
#include <iostream>
#include <string>
#include <unistd.h>
#include <CommonAPI/CommonAPI.hpp>
#include <v1_0/commonapi/HelloWorldProxy.hpp>

using namespace v1_0::commonapi;

int main() {
    std::shared_ptr < CommonAPI::Runtime > runtime = CommonAPI::Runtime::get();
    std::shared_ptr<HelloWorldProxy<>> myProxy =
    	runtime->buildProxy<HelloWorldProxy>("local", "test");

    std::cout << "Checking availability!" << std::endl;
    while (!myProxy->isAvailable())
        usleep(10);
    std::cout << "Available..." << std::endl;

    CommonAPI::CallStatus callStatus;
    std::string returnMessage;
    myProxy->sayHello("Bob", callStatus, returnMessage);
    std::cout << "Got message: '" << returnMessage << "'\n";
    return 0;
}
```

At the beginning of each CommonAPI application it is necessary to get a pointer to the generic runtime object. The runtime is necessary to create proxies and stubs. A client application has to call functions of an instance of an interface in the service application. In order to be able to call these functions we must build a proxy for this interface in the client. The interface name is the template parameter of the *buildProxy* method; furthermore we build the proxy for a certain instance; the instance name is the second parameter in the *buildProxy* method. In principle there is the possibility to distinguish between instances in different so-call domains (first parameter), but we don't want to discuss this in depth at the moment and take always the domain "local".

The proxy provides the API function *isAvailable*; if the we start the service first then *isAvailable* returns always true. It is also possible to register a callback which is called when the service becomes available; but we try to keep it here as simple as possible.

Now we call the function *sayHello* which we have defined in our fidl-file. The function has one in-parameter (string) and one out-parameter (also string). Have a look into *HelloWorldPorxy.hpp* to get the information how exactly the function *sayHello* must be called. Here it is important to know that it is possible to call the synchronous variant of this function (what we do here) or to call the asynchronous variant (*sayHelloAsync*) which is slightly more complicated. One return value is the so-called *CallStatus*, which gives us the information if the call was successful or not. Again, to keep it simple we do not check the *CallStatus* and hope that everthing worked fine.

We continue now to write the service. Create a new file *HelloWorldService.cpp*:

```cpp
// HelloWorldService.cpp
#include <iostream>
#include <thread>
#include <CommonAPI/CommonAPI.hpp>
#include "HelloWorldStubImpl.hpp"

using namespace std;

int main() {
    std::shared_ptr<CommonAPI::Runtime> runtime = CommonAPI::Runtime::get();
    std::shared_ptr<HelloWorldStubImpl> myService =
    	std::make_shared<HelloWorldStubImpl>();
    runtime->registerService("local", "test", myService);
    std::cout << "Successfully Registered Service!" << std::endl;

    while (true) {
        std::cout << "Waiting for calls... (Abort with CTRL+C)" << std::endl;
        std::this_thread::sleep_for(std::chrono::seconds(30));
    }
    return 0;
 }
```

The main function of the service is even simpler as the main function of the client because the implementation of the interface functions is in the stub implementation. Again we need the pointer to the runtime environment; then we instantiate our implementation of the stub and register this instance of the interface by calling *registerService* with an instance name. The service shall run forever and answer to function calls until it becomes killed; therefore we need the while loop at the end of the main function.

At the end we need the stub implementation; we realize it by creating a stub-implementation class which is inherited from the stub-default implementation. The header file is:

```cpp
// HelloWorldStubImpl.hpp
#ifndef HELLOWORLDSTUBIMPL_H_
#define HELLOWORLDSTUBIMPL_H_
#include <CommonAPI/CommonAPI.hpp>
#include <v1_0/commonapi/HelloWorldStubDefault.hpp>

class HelloWorldStubImpl: public v1_0::commonapi::HelloWorldStubDefault {
public:
    HelloWorldStubImpl();
    virtual ~HelloWorldStubImpl();
    virtual void sayHello(const std::shared_ptr<CommonAPI::ClientId> _client,
    	std::string _name, sayHelloReply_t _return);
};
#endif /* HELLOWORLDSTUBIMPL_H_ */
```

The implementation is in the cpp-file:

```cpp
// HelloWorldStubImpl.cpp
#include "HelloWorldStubImpl.hpp"

HelloWorldStubImpl::HelloWorldStubImpl() { }
HelloWorldStubImpl::~HelloWorldStubImpl() { }

void HelloWorldStubImpl::sayHello(const std::shared_ptr<CommonAPI::ClientId> _client,
	std::string _name, sayHelloReply_t _reply) {
	    std::stringstream messageStream;
	    messageStream << "Hello " << _name << "!";
	    std::cout << "sayHello('" << _name << "'): '" << messageStream.str() << "'\n";

    _reply(messageStream.str());
};
```

If the function *sayHello* is called it gets the name (which is supposed to be the name of the developer of this application) and returns it with an added "Hello" in front. The return parameter is not directly the string as it is defined in the fidl-file; it is a standard function object with the return parameters as in-parameters. The reason for this is to provide the possibility to answer not synchronously in the implementation of this function but to delegate the answer to a different thread.

#### Step 6: Build and run

Since you must have installed CMake in order to build the CommonAPI runtime libraries, the fastest way to compile and build our applications is to write a simple CMake file. Create a new file CMakeLists.txt directly in the project directory:

```cmake
cmake_minimum_required(VERSION 2.8)

set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -pthread -std=c++0x")
include_directories(
    src-gen
    $ENV{RUNTIME_PATH}/common-api-runtime/include
    $ENV{RUNTIME_PATH}/common-api-dbus-runtime/include
    $ENV{DBUS_PATH}
)
link_directories(
    $ENV{RUNTIME_PATH}/common-api-runtime/build
    $ENV{RUNTIME_PATH}/common-api-dbus-runtime/build
    $ENV{DBUS_PATH}/dbus/.libs
)
add_executable(HelloWorldClient
	src/HelloWorldClient.cpp
	src-gen/v1/commonapi/HelloWorldDBusProxy.cpp
	src-gen/v1/commonapi/HelloWorldDBusDeployment
)
target_link_libraries(HelloWorldClient CommonAPI CommonAPI-DBus dbus-1)
add_executable(HelloWorldService
	src/HelloWorldService.cpp
	src/HelloWorldStubImpl.cpp
	src-gen/v1/commonapi/HelloWorldDBusStubAdapter.cpp
	src-gen/v1/commonapi/HelloWorldStubDefault
	src-gen/v1/commonapi/HelloWorldDBusDeployment
)
target_link_libraries(HelloWorldService CommonAPI CommonAPI-DBus dbus-1)
```

As include paths we need the include directories of CommonAPI and bindings and D-Bus; the directory of the generated code must be also added. We link everything together and do not discuss here questions concerning the configuration with different bindings. Therefore we tell CMake where to find the CommonAPI libraries and libdbus (set the environment variable to the right values or replace them with the absolute paths on your machine). At the end we build two executables, one for the service and one for the client.

Now call CMake and make (remember that we created the build directory before):

```bash
<.>/build$ cmake ..
-- The C compiler identification is GNU 4.8.2
-- The CXX compiler identification is GNU 4.8.2
-- Check for working C compiler: /usr/bin/cc
-- Check for working C compiler: /usr/bin/cc -- works
-- Detecting C compiler ABI info
-- Detecting C compiler ABI info - done
-- Check for working CXX compiler: /usr/bin/c++
-- Check for working CXX compiler: /usr/bin/c++ -- works
-- Detecting CXX compiler ABI info
-- Detecting CXX compiler ABI info - done
-- Configuring done
-- Generating done
-- Build files have been written to: <.>/build
<.>/build$ make
Scanning dependencies of target HelloWorldClient
[ 12%] Building CXX object CMakeFiles/HelloWorldClient.dir/src/HelloWorldClient.cpp.o
[ 25%] Building CXX object CMakeFiles/HelloWorldClient.dir/src-gen/v1/commonapi/HelloWorldDBusProxy.cpp.o
[ 37%] Building CXX object CMakeFiles/HelloWorldClient.dir/src-gen/v1/commonapi/HelloWorldDBusDeployment.cpp.o
Linking CXX executable HelloWorldClient
[ 37%] Built target HelloWorldClient
Scanning dependencies of target HelloWorldService
[ 50%] Building CXX object CMakeFiles/HelloWorldService.dir/src/HelloWorldService.cpp.o
[ 62%] Building CXX object CMakeFiles/HelloWorldService.dir/src/HelloWorldStubImpl.cpp.o
[ 75%] Building CXX object CMakeFiles/HelloWorldService.dir/src-gen/v1/commonapi/HelloWorldDBusStubAdapter.cpp.o
[ 87%] Building CXX object CMakeFiles/HelloWorldService.dir/src-gen/v1/commonapi/HelloWorldStubDefault.cpp.o
[100%] Building CXX object CMakeFiles/HelloWorldService.dir/src-gen/v1/commonapi/HelloWorldDBusDeployment.cpp.o
Linking CXX executable HelloWorldService
[100%] Built target HelloWorldService
<.>/build$
```

Your output should look similiar. In the build direcory there should be two executables now: *HelloWorldClient* and *HelloWorldService*.

And start:

```bash
<.>/build$ ./HelloWorldService &
[1] 23066
Successfully Registered Service!
Waiting for calls... (Abort with CTRL+C)
<.>/build$ ./HelloWorldClient
Checking availability!
Available...
sayHello('Bob'): 'Hello Bob!'
Got message: 'Hello Bob!'
<.>/build$
```