OpenOverlayRouter supports the following features:

* xTR / MN

    - Register to the Mapping System
    - Request mappings
    - Reply to mapping requests
    - Encapsulate data packets (LISP and VXLAN-GPE)
    - Decapsulate data packets (LISP and VXLAN-GPE)
    - RLOC Probing (user configurable)
    - IPv6 full support (EIDs and RLOCs)
    - Interface management 
    - Multihoming
    - Experimental NAT traversal
    - Explicit Locator Path (ELPs)
    - Instance ID / VNI support
    - NETCONF/YANG configurable
    - VPP support (only for IPv4 RLOCs)
    - Specify destination EID prefixes (only linux and OpenWRT)

* RTR

    - Request mappings
    - Reply to mapping requests
    - Reencapsulate data packets (LISP and VXLAN-GPE)
    - RLOC Probing (user configurable)
    - IPv6 full support (EIDs and RLOCs)
    - Interface management 
    - Multihoming
    - Explicit Locator Path (ELPs)
    - Instance ID / VNI support
    - Experimental NAT traversal

* MS / MR

    - Process registration requests
    - Notify correct registration
    - Accept more specific entries
    - Reply to mapping requests when Proxy Relpy activated
    - Forward requests to xTRs
    - IPv6 full support (EIDs and RLOCs)
    - Interface management 
    - Explicit Locator Path (ELPs)
    - Instance ID support
    - Experimental NAT traversal
    - Process DDT Map Requests
    
* DDT
    - DDT authoritative sites
    - DDT delegated sites
    - Process encapsulated DDT map request
    - Process and generate Map Referrals   
    - Instance ID / VNI support
    
* DDT-MR
    - Process mapping requests and forward them to DDT root nodes
    - Instance ID / VNI support

* Others
    - Quick creation of a VM with all prerequisites using Vagrant
    - OOR as a container using Dockers

OpenOverlayRouter has been tested and is interoperable with:

* Cisco
* lispers.net
* OpenLISP
* ODL
* Netopeer
