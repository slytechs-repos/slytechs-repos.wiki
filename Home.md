# Welcome to the Sly Technologies Repos!
Sly Technologies' software is a powerful and versatile network packet capture, analysis, and manipulation library written in Java, with certain parts in native C/C++ (installed optionally). It provides a variety of APIs for different purposes, including capturing, analyzing, and manipulating network packets.

## Getting Started
Sly Technologies software is modular, with several Java modules that can be used as the starting point for your applications. These modules provide different APIs for different purposes and implement different capabilities. Some modules are standalone, while others require other Sly Technologies modules to provide specific capabilities, such as support for high-level protocols.

The software is designed to be scalable and extensible, and it can be used for a variety of purposes, including network troubleshooting, security analysis, and performance monitoring.

The following is a summary of the standalone modules:
*  **jNetWorks** is a high-performance network capture and analysis library that provides support for multiple host buffers, captures from many interfaces, merging and distributing traffic to multiple CPUs using software emulation or hardware acceleration when combined with Napatech Smart NIC adapters. It also supports IP fragment reassembly, TCP stream support, Network Flows, and many more high-level features, all available and hardware accelerated or software emulated.
*  **jNetPcap Pro** is a protocol-enabled libpcap library that extends the base jNetPcap library with the well-known native Libpcap API available in Java. It also includes full protocol support for dissecting packets, IP fragment reassembly, TCP stream support, and many more protocol-level functionalities. All of these features are available through the inclusion of specific protocol Java modules on the module path.
* **jNetPcap** is an upgrade from the legacy jNetPcap Legacy module (v1) and provides the standard libpcap API in Java. It is an up-to-date implementation of the libpcap API, and it includes all of the features that are available in the latest version of libpcap.
* **jNetNtAPI** is a Java library that provides access to the Napatech NTAPI software. The NTAPI software is used to configure Napatech Smart NIC adapters for various modes of functionality, including inline traffic forwarding (port to port in hardware), software assisted filtering and processing, captures and packet transmission. Smart NIC adapters up to multiple 100Gbps line speeds are supported and are made available in Java.

## Software Release Schedule
We have posted the software release schedule and each module within our [main repository][slytechs-repos], which provides more specific information about the progress and next expected release. You can also check the overall [software release schedule here.][release-schedule].

Now that the main software functionality is finished for jnetpcap, jnetpcap-pro, jnetworks and jnetntapi libraries, we plan to release a new feature update every month with bug fix updates in between. 

## Trademark Disclaimer
The names of actual companies and products mentioned in this document may be trademarks of their respective owners. The use of these names does not imply endorsement by their respective owners.

Specifically, the names "Napatech", "SmartNIC adapters", and "NT_API" are trademarks of Napatech A/S. All other trademarks are the property of their respective owners.

This disclaimer is intended to comply with the requirements of the Trademark Act of 1946, as amended.

[slytechs-repos]: https://github.com/slytechs-repos?tab=repositories
[release-schedule]: https://github.com/slytechs-repos/slytechs-repos/wiki/2.-Software-Release-Schedule