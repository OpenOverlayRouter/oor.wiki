LISP (Locator/Identifier Separation Protocol) is a new network protocol that aims to improve the Internet in several ways. With LISP, where you are (location) and who you are (identity) are no longer tied to a single IP address. It follows a “map-and-encap” approach, where identifiers are mapped to locators, and packets are encapsulated prior to be routed. Open Overlay Router (OOR) is the open-source implementation of LISP for Linux, which allows anyone to enjoy LISP features. OOR is entirely written in standard C using standard libraries.

With its very recent standardization into multiple IETF RFCs, the Locator/ID Separation Protocol has validated its momentum as an exciting new mechanism for enterprises, service providers and users to introduce new capabilities to their networks in one, common, simple architecture. The last few months, the OOR open-source project has grown from a pure LISP mobile node implementation (on Android phones) to a full-featured and fully-RFC-compliant LISP tunnel router implementation. In its latest version, the OOR’s significantly simplified and, yet, more robust user-space-only residing code base runs on Linux desktops, servers and embedded Linux OpenWrt routers and enables full IPv6 support, mobility, simplified multi-homing, virtual private networking and data center virtual machine mobility. Thanks to its inter-operability with reference LISP implementations (IOS, NX-OS), OOR opens the door for enthusiastic users, developers and the research community to explore the real-world behavior of the LISP within the Beta-Network, the largest public multi-company and multi-vendor network of more than 200 LISP-enabled networks spread in 20 different countries.

The OOR community proposes these projects to the Google Summer of Code 2019 candidates.

## Port OOR to OSX/Windows

OOR is only supported on Linux-flavor systems (Linux, OpenWRT and Android). This project aims to port OOR to OSX or Windows systems.

1. The student can choose which system to port to based on his/her own preferences and available equipment.
2. Code migration to target system should be straightforward, but several aspects on OOR are very OS dependent and will require special attention:
   - The network configuration code should be moved from Linux specific to target system specific.
   - Socket communication is a key point in OOR and porting efforts should handle with care low level socket details
   - OOR uses a TUN/TAP device to encapsulate packets. TUN/TAP is supported in both target OS, but not in the same way it is on Linux.
   - System variables and constants should be adapted and adjusted from Linux ones to target system ones
3. OOR supports different ways to be configured, mostly based on text files. These files and its format are platform specific and vary even within different Linux-flavors. Porting should include a way to configure OOR on the target OS. This way it is up to the student, he/she can port one of the previous ones or develop his/her own configuration system.
4. A launch system is required for target OS, that should be coherent with the OS philosophy.
5. Native graphical user interface for the target system is not required, but it will be a plus.

**Technologies:** C

**Skills:** Basic networking knowledge. Familiar with Windows or OSX software development.

**Mentor (OSX port):** Oriol Martí (oriol.mari@est.fib.upc.edu)

**Mentor (Windows port):** Albert Cabellos (acabello@ac.upc.edu)

## Automatic testing for Open Overlay Router

**Brief:** The objective of this project is to design and implement an automatic tool or set of tools to test OOR.
1. Ideally, OOR testing covers two scenarios: software testing and networking testing. 
2. Software testing should test the code itself, its formal correctness and error proneness. 
   - Test code must be developed and OOR code should be adapted to be test-aware.
   - It is desirable to follow some unit testing alike approach, like the xUnit framework. 
   - Existing unit testing frameworks for C like “Check” are encouraged to be used
3. Networking testing refers to the behavior of OOR regarding LISP protocol
   - OOR correct LISP operation must be tested by means of a test network.
   - Different instances of OOR should be running on different devices, communications between each other and with other LISP devices must be established, and correct LISP behavior must be observed.
   - Virtualization solutions for managing multiple OOR instances are encouraged. A solution like User-mode Linux should be deployed for testing purposes.
   - Automatic test over the test network with automatic result gathering is required
   - A centralized way of defining, configuring and operate the test network is desirable
4. Students can focus on the test scenario they feel more confident about or more challenging, but a full test solution, covering both cases, is desirable.

**Technologies:** C

**Skills:** Basic networking knowledge. Familiar with unit testing frameworks. Familiar with virtualization solutions.

**Mentor:** Albert López (alopez@ac.upc.edu)

## Confidentiality for OOR with Wireguard

**Intro:** Wireguard (https://www.wireguard.com/) is VPN implementation in the Linux Kernel 


The LISP Beta Network (www.lisp4.net) is a multi-vendor worldwide experimental network with more than 200 participating institutions over more than 20 countries. The main goal of this project is to develop, following the Software-Defined Networking paradigm, an extension to a SDN controller to provision, monitor, troubleshoot and visualize the LISP BETA network from a central server. This will be done extending the open-source OpenDayLight SDN controller [https://www.opendaylight.org/](https://www.opendaylight.org/).

**Brief:** Currently, OOR cannot encrypt network traffic. The objective of this project is to integrate OOR with Wieguard, so that LISP data packets are encrypted when two or more OOR instances set up tunnels among them. 



Develop a module for the OpenDayLight SDN controller to provision, troubleshoot, monitor and visualize the LISP Beta network:
   - Develop a southbound protocol (CLI) to connect with routers
   - Develop a database within ODL to store the information, this can be done also extending the existing LISPFlowMappings OpenDayLight module
   - Develop a UI to visualize the information, for this consider NextUI
   - Develop the required logic to troubleshoot and monitor the network

**Technologies:** C, Linux kernel networking

**Skills:** Basic networking knowledge. Familiar with Virtual Private Networks.

**Mentors:** Jordi Paillissé (jpvilanova@gmail.com)

## Realizing the first Internet of Everything OOR Implementation

**Intro:** In the upcoming era of ubiquitous cognition, the capability of gathering, procession and presenting vast amounts of data captured by spatially distributed sensors in an efficient and low-cost way is as essential as ever. Although a plethora of ultra-low cost and physically small sensors have been demonstrated, only few of these research efforts have managed to integrate these sensing modules with massive wireless sensor network (WSN) platforms or cyber-physical systems; a sine-qua-non step. The paradigm of the IoT/IoE, backed by machine-to-machine (M2M) communication functionality, involves the combination of Internet-connected embedded devices with Web-based services, so that these devices are universally an integral part of the Internet. 

**Brief:** The objective of this project is to identify the least powerful, in terms of computational power and memory, hardware platform (e.g., WSN or "cyber-physical system") that can support the LISP router implementation.
 
1. Exploit inherent LISP features, such as mobility, lifetime unique identity retainment and, in the future, multihoming over the inherently broadcast wireless communication medium, for IoT/IoE applications.
2. Identify the hardware platform (examples are Raspberry Pi, Arduino or less powerful ARM-powered platforms provided by Texas Instruments, Microchip and others) that:
   - Has already IPv6 protocol stack support and could potentially support other foundational protocols (e.g. the Routing Protocol for Low-Power and Lossy Networks (RFC6554))
   - Possesses at least one wireless interface (e.g. IEEE 802.11 or 802.15.4 over 2.4 GHz, 900 MHz and/or 433 MHz ISM bands)
3. Port the C language router implementation of OOR onto the chosen platform
4. Not required but a big plus:
Put together a small-scale wireless sensor network with any kind of sensing module as an example application. Consider renewable energy scavenging solutions for powering the platform (solar, ambient wireless, or other)

**Technologies:** C

**Skills:** Basic networking knowledge. Familiarity with Embedded Linux.

**Mentor:** Albert Cabellos (acabello@ac.upc.edu)



