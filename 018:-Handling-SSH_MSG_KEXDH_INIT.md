The first order of business is to call out an omission in the RFCs.  They were later added in errata, but the original documents have not been updated.  Two extra packet types are defined for KEX. We need to update the PacketType enum to include these:
<pre>
        SSH_MSG_KEXDH_INIT = 30,
        SSH_MSG_KEXDH_REPLY = 31,
</pre>

Now we can create a KexDHInit class in the Packets folder and inherit from Packet.  A simple implementation is:
<pre>
    public class KexDHInit : Packet
    {
        public override PacketType PacketType
        {
            get
            {
                return PacketType.SSH_MSG_KEXDH_INIT;
            }
        }

        public byte[] ClientValue { get; private set; }

        protected override void InternalGetBytes(ByteWriter writer)
        {
            // Server never sends this
            throw new InvalidOperationException("SSH Server should never send a SSH_MSG_KEXDH_INIT message");
        }

        protected override void Load(ByteReader reader)
        {
            // First, the client sends the following:
            //  byte SSH_MSG_KEXDH_INIT (handled by base class)
            //  mpint e
            ClientValue = reader.GetMPInt();
        }
    }
</pre>

This packet only contains a *mpint* type.  We haven't really discussed this type, but details can be seen at [5.  Data Type Representations Used in the SSH Protocols](https://tools.ietf.org/html/rfc4251#section-5).  Ultimately, an *mpint* is a *uint32* with the length, and they a simple set of bytes of that length.  Later we can plan to interpret them as a BigInteger in C#.  The only catch, if the first byte is 0, we skip that byte.

Now that we have a packet, we can add a packet handler to the Client class:
<pre>
private void HandleSpecificPacket(KexDHInit packet)
        {
            m_Logger.LogDebug("Received KexDHInit");
            // TDOO: Implement Key Exchange!
        }
</pre>