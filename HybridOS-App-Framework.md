# HybridOS App Framework

HybridOS Specification 01-A  
Author: Vincent Wei  
Category: App Framework  
Date: November 2018  
Status: Proposal

*Copyright Notice*

Copyright (C) 2019 [FMSoft Technologies]  
All Rights Reserved.

## Introduction

Only a new app framework can define a new operating system.

Per a HybridOS app, because it can run on device side and client side,
the app framework should be platform independent.

Generally, a HybridOS app consists of zero, or more activities,
and zero, or more request responders. But a HybridOS app
at least consists of one activity or one request responder.

An activity shows a rendered content page to the end user, the user
interacts with the app to complete some tasks.

A request responder executes a request and feeds the result data to
various system services or requests from network and other HybridOS apps.

The app framework should hide the details of the different runtime
platforms. For example, on a platform that supports multiple processes,
a request responder of an HybridOS App may run in a
separate process on that platform, but on a platform that supports
only multithreading, the request responder may run in a thread.

Moreover, the app framework needs to provide a consistent API for
different app running environments, such as device-side, client-side,
and simulator, thus greatly reducing the cost of development.

The app framework should also hide the details of the different application
protocols, so the app can use one request responder to serve a request
in different protocols, for example, HTTP, CoAP, or MQTT.

In order to achieve the above goals, we use data bus as an infrastructure,
which interchanges the data between different activities and services
in JSON format, and use URI to determine the identity of a resource,
regardless it is located in other thread of the same process,
other process, other device, other client, or other remote server.

## Activity and Intent

## Service

### Request Responder

### Representation of Response Data

## Assets

## Interacting with System Daemons

## Infrastructure and Tools

### Sandbox

On device, HybridOS app runs in Linux sandbox.

For more information, please refer to [HybridOS Security Design].

### hiBus

hiBus provides a secure data bus mechanism for communication between
different modules of the system. One HybridOS app can send commands to
the specified server via hiBus, the server returns the execution result,
or HybridOS can listen for certain types of events, and the underlying
server or daemon sends events to the app via uBus.

For more information, please refer to [hiBus].

### hiWebKit

[hiWebKit], a WebKit derivative, provides support for
[HybridOS View Markup Language], as well as the popular Web standards
and specifications such as HTML 5.x and CSS 3.

### HFCL

HFCL ([HybridOS Foundation Class Library]) provides a set C++ APIs to
create and manage resource, activities, services for your HybridOS apps,
also provides support for customizing the view type defined by HVML.

### hybrid.js

hybrid.js provides APIs for the JavaScript edition of one HybridOS app,
to create and manage resource, activities, and services of it.

For more information, please refer to [hybrid.js].

### Simulator

For a long time, the development of an embedded or IoT apps is
basically a loop of the following steps:

1. Write code on the host;
2. Cross compilation on the host;
3. Transfer the image to the development board;
4. Run the program on the development board;
5. If encountered any problem, go to the first step.

Through high-level abstraction, HybridOS isolates apps, servers, and
the underlying details of system. As a result, most of the debugging work
can be done on the host. Not only that, HybridOS's device emulation environment
can also simulate the underlying communication protocols such as mobile/wireless
networks (NB-Iot, 4G/LTE, Bluetooth, WiFi) and other peripherals.
This will greatly reduce the development complexity of HybrdiOS apps and help
the developers focus on business code rather than system code.

For more information, please refer to [HybridOS Device Simulation Environment].

[Beijing FMSoft Technologies Co., Ltd.]: https://www.fmsoft.cn
[FMSoft Technologies]: https://www.fmsoft.cn
[HybridOS Official Site]: https://hybrid.fmsoft.cn

[MiniGUI]: http:/www.minigui.com
[WebKit]: https://webkit.org
[HTML 5.3]: https://www.w3.org/TR/html53/
[DOM Specification]: https://dom.spec.whatwg.org/
[WebIDL Specification]: https://heycam.github.io/webidl/
[CSS 2.2]: https://www.w3.org/TR/CSS22/
[CSS Box Model Module Level 3]: https://www.w3.org/TR/css-box-3/

[HybridOS Architecture]: https://github.com/FMSoftCN/hybridos/wiki/HybridOS-Architecture
[HybridOS App Framework]: https://github.com/FMSoftCN/hybridos/wiki/HybridOS-App-Framework
[HybridOS View Markup Language]: https://github.com/FMSoftCN/hybridos/wiki/HybridOS-View-Markup-Language
[hiWebKit]: https://github.com/FMSoftCN/hybridos/wiki/hiWebKit:-An-WebKit-Derivative-for-HybridOS
[hiBus]: https://github.com/FMSoftCN/hybridos/wiki/hiBus:-A-Secure-Data-Bus-Mechanism
[HybridOS Foundation Class Library]: https://github.com/FMSoftCN/hybridos/wiki/HybridOS-Foundation-Class-Library
[HybridOS Security Design]: https://github.com/FMSoftCN/hybridos/wiki/HybridOS-Security-Design
[HybridOS Device Simulation Environment]: https://github.com/FMSoftCN/hybridos/wiki/HybridOS-Device-Simulation-Environment
[HybridOS Code and Development Convention]: https://github.com/FMSoftCN/hybridos/wiki/HybridOS-Code-and-Development-Convention

