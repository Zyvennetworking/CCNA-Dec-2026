**Topic 01: Purpose and Structure of the OSI Reference Model**

What is it?
•	OSI stands for Open Systems Interconnection. It was published by ISO (International Organization for Standardization) in 1984.
•	It is a reference model: a blueprint that splits network communication into 7 layers. It is not a protocol and not software.
•	Each layer has one clear job and works with the layer directly above and below it.

Example: sending a courier parcel (use this analogy all day)

•	7 Application: you decide to send a gift and write the letter.
•	6 Presentation: you translate the letter into a language the receiver reads, seal it (encrypt) and compressit.
•	5 Session: you open a delivery order with the courier company and keep it open until the job is done.
•	4 Transport: the parcel is split into boxes numbered 1/3, 2/3, 3/3, and you choose tracked or normal delivery.
•	3 Network: you write the city and PIN code, and the best route between cities is chosen.
•	2 Data Link: a local van moves the box to the next hub using local street addresses.
•	1 Physical: the road and truck that physically carry it.

Why do we need a layered model?
•	Standard for everyone: a Cisco switch, a Dell laptop and a Samsung phone work together because all follow the same rules.
•	Divide and conquer: one big problem becomes seven small ones.
•	Independent change: Wi-Fi can replace Ethernet without rewriting the browser.
•	Troubleshooting: engineers say “it is a Layer 1 problem” and find faults quickly.
•	Common language: terms like Layer 2 switch and Layer 3 routing mean the same worldwide.
Structure
•	Layers are numbered from the bottom: 1 Physical, 2 Data Link, 3 Network, 4 Transport, 5 Session, 6 Presentation, 7 Application.

•	Upper layers (5-7): deal with applications and data. Lower layers (1-4): deal with moving the data.
•	On the sender, data moves down the layers. On the receiver, it moves up.
•	Memory aids: top-down “All People Seem To Need Data Processing.

Real-time example: “I cannot open Google.” Troubleshoot from the bottom:

•	Layer 1: is the cable plugged in, is the Wi-Fi on?
•	Layer 2: is the link light on, is the switch port up?
•	Layer 3: does the PC have an IP address, can it ping the gateway?
•	Layer 4: is a firewall blocking port 443?
•	Layer 7: is the browser or DNS the problem?

**Layer by layer.**

Layer 7, Application: the doorway between you and the network. Note that Chrome itself is not the layer; the  protocols it uses (HTTP, DNS) are. Example: typing a web address uses HTTP and DNS.

Layer 6, Presentation: the translator and packer. It converts data to a common format, compresses it, and encrypts it. Example: the padlock in HTTPS (encryption), a photo saved as JPEG.

Layer 5, Session: the conversation manager. It opens a dialogue, keeps it alive and closes it. Example: a video call stays connected, or a bank login session times out after inactivity.

Layer 4, Transport: delivers data from one application to another using port numbers. TCP is reliable (tracked delivery), UDP is fast (normal post). It also splits large data into segments and controls flow. Example: a web page uses TCP port 443, a voice call uses UDP.

Layer 3, Network: gives logical (IP) addresses and chooses the best path across networks. Routers work here. Example: ping 8.8.8.8 uses ICMP at this layer.

Layer 2, Data Link: moves frames between devices on the same network using MAC addresses. It has two sublayers, LLC and MAC, and uses a frame check sequence (FCS) to detect errors. Switches work here. Example: your laptop to the Wi-Fi router.

Layer 1, Physical: the real world. It turns bits into electrical, light or radio signals. Example: UTP cable, fibre, Wi-Fi radio, hub, repeater, NIC.
