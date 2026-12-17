**What is a MAC Address?**

MAC stands for Media Access Control.

A MAC address is a unique hardware address assigned to a network interface card (NIC) or network interface.
It is used to identify a device on a local network (LAN).

Example:
Imagine that every student in this classroom has a unique ID card. Even if two students have the same name, their ID numbers are different. Similarly, every network interface has a MAC address that helps identify it on a local network.

**MAC Address Formation**

A MAC address is normally 48 bits (6 bytes) long.
It is represented using hexadecimal numbers.

**Example: 00:1A:2B:3C:4D:5E**

* 6 groups of hexadecimal numbers.
* Each group contains 2 hexadecimal digits.
* Total 12 hexadecimal digits.
* The first 3 bytes typically identify the manufacturer (OUI).
* The remaining 3 bytes identify the interface within that allocation.

Examples of manufacturer prefixes include those assigned to companies such as Intel, Cisco, and Samsung.

**How MAC Address Works**

Steps:
* Computer A needs to find Computer B's MAC address.
* If it does not know the address, it uses ARP in IPv4 networks.
* Computer A sends an Ethernet frame addressed to Computer B's MAC address.
* The switch checks its MAC address table.
* The switch forwards the frame to the correct port.
Important: A switch learns MAC addresses by examining the source MAC addresses of incoming Ethernet frames.
MAC address = Local delivery identification used to get the parcel to the correct device on the local network.

What is ARP?
ARP stands for Address Resolution Protocol.
ARP is a protocol used in IPv4 networks to find the MAC address of a device when its IP address is known.
In simple words:
ARP converts an IPv4 address into a MAC address within a local network.

