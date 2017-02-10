First, let's create a constant in the Server class to hold our server's Protocol Version:
<pre>
    public class Server 
    { 
        public const string ProtocolVersionExchange = "SSH-2.0-SSHServer"; 
        ...
    }
</pre>

Now, let's open the Client code and add two member variables to track the state of reading this value, and the value we have read.
<pre>
    public class Client 
    {
        ...
        private bool m_HasCompletedProtocolVersionExchange = false; 
        private string m_ProtocolVersionExchange; 
        ...
    }
</pre>