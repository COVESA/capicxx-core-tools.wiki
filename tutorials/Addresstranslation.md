## Addresstranslation

##### Table of contents
[Introduction](#intro)  
[Default Address Translation for D-Bus](#default)  
[Address Translation via the deployment files](#deployment)  
[Address Translation via the CommonAPI configuration](#configuration)  
[Address Translation settings directly in the application](#direct)  

<a name="intro"/>

#### Introduction

All IPC frameworks need a system that ensures that communication partners find each other. For CommonAPI there is a four-part address defined, the type is string:

`local:interface_name:version:instance_name`

:exclamation: Note that starting from CommonAPI 3.1.9 the CommonAPI address has got its fourth element: the interface version. The version has been introduced in order to be able to deal with several versions of the same interface in one application. We assume at the moment that the version is always 1.0. The details with versioned interfaces will be discussed in a later tutorial.

The basic idea is that applications provide instances of interfaces, e.g. it could be that there are several instances of an audio player in the system; each audio player has the same interface, but the implementation of each instance can be different depending on where the audio files come from (CD player, CE device, HDD, ...). In order to call a function of the audioplayer interface which is implemented in the CD player application I need to know the name of the interface (e.g. "audioplayer") and the instance (e.g. "cd"). The CommonAPI address would then be:

`local:audioplayer:v1_0:cd`

 The first part is the string "local" which is reserved for future use; at the moment it is always "local", so do not change it. The third part is the version; for the other two parts we clarify now the following issues:
 
- How does the proxy know the CommonAPI address of the corresponding stub and where can it be configured or specified?
- How is the CommonAPI address translated to the IPC specific address?

**Question 1:** If we go back to the first Hello World example, then we see that there is no special configuration or place where the information about the instance name is held. The developer of the service registers the service by creating an instance of the stub implementation and calling registerService with the instance name as argument.

`std::shared_ptr<HelloWorldStubImpl> myService = std::make_shared<HelloWorldStubImpl>();`

`runtime->registerService("local", "test", myService);`

The developer of the client creates the proxy by calling *buildProxy*; the name of the interface is a template parameter and the instance name is an argument:

`std::shared_ptr<HelloWorldProxy<>> myProxy = runtime->buildProxy<HelloWorldProxy>("local", "test");`

In this case the developer of the proxy just has to know the instance name. There is no place where he can find it out. In larger projects this could be a problem. The instances should be defined in a deployment file. This has the advantage that everybody can look into the deployment file and find out possible instances and the code generator can support the developer adding the instance information to the generated code. See the example code below.

**Question 2:** The address translation from the CommonAPI address to the transport or IPC specific address is done via a CommonAPI component which is called **"Address Translator"**; see `Address.hpp/cpp` which you find in the CommonAPI source code. But how is the address translated? In case of the D-Bus binding there is a default mechanism, if no other settings are made. In case of SOME/IP this is not so easy because the SOME/IP addressing is based on integer values (IDs) and there is no easy way to translate string uniquely in integers. In this case the address configuration has to be done by: 

- the deployment or
- the binding specific CommonAPI configuration file or
- directly by using the API of the address translator.

The following pictures give an overview. 

![CommonAPI Addresstranslation](https://github.com/GENIVI/capicxx-core-tools/wiki/images/CommonAPIAddressTranslation.jpg)

The default D-Bus address translation is as follows:

![CommonAPI C++ D-Bus Addresses](https://github.com/GENIVI/capicxx-core-tools/wiki/images/CommonAPIDBusAddresses.jpg)

As described above there is no similar default mechanism for SOME/IP; the address translation has to be configured by one of the three possibilities; of course the same possibilities exist for D-Bus. Now lets have a look to these three possibilities in detail.

<a name="default"/>

#### Default Address Translation for D-Bus

We just reactivate our first standard "Hello World" example with D-Bus. There we did no additional settings concerning the address translation. For a first analysis we start the D-Bus monitor by opening a console window in the build directory and then by typing dbus-monitor &. For the moment ignore the output and start the service (./HelloWorldService &) and then the client (./HelloWorldClient). In the console output we should see the line (among others):

`method call sender=:1.120 -> dest=commonapi.HelloWorld.v1_0_testDBus serial=8 path=/testDBus; interface=commonapi.HelloWorld.v1_0; member=sayHello string "Bob"`

and:

`method return sender=:1.119 -> dest=:1.120 reply_serial=8 string "Hello Bob!"`

In the first line you see the service name which is a combination of interface name, service and instance name (`commonapi.HelloWorld.v1_0_test`); the path the object path which is derived from the instance name and at the end you see the interface name with version. A better way to analyze the D-Bus addresses is to start the tool *d-feet* whch should be installed at least on your host platform. Start *d-feet* from your console window an get the following window (or similar):

![D-Feet](https://github.com/GENIVI/capicxx-core-tools/wiki/images/dfeet.jpg)

There you should see the D-Bus service name in the left column under "unique bus name" and in the right part of the window the object path hierarchy which has for CommonAPI applications always only one node and one interface plus the standard D-Bus interfaces.

<a name="deployment"/>

#### Address Translation via the deployment files

The address translation can also be configured via the deployment which should be the normal way. To do that not only for SOME/IP but also for D-Bus we create an additional entry in our deployment file. The file `HelloWorld.fdepl` should now look like this:

```cpp
import "platform:/plugin/org.genivi.commonapi.someip/deployment/CommonAPI-SOMEIP_deployment_spec.fdepl"
import "platform:/plugin/org.genivi.commonapi.dbus/deployment/CommonAPI-DBus_deployment_spec.fdepl"
import "HelloWorld.fidl"

define org.genivi.commonapi.someip.deployment for interface commonapi.HelloWorld {
    SomeIpServiceID = 4660
    method sayHello {
        SomeIpMethodID = 33000
    }
}

define org.genivi.commonapi.someip.deployment for provider MyServiceSomeIP {
    instance commonapi.HelloWorld {
        InstanceId = "testSomeIP"
    SomeIpInstanceID = 22136
    }
}

define org.genivi.commonapi.dbus.deployment for provider MyServiceDBus {
    instance commonapi.HelloWorld {
        InstanceId = "testDBus"
        DBusServiceName = "xyz.MyServiceName"
        DBusObjectPath = "/abc/def"
        DBusInterfaceName = "xyz.BobsHelloWorld"
    }
}
```

 Now there is for both instances of the HelloWorld Service defined how the CommonAPI address is translated into a IPC specific address (D-Bus or SOME/IP). The CommonAPI address consists of
 
- "local"
- the interface name (you see it after the keyword instance) or in the fidl file and
- the instance name (deployment keyword InstanceId which is part or the core deployment specification)

 In our case the CommonAPI addresses are: 
 
 `local:commonapi.HelloWorld:testDBus` and
 `local:commonapi.HelloWorld:testSomeIP`.
 
 :exclamation: Note that:
 
 - the complete information for the address translator is defined in the "instance deployment" in case of D-Bus, but the instance deployment of SOME/IP only defines the SomeIpInstanceID. The SomeIpServiceID is defined in the deployment of the interface not in the instance.
- DBusServiceName and DBusInterfaceName **must contain at least one dot**! This is part of the D-Bus specification and is checked by the address translator.

 Now let's check with d-feet if our deployment settings were successful:
 
 ![D-Feet 2](https://github.com/GENIVI/capicxx-core-tools/wiki/images/dfeet2.jpg)

Now we see the unique bus name `xyz.MyServicename` on the left side.

The SOME/IP address translation cannot be checked so easy. For that we need enhanced log & trace features of CommonAPI. Therefore we skip this check here and come back to it when we discuss the log & trace features.

Before we come to the second possibility to configure the address translator let's have a deeper look into the internal structure of CommonAPI in order to understand which effect the deployment settings have. For that we look into the `src-gen` folder with the generated files and open the file `HelloWorldDBusProxy.cpp`. It should look like:

```cpp

/* * This file was generated by the CommonAPI Generators.
 * Used org.genivi.commonapi.dbus 3.1.7.v201603080644.
 * Used org.franca.core 0.9.1.201412191134.
 *
 * This Source Code Form is subject to the terms of the Mozilla Public License, v. 2.0.
 * If a copy of the MPL was not distributed with this file, You can obtain one at
 * http://mozilla.org/MPL/2.0/.
 */

#include <v1/commonapi/HelloWorldDBusProxy.hpp>

namespace v1 {
namespace commonapi {

std::shared_ptr<CommonAPI::DBus::DBusProxy> createHelloWorldDBusProxy(
    const CommonAPI::DBus::DBusAddress &_address,
    const std::shared_ptr<CommonAPI::DBus::DBusProxyConnection> &_connection) {
        return std::make_shared<HelloWorldDBusProxy>(_address, _connection);
}

void initializeHelloWorldDBusProxy() {
    CommonAPI::DBus::DBusAddressTranslator::get()->insert(
        "local:commonapi.HelloWorld:v1_0:testDBus",
        "xyz.MyServiceName",
        "/abc/def",
        "xyz.BobsHelloWorld");
    CommonAPI::DBus::Factory::get()->registerProxyCreateMethod(
    HelloWorld::getInterface(),
    &createHelloWorldDBusProxy);
}

INITIALIZER(registerHelloWorldDBusProxy) {
    CommonAPI::DBus::Factory::get()->registerInterface(initializeHelloWorldDBusProxy);
}
....
} // namespace commonapi
} // namespace v1
```
There we see that the address translator is configured by generated code from the instance deployment. You find the `INITIALIZER` macro in the file `Types.hpp` in the CommonAPI source code; there you see that on Linux platforms it is a wrapper for the `__attribute__`  mechanism; which is run when a shared library is loaded. Very similar you find in the generated SOME/IP proxy:

```cpp
void initializeHelloWorldSomeIPProxy() {
    CommonAPI::SomeIP::AddressTranslator::get()->insert(
        "local:commonapi.HelloWorld:v1_0:testSomeIP",
        0x1234, 0x5678, 1, 0);

    CommonAPI::SomeIP::Factory::get()->registerProxyCreateMethod(
        HelloWorld::getInterface(),
        &createHelloWorldSomeIPProxy);
}
```

The four numbers are the SOME/IP service ID, the SOME/IP instance ID, the major and minor version.

<a name="configuration"/>

#### Address Translation via the CommonAPI configuration

The translation of CommonAPI addresses can also be configured by using the CommonAPI ini-files. To show that we first remove all instance information from the deployment file (*HelloWorld.fdepl*):

```cpp
import "platform:/plugin/org.genivi.commonapi.someip/deployment/CommonAPI-SOMEIP_deployment_spec.fdepl"
import "HelloWorld.fidl"

define org.genivi.commonapi.someip.deployment for interface commonapi.HelloWorld {
    SomeIpServiceID = 4660
    method sayHello {
        SomeIpMethodID = 33000
    }
}
```

Now we re-generate code, run CMake and compile. A short check of the `HelloWorldDBusProxy.cpp` file (and `HelloWorldSomeIPProxy.cpp`) shows us that the address translator is not initialized anymore. If we run our little test application we see that the D-Bus communication still works but the SOME/IP communication not, because as mentioned before there is no default translation for SOME/IP identifiers. But now we can create CommonAPI configuration files. For that we make a new directory in our project folder (we we don't have it yet) with the name `config` and create 2 new `*.ini` files there (`commonapi-dbus.ini`):

```ini
[local:commonapi.HelloWorld:v1_0:testDBus]
service=xyz.MyServiceName
path=/abc/def
interface=xyz.BobsHelloWorld
```

and `commonapi-someip.ini`:
```ini
[local:commonapi.HelloWorld:v1_0:testSomeIP]
service=0x1234
instance=0x5678
```

 In order to help CommonAPI to find these configuration files we set two environment variables (we could also copy them to `/etc`):
 
```bash
export COMMONAPI_DBUS_CONFIG=<my-project-path>/config/commonapi-dbus.ini
export COMMONAPI_SOMEIP_CONFIG=<my-project-path>/config/commonapi-someip.ini
```

When we start now service and client again it should work as before with deployment.

<a name="direct"/>

#### Address Translation settings directly in the application

The address translator can also be configured directly in the application code. How this can be done can be seen in the initializer code of the proxy when we define the address translation in the deployment.

- First remove the environment settings with unset `COMMONAPI_DBUS_CONFIG` and unset `COMMONAPI_SOMEIP_CONFIG` to make sure that the configuration files have no effect.
- Then change your client application (HelloWorldClient.cpp) and the service (*HelloWorldService.cpp*).

```cpp
#include <iostream>
#include <thread>
#include <CommonAPI/CommonAPI.hpp>
#include <CommonAPI/DBus/CommonAPIDBus.hpp>
#include <CommonAPI/SomeIP/CommonAPISomeIP.hpp>
#include "HelloWorldStubImpl.hpp"

using namespace std;

int main() {
    std::shared_ptr<CommonAPI::Runtime> runtime = CommonAPI::Runtime::get();
    CommonAPI::DBus::DBusAddressTranslator::get()->insert("local:commonapi.HelloWorld:testDBus", "xyz.MyServiceName", "/abc/def", "xyz.BobsHelloWorld");

    CommonAPI::SomeIP::AddressTranslator::get()->insert("local:commonapi.HelloWorld:testSomeIP", 0x1234, 0x5678, 1, 0);

    std::shared_ptr<HelloWorldStubImpl> myServiceDBus = std::make_shared<HelloWorldStubImpl>();
    std::shared_ptr<HelloWorldStubImpl> myServiceSomeIP = std::make_shared<HelloWorldStubImpl>();

    runtime->registerService("local", "testDBus", myServiceDBus);
    runtime->registerService("local", "testSomeIP", myServiceSomeIP);

    while (true) {
         std::cout << "Waiting for calls... (Abort with CTRL+C)" << std::endl;
         std::this_thread::sleep_for(std::chrono::seconds(30));
    }

    return 0;
}
```

Add the same changes to *HelloWorldClient.cpp*! Now your application should work as before.

 :exclamation: By configuring the addresstranslator in you application code you break the CommonAPI abstraction from the underlying middleware! The address translation is binding specific and therefore you have to include binding specific header files and call binding specific member functions of the address translator. 

