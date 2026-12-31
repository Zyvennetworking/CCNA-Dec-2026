**Ethernet Frames**

**Ethernet Frame Structure**

What is it?
•	An Ethernet frame is the Layer 2 PDU used on wired LANs (IEEE 802.3 / Ethernet II).
•	It has a header (addresses and type), the data, and a trailer (error check).

**The fields, in order**
--------------------------------------------------------------------------------------------------------------------------------------
**Field**	                 |   **Size**	        |                  **Purpose**                                                   |
-----------------------------|----------------------|--------------------------------------------------------------------------------|
Preamble	                 |    7 bytes	        |        Alternating 1s and 0s that let the receiver sync its clock              |
-----------------------------|----------------------|--------------------------------------------------------------------------------|
SFD (Start Frame Delimiter)	 |    1 byte	        |      Marks the real start of the frame                                         |
-----------------------------|----------------------|--------------------------------------------------------------------------------|
Destination MAC	             |    6 bytes	        |           Who the frame is for                                                 |
-----------------------------|----------------------|--------------------------------------------------------------------------------|
Source MAC	                 |    6 bytes	        |           Who sent the frame                                                   |
-----------------------------|----------------------|--------------------------------------------------------------------------------|
Type (or Length)	         |    2 bytes	        |          What is inside: 0x0800 IPv4, 0x0806 ARP, 0x86DD IPv6                  |
-----------------------------|----------------------|--------------------------------------------------------------------------------|
Data (payload)	             |   46 to 1500 bytes	|       The packet from Layer 3                                                  |
-----------------------------|----------------------|--------------------------------------------------------------------------------|
FCS (Frame Check Sequence)	 |    4 bytes	        |       CRC error check, in the trailer                                          |
--------------------------------------------------------------------------------------------------------------------------------------
Memory hook: **P**lease **S**ay **D**ear **S**ir **T**ake **D**ata **F**ast = Preamble, SFD, Destination, Source, Type, Data, FCS.

*Key points*
•	Frame size is 64 to 1518 bytes (counted from Destination MAC to FCS; preamble and SFD are not counted). With an 802.1Q VLAN tag
    it can reach 1522.
•	The maximum payload (MTU) is 1500 bytes. If the payload is below 46 bytes, padding is added to reach the 64-byte minimum.
•	Smaller than 64 = runt frame. Larger than 1518 = giant frame (jumbo frames of about 9000 bytes are used only where configured).
•	FCS: the sender calculates a CRC value, and the receiver calculates it again. If they differ, the frame is dropped silently.    
    Ethernet does not resend; TCP at Layer 4 notices and resends.
•	Type field: tells the receiver which protocol should get the payload (IPv4, ARP, IPv6).
