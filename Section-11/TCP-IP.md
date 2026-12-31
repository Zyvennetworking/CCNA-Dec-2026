**TCP/IP Model and Its Layers**

What is it?
•	TCP/IP is the protocol suite the Internet runs on. The model grew out of ARPANET research in the 1970s.
•	It is a practical, protocol-based model. OSI is the theory, TCP/IP is the real thing.
•	CCNA uses 4 layers. Some textbooks show 5 by splitting the bottom layer into Data Link and Physical.
Example: the post office, simplified
•	Application: you write the letter in a format the post office accepts.
•	Transport: you choose registered or ordinary post, and number the pages.
•	Internet: the address and the route between cities.
•	Network Access: the local postman and the roads.

**The four layers**
-------------------------------------------------------------------------------------------------------------
**TCP/IP layer**|         **Job	Protocols and examples**                                                     |
----------------|--------------------------------------------------------------------------------------------|
Application	    |  Gives services to user programs	HTTP, HTTPS, DNS, DHCP, FTP, SMTP, SSH, Telnet           | 
----------------|--------------------------------------------------------------------------------------------|
Transport	    |  End-to-end delivery using ports	TCP, UDP                                                 |
----------------|--------------------------------------------------------------------------------------------|
Internet	    |  Logical addressing and routing	IPv4, IPv6, ICMP                                         |
----------------|--------------------------------------------------------------------------------------------|
Network Access	|  Delivery on the local link and physical signals	Ethernet, Wi-Fi (802.11), device drivers |
-------------------------------------------------------------------------------------------------------------|

Real-time example: opening youtube.com
1.	Application: the browser asks DNS for the IP address, then sends an HTTPS request.
2.	Transport: TCP port 443 sets up reliable delivery.
3.	Internet: IP carries the packet across many routers.
4.	Network Access: Wi-Fi or Ethernet carries it over the first hop.

**Topic 04: Mapping OSI Layers to the TCP/IP Model**
--------------------------------------------------------------
OSI layer	   |  TCP/IP layer (4-layer) |	5-layer version  |
---------------|-------------------------|-------------------|
7 Application  |  Application	         |   Application     |
---------------|-------------------------|-------------------|
6 Presentation |  Application	         |   Application     |
---------------|-------------------------|-------------------|
5 Session	   |  Application	         |   Application     |
---------------|-------------------------|-------------------|
4 Transport	   |  Transport	             |   Transport       |
---------------|-------------------------|-------------------|
3 Network	   |  Internet	             |   Network         |
---------------|-------------------------|-------------------|
2 Data Link	   |  Network Access	     |   Data Link       |
---------------|-------------------------|-------------------|
1 Physical	   |   Network Access	     |   Physical        |
--------------------------------------------------------------
**Key points**

•	OSI layers 5, 6, 7 become one Application layer in TCP/IP, because real applications such as a browser handle formatting, encryption and sessions themselves.
•	OSI layers 1 and 2 become one Network Access layer.
•	Transport (4) and Network/Internet (3) map one-to-one.
•	The model names differ (Network vs Internet) but the job is the same.

**Where do common things sit?**
--------------------------------------------------------------
Item	                     |OSI layer	 |   TCP/IP layer    |
-----------------------------|-----------|-------------------|
HTTP, DNS, SMTP	             |    7	     |    Application    |
-----------------------------|-----------|-------------------|
TLS/SSL (encryption)	     |    6 	 |    Application    |
-----------------------------|-----------|-------------------|
TCP, UDP	                 |    4	     |    Transport      |
-----------------------------|-----------|-------------------|
IP, ICMP	                 |    3	     |    Internet       |
-----------------------------|-----------|-------------------|
Ethernet frame, MAC, switch	 |    2	     |    Network Access |
-----------------------------|-----------|-------------------|
Cable, fibre, radio	         |    1	     |    Network Access |
--------------------------------------------------------------
Common confusion to clear: “Is TLS Layer 6 or 7?” In OSI exams the answer is Presentation (Layer 6) because of encryption. In practice it works between Application and Transport.