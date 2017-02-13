Alright, now we need to implement the sha-rsa host key algorithm.  First, let's create a folder called HostKeyAlrorithms and create an interface in that folder called IHostKeyAlgorithm.
<pre>
    public interface IHostKeyAlgorithm  : IAlgorithm
    {
        void ImportKey(string keyXml);
        byte[] CreateKeyAndCertificatesData();
        byte[] CreateSignatureData(byte[] hash);
    }
</pre>

This interface also inherits from IAlgorithm, forcing it to have a name property.  The ImportKey algorithm is used to load the host key.  This is the key that uniquely identifies the server, so normally, you would want to keep this key secure.  We will use our configuration to store this value, and your server would want to make sure the key is secret. Let's edit the sshserver.json and add the ssh-rsa key:
<pre>
{
    "Logging": {
        "IncludeScopes": true,
        "LogLevel": {
            "Default": "Debug",
            "System": "Information",
            "Microsoft": "Information"
        }
    },
    "port": 22,
    "keys": {
        "ssh-rsa": "<RSAKeyValue><Modulus>xXKzcIH/rzcfv2D7VcvLdxR5S5iw2TTsP65Aa82S4+9ZIqLPTNtuzr76Mz6Cx0yDOhawHlIujtalqaaQzaUvkudCtMcVMnj37OcCYz7XDAYejalCxf/vtJo7U4mnYdCM+nAOQKNIDKLGbLtGuEAGwdi560DOJY2plhnBf1oOI+k=</Modulus><Exponent>AQAB</Exponent><P>37kMr9YiU4cSqHqTJSjBJ/szG2O4n5xSIlPy4MZ4aAN5NALHxfsN0dq1y8NL6GTLMI5qoykvp4Bjrm2ZgU1cDQ==</P><Q>4e84rF+UsFBfQEKJc2pbACWWJjttNW0hccdQZzA3IUxRmd/Z4yEMr1L70TP0XV7dw1RDs1JyU7xnXBIbGy5ETQ==</Q><DP>vP0TbI6VnL3j0xMIrkFJOj8Ho0GQOrTQ5VLJP3wpRqR4hKk8nVBBEl+RZznpK73Jr5D/ICmwqezZSAYpwILbGQ==</DP><DQ>bHdzZtWwRYEgaXJIGL+7lnN1BT/MazTMNJpykEeGgBbqqgvcx/zq4RTezg26SEUuBANlSSbQukCeAoayurbYlQ==</DQ><InverseQ>Irq9vR7CXIVR+r09caYIxIY8BOig+HShN1bXvATERJcjTW2jUgJrUttDGNEx70/hBd7m1NWCZz5YO3RH9Bdf5w==</InverseQ><D>AqxsufxFcW9TDCAmQK4mwVdsoQjRp2jfcULmkM8fl9u40dtxTr6Csv5dz7qfKLWxHTGlDUDabCK2t/DCcZZoA3rsqwLADe4ZerDdg6xiq4MBzNprM8Y0IfNESEdFB9T0T73ONQCsMalUzEvUknC4Ed4Fya34LUHntgQtEhXpDJE=</D></RSAKeyValue>"
    }
}
</pre>

Now, add a new class to the HostKeyAlgorithms folder called SSHRSA and implement the IHostKeyAlgorithm interface.
<pre>
    public class SSHRSA : IHostKeyAlgorithm
    {
        public string Name
        {
            get
            {
                throw new NotImplementedException();
            }
        }

        public byte[] CreateKeyAndCertificatesData()
        {
            throw new NotImplementedException();
        }

        public byte[] CreateSignatureData(byte[] hash)
        {
            throw new NotImplementedException();
        }

        public void ImportKey(string keyXml)
        {
            throw new NotImplementedException();
        }
    }
</pre>

