Before we can continue, we need to realize that the KEX process will result in an exchange context. This context is all of the selected algorithms and their keys configured.  Then, when we receive the new keys message, we can switch from the old context to the new one.  Then, any packet sent or received will use the new context.  So, let's create an ExchangeContext class at the root of the project:
<pre>
    public class ExchangeContext
    {
        public IKexAlgorithm KexAlgorithm { get; set; } = null;
        public IHostKeyAlgorithm HostKeyAlgorithm { get; set; } = null;
        public ICipher CipherClientToServer { get; set; } = new NoCipher();
        public ICipher CipherServerToClient { get; set; } = new NoCipher();
        public IMACAlgorithm MACAlgorithmClientToServer { get; set; } = null;
        public IMACAlgorithm MACAlgorithmServerToClient { get; set; } = null;
        public ICompression CompressionClientToServer { get; set; } = new NoCompression();
        public ICompression CompressionServerToClient { get; set; } = new NoCompression();
    }
</pre>

We default the ciphers to NoCipher and the compressions to NoCompression. Now we can add our active and pending exchange contexts to the Client class:
<pre>
    public class Client
    {
        ...
        private ExchangeContext m_ActiveExchangeContext = new ExchangeContext();
        private ExchangeContext m_PendingExchangeContext = new ExchangeContext();
        ...
    }
</pre>

The active is the one we use for sending and receiving. The pending is the one we are currently building via the KEX.