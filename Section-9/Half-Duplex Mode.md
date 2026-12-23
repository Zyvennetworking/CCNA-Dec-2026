**Half-duplex**
In half-duplex mode, Sender can send the data and also receive the data one sequentially. It is a bidirectional communication but limited to only one at a time. An example of this is the Walkie-Talkie, in which information is sent one at a time but in bi-directions.

Half-duplex mode is a balance between simplex and full-duplex modes, providing dual communication but with some compromises in speed and performance.

**Advantages of Half-Duplex Mode**
1. Efficient Use of Channel: Half-duplex allows for bidirectional communication over a single channel, making it effective for scenarios where parallel transmission isn't required.

2. Cost-Effective: It requires less complicated and less costly hardware than full-duplex systems, as only one device conveys at a time.

3. Simplified Collision Handling: Since only one device can transmit at a time, crashes are reduced, reducing the need for complicated collision detection and management protocols.

4. Suitable for Periodic Communication: Optimal for situations where communication doesn't need to happen concurrently in both directions, such as walkie-talkies or specific network protocols.

**Disadvantages of Half-Duplex Mode**

1. Slower Data Transmission: Since data can only run in one direction at a time, communication is naturally delayed compared to full-duplex systems where data can be delivered and received simultaneously.

2. Increased Latency: The need to exchange between sending and receiving modes introduces delay, which can affect performance in congestion applications.

3. Not Ideal for High-Traffic Networks: In networks with congestion or applications requiring constant communication, half-duplex mode can become a restriction.

4. Inefficient for Complex Communications: For tasks that require frequent two way communication, half-duplex can be less effective as it forces devices to wait their turn, which can lead to pauses..

