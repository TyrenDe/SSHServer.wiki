Okay, this is where we start to talk about the core protocol of SSH.  Looking at the [Binary Packet Protocol](https://tools.ietf.org/html/rfc4253#section-6) section of the RFC, you can see it explains what a packet looks like:
<pre>
      uint32    packet_length
      byte      padding_length
      byte[n1]  payload; n1 = packet_length - padding_length - 1
      byte[n2]  random padding; n2 = padding_length
      byte[m]   mac (Message Authentication Code - MAC); m = mac_length
</pre>
That is it! Simple, right? Not exactly, and this is where I spent most of my time when digesting the RFC.  Okay, first we need to define what the various types are. For reference, you can see the [Data Type Representations Used in the SSH Protocols](https://tools.ietf.org/html/rfc4251#section-5).
<pre>
uint32: This is a 32 bit (4 byte) unsigned integer value. However, special care must be taken to understand that this is stored in 'network byte order' or '[big endian](https://en.wikipedia.org/wiki/Endianness#Big-endian)'.  This means, the first byte is the most significant and the last byte is the least.  It is very important to note that many modern ...
</pre>
