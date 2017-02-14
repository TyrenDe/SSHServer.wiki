Once again, I apologize for the size of the last post.  But it was the one that pulled all the pieces together.  I didn't want to try to chop it up until it was working.  And, as usual, once you start to wire in pieces, you discover refactors and bugs that need to be dealt with.

In this section, we will try to wrap of a few last details and then I may write a few extra things later.

####Unimplemented Packet####
First, let's add the Unimplemented packet in the Packets folder and make it inherit from Packet.  This messages is covered by [11.4.  Reserved Messages](https://tools.ietf.org/html/rfc4253#section-11.4).  It is a very simple packet that just has the packet sequence number that was rejected as a **uint32**.
<pre>
    public class Unimplemented : Packet
    {
        public override PacketType PacketType
        {
            get
            {
                return PacketType.SSH_MSG_UNIMPLEMENTED;
            }
        }

        public uint RejectedPacketNumber { get; set; }

        public override void Load(ByteReader reader)
        {
            RejectedPacketNumber = reader.GetUInt32();
        }

        protected override void InternalGetBytes(ByteWriter writer)
        {
            // uint32 packet sequence number of rejected message
            writer.WriteUInt32(RejectedPacketNumber);
        }
    }
</pre>

Now we find the places in our code where our TODO comments tell us to send this message.  Notice that the RFC specifically says we are to ignore these messages. It does not tell you to disconnect the client.
<pre>
    public class Client
    {
        ...
        private void HandlePacket(Packet packet)
        {
            try
            {
                HandleSpecificPacket((dynamic)packet);
            }
            catch(RuntimeBinderException)
            {
                m_Logger.LogWarning($"Unhandled packet type: {packet.PacketType}");

                Unimplemented unimplemented = new Unimplemented()
                {
                    RejectedPacketNumber = packet.PacketSequence
                };
                Send(unimplemented);
            }
        }
        ...
        public Packet ReadPacket()
        {
            ...
            using (ByteReader packetReader = new ByteReader(payload))
            {
                PacketType type = (PacketType)packetReader.GetByte();

                if (Packet.PacketTypes.ContainsKey(type))
                {

                    Packet packet = Activator.CreateInstance(Packet.PacketTypes[type]) as Packet;
                    packet.Load(packetReader);
                    packet.PacketSequence = packetNumber;
                    return packet;
                }

                m_Logger.LogWarning($"Unimplemented packet type: {type}");

                Unimplemented unimplemented = new Unimplemented()
                {
                    RejectedPacketNumber = packetNumber
                };
                Send(unimplemented);
            }

            return null;
        }
    }
</pre>

The server now indicates the issue:
<pre>
...
warn: 127.0.0.1:15734[0]
      Unimplemented packet type: SSH_MSG_SERVICE_REQUEST
</pre>

And the OpenSSH client received it:
<pre>
...
debug3: send packet: type 5
debug3: receive packet: type 3
debug1: Received SSH2_MSG_UNIMPLEMENTED for 3
</pre>

####