# ![](http://www.silverware.io/images/sw-logo.png) SilverWare

[SilverWare](http://www.silverware.io/) is a minimalistic, modularized, highly configurable, and easy-to-use microservices platform.
It builds on the existing technologies such as Apache Camel, CDI (Weld), Drools, Hystrix, JGroups, JMS, REST, Vert.x, and others.

## Microservice Providers
SilverWare is divided into multiple modules called microservice providers each of which provides different subset of the platform's capabilities.
Developers can choose which providers they want to use by adding them as their project dependencies.
This ensures that there are no unnecessary third party libraries and so the resulting application has a reasonable size.

Right now, the following microservice providers are available in SilverWare:
* ActiveMQ Microservice Provider
* Camel Microservice Provider
* [CDI Microservice Provider](https://github.com/SilverThings/SilverWare/wiki/CDI-Microservice-Provider)
* Cluster Microservice Provider
* Drools Microservice Provider
* HTTP Invoker Microservice Provider
* [HTTP Server Microservice Provider](https://github.com/SilverThings/SilverWare/wiki/http-server-microservice-provider)
* [Hystrix Microservice Provider](https://github.com/SilverThings/SilverWare/wiki/Hystrix-Microservice-Provider)
* Monitoring Microservice Provider
* [REST Client Microservice Provider](https://github.com/SilverThings/SilverWare/wiki/REST-Client-Microservice-Provider)
* Vert.x Microservice Provider

## Examples
You can find various examples how to use SilverWare in [SilverWare-Demos](https://github.com/SilverThings/SilverWare-Demos) repository.
It contains both complex demos and simple quickstarts for different microservice providers.

## Contributions
Any contribution to SilverWare project is welcome, whether it is enhancement or a bug fix. 
[Create a new issue](https://github.com/SilverThings/SilverWare/issues/new) to discuss your suggestions with other developers.

Before making any changes to the source code, please read [How To Contribute](https://github.com/SilverThings/SilverWare/wiki/How-To-Contribute) guide.