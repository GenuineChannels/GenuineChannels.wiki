[[/images/GenuineChannelsWebsiteHeader.png|Genuine Channels]]

GenuineChannels is a complete .NET remoting package for clients behind NAT, Firewall, and proxy; guaranteed call timeout; and other conditions with unstable communications. With Genuine Channels, clients can detect whether the server was restarted; receive better options while hosting; and get compression, encryption, and SSPI support, as well as simplified event development and IP multicasting support.

## Feature highlights

Besides offering steady connections in any environment thanks to configurable reconnect feature, Genuine Channels support communication with clients located behind firewalls, NAT and proxy servers (including those requiring authorization). Data encryption managed by security sessions and data compression without installing sinks provide for both easier coding and fast and secure client-server communication.
 
Genuine Channels is intended mainly for .NET developers who would like to save time by utilizing much improved .NET channels when developing client-server solutions. Much care is taken about reliable server side performance, which to mention, can operate outside IIS. This includes predictable and customizable invocation times, automatic connection re-establishing, decreased bandwidth with several messages sent in one packet via GHTTP channels and reduced server loads thanks to IP multicast feature. Genuine Channels broadcast engine allows for advanced events management in distributed applications, while built-in GUI-render engine allows for displaying network usage stats in real time.

## Getting started
* [Programming Guide.pdf](https://github.com/zyanfx/GenuineChannels/blob/master/Genuine%20Channels/Programming%20Guide.pdf)
* [Debugging Guide.pdf](https://github.com/zyanfx/GenuineChannels/blob/master/Genuine%20Channels/Debugging%20Guide.pdf)
* [Download GenuineChannels API Reference (CHM)](https://github.com/zyanfx/GenuineChannels/raw/master/Genuine%20Channels/GenuineChannelsReference.chm)

## Gist samples

* [Minimal Hello World application using programmatic configuration and GTCP channel](https://gist.github.com/yallie/483f5773ef2372a3cc493a2b3a43a9e2)
* [The same application using GXHTTP client/server channel](https://gist.github.com/yallie/090b69bb3ed15580a0547c81fc6a36c5)
* [The same application using GXHTTP server channel with GHTTP client channel](https://gist.github.com/yallie/305d62fe7ec166e516e1d7cd3ac77c02)

## Samples

* [Accessibility for clients behind NAT, Firewall and proxy](https://github.com/zyanfx/GenuineChannels/tree/master/Genuine%20Channels/WhyGenuineChannels/Accessibility%20for%20clients%20behind%20NAT%2C%20Firewall%20and%20proxy) ([Description.pdf](https://github.com/zyanfx/GenuineChannels/blob/master/Genuine%20Channels/WhyGenuineChannels/Accessibility%20for%20clients%20behind%20NAT%2C%20Firewall%20and%20proxy/Description.pdf))
* [Broadcast Engine](https://github.com/zyanfx/GenuineChannels/tree/master/Genuine%20Channels/WhyGenuineChannels/Broadcast%20Engine) ([Description.pdf](https://github.com/zyanfx/GenuineChannels/blob/master/Genuine%20Channels/WhyGenuineChannels/Broadcast%20Engine/Description.pdf))
* [Guaranteed call timeout](https://github.com/zyanfx/GenuineChannels/tree/master/Genuine%20Channels/WhyGenuineChannels/Guaranteed%20call%20timeout) ([Description.pdf](https://github.com/zyanfx/GenuineChannels/blob/master/Genuine%20Channels/WhyGenuineChannels/Guaranteed%20call%20timeout/Description.pdf))
* [IP Multicast](https://github.com/zyanfx/GenuineChannels/tree/master/Genuine%20Channels/WhyGenuineChannels/IP%20Multicast) ([Description.pdf](https://github.com/zyanfx/GenuineChannels/blob/master/Genuine%20Channels/WhyGenuineChannels/IP%20Multicast/Description.pdf))
* [Non-blocking calls](https://github.com/zyanfx/GenuineChannels/tree/master/Genuine%20Channels/WhyGenuineChannels/Non-blocking%20calls) ([Description.pdf](https://github.com/zyanfx/GenuineChannels/blob/master/Genuine%20Channels/WhyGenuineChannels/Non-blocking%20calls/Description.pdf))
* [Security Session Demo](https://github.com/zyanfx/GenuineChannels/tree/master/Genuine%20Channels/WhyGenuineChannels/Security%20Session%20DEMO) ([Description.pdf](https://github.com/zyanfx/GenuineChannels/blob/master/Genuine%20Channels/WhyGenuineChannels/Security%20Session%20DEMO/Description.pdf))

## Articles

### Overview

* [About the project](About-the-project)
* [Key features](Key-Features)
* [Marketing bullshit](Key-Benefits)
* [Genuine Channels versus others](Genuine-Channels-versus-others)
* [Frequently Asked Questions](FAQ)
* [Testimonials](Testimonials)

### Solutions

* [How to transfer huge volume of data](How-to-transfer-huge-volume-of-data)
* [How to transfer large DataSet](How-to-transfer-large-DataSet)
* [Lease Management](Lease-Management)
* [Long-duration invocations](Long-duration-invocations)
* [Direct Exchange Manager](Direct-Exchange-Manager)
* [SSPI Kerberos Delegation](SSPI-Kerberos-Delegation)
* [Using the SharedMemory Channel with Windows Vista and above](SharedMemory-Channel)

### Basic Design

* [How to trace the client](How-to-trace-the-client)
* [.NET Remoting — Events. Events? Events!](Remoting-Events)
* [IP Multicasting](IP-Multicasting)
* [Pure Interface-Based Approach](Pure-Interface-Based-Approach)