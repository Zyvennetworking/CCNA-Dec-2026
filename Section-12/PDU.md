**Protocol Data Units**

What is it? A PDU is the name of the data unit at each layer. The name changes as headers are added.

---------------------------------------------------------------------------------------
**Layer	         |     **PDU name**	       |         What was added                    |
-----------------|-------------------------|-------------------------------------------|
Application      |                         |                                           |
Presentation     |        Data             |         Application data                  |
Session	         |                         |	                                       |
-----------------|-------------------------|-------------------------------------------|
Transport	     |    Segment (TCP) or     |       Port numbers, sequence, flags       |
                 |    Datagram (UDP)	   |                                           |
-----------------|-------------------------|-------------------------------------------|
Network	         |      Packet	           |         Source and destination IP         |   
-----------------|-------------------------|-------------------------------------------|
Data Link	     |       Frame	           |     MAC addresses and FCS                 |
-----------------|-------------------------|-------------------------------------------|
Physical	     |       Bits	           |         Signals on the medium             |
----------------------------------------------------------------------------------------

**Memory hook:** **D**o **S**ome **P**eople **F**ear **B**irthdays? = Data, Segment, Packet, Frame,Bits.
