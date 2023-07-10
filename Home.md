# Welcome to the Sly Technologies Repos!

## Getting Started
Sly Technologies' software is written in Java, with certain parts in native C/C++ as well, and provides APIs (Application Programming Interface) for capturing, analyzing and manipulating network packets.

There are several Java modules which are the starting point for your applications. These modules provide different APIs for different purposes and implement different capabilities. Some modules/libraries are standalone and other require other Sly Technologies modules, which provide specific capabilities such as providing support for high level protocols.

The following is a summary of the standalone modules:
*  jNetWorks - a very high performance network capture and analysis library which provides support for mutliple host buffers, captures from many interfaces, merging and distributing traffic to multiple CPUs using software emulation or hardware acceleration when combined with Napatech Smart NIC adapters. IP fragment reassembly, TCP stream support, Network Flows, and many more high level features, all available and hardware accelerated or software emulated.
*  jNetPcap Pro - a protocol enabled libpcap library. The library extends the base jNetPcap library with the well known native Libpcap API available in Java, but in addition, full protocol support for dissecting packets, IP fragment reassembly, TCP stream support and many more protocol level functionality, all available through inclusion of specific protocol Java modules on the module path.
* jNetPcap v2 - the standard libpcap API and an upgrade from legacy jNetPcap Legacy module (v1). This is an upto date full libpcap API exported in Java. 
* jNetNtAPI - Napatech NTAPI export in java. All of the Napatech native software features are made available in Java. Napatech Smart NIC NTAPI software configures Napatech adapters for various modes of functionality include inline traffic forwarding (port to port in hardware), software assisted filtering and processing, captures and packet transmission. Smart NIC adapters upto multiple 100Gbps line speeds are supported and are made available in Java.

## Software Release Schedule
We have posted the software release schedule and each module within [our main repo][slytechs-repos], which provides more specific information about the progress and next expected release. You can also check here for the overall [software release schedule][release-schedule].

Now that the main software functionality is finished for jnetpcap, jnetpcap-pro, jnetworks and jnetntapi libraries, we plan to release a new feature update every month with bug fix updates in between. 

> **Trademark Disclaimer**
The names of actual companies and products mentioned herein may be the trademarks of their respective owners. The use of these names does not imply endorsement by their respective owners.
Napatech, SmartNIC adapters and NT_API are trademarks of Napatech A/S. All other trademarks are the property of their respective owners.

[slytechs-repos]: https://github.com/slytechs-repos?tab=repositories
[release-schedule]: https://github.com/slytechs-repos/slytechs-repos/wiki/2.-Software-Release-Schedule