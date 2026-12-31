**Encapsulation and Decapsulation.**
What is it?
**Encapsulation:** as data goes down the layers on the sender, each layer adds its own header (and Layer 2 also adds a trailer). Data is wrapped.

**Decapsulation:** on the receiver, data goes up and each layer removes and reads its own header. Data is unwrapped.

**Worked example:** PC1 opens a web page on a server

PC1: IP 192.168.1.10, server: IP 10.0.0.5, a router sits in between.
1.	**Application:** the browser creates an HTTP GET request (data).

2.	**Transport:** TCP adds source port 50432 (random) and destination port 80, plus sequence number. This is a segment.

3.	**Network:** IP adds source 192.168.1.10 and destination 10.0.0.5. This is a packet.

4.	**Data Link:** Ethernet adds source MAC (PC1), destination MAC (the router’s MAC, because the server is on another network), and an FCS trailer. This is a frame.

5.	**Physical:** the frame is sent as bits.

**At the router:** it decapsulates to the packet, reads the destination IP, chooses the route, and re-encapsulates in a new frame with new MAC addresses.

**Golden rule:** IP addresses and ports stay the same end to end. MAC addresses change at every hop.
