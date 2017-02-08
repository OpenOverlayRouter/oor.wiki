LISP (Locator/Identifier Separation Protocol) is a new network protocol that aims to improve the Internet in several ways. With LISP, where you are (location) and who you are (identity) are no longer tied to a single IP address. It follows a “map-and-encap” approach, where identifiers are mapped to locators, and packets are encapsulated prior to be routed. Open Overlay Router (OOR) is the open-source implementation of LISP for Linux, which allows anyone to enjoy LISP features. OOR is entirely written in standard C using standard libraries.

With its very recent standardization into multiple IETF RFCs, the Locator/ID Separation Protocol has validated its momentum as an exciting new mechanism for enterprises, service providers and users to introduce new capabilities to their networks in one, common, simple architecture. The last few months, the OOR open-source project has grown from a pure LISP mobile node implementation (on Android phones) to a full-featured and fully-RFC-compliant LISP tunnel router implementation. In its latest version, the OOR’s significantly simplified and, yet, more robust user-space-only residing code base runs on Linux desktops, servers and embedded Linux OpenWrt routers and enables full IPv6 support, mobility, simplified multi-homing, virtual private networking and data center virtual machine mobility. Thanks to its inter-operability with reference LISP implementations (IOS, NX-OS), OOR opens the door for enthusiastic users, developers and the research community to explore the real-world behavior of the LISP within the Beta-Network, the largest public multi-company and multi-vendor network of more than 200 LISP-enabled networks spread in 20 different countries.

The OOR community proposes these projects to the Google Summer of Code 2017 candidates.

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

Automatic testing for Open Overlay Router

Brief: The objective of this project is to design and implement an automatic tool or set of tools to test OOR.


