Let's cover each of the algorithms and the purpose of each. The RFC specifies ones that it considers REQUIRED and others that it considers RECOMMENDED and OPTIONAL.  At the end of the day, you need to just make sure to implement at least one of each type that your client uses.  Let's start with the Key Exchange.

####Key Exchange####
This is covered in various places in the RFC, but let's start at the [6.5. Key Exchange Methods](https://tools.ietf.org/html/rfc4253#section-6.5).  Here, it clearly states that diffie-hellman-group1-sha1 and diffie-hellman-group14-sha1 are both required.  However, I was confused when I looked at the supported OpenSSH key exchange (KEX) algorithms as it has:
<pre>
curve25519-sha256@libssh.org
ecdh-sha2-nistp256
ecdh-sha2-nistp384
ecdh-sha2-nistp521
diffie-hellman-group-exchange-sha256
diffie-hellman-group-exchange-sha1
diffie-hellman-group14-sha1
ext-info-c
</pre>

It does support diffie-hellman-group14-sha1, but the other one seems to be misnamed.  It is missing the "1" after the group.  For my sample server I decided to ONLY implement diffie-hellman-group14-sha1.  Once your server is running, you can easily add new algorithms.

The purpose of the KEX is to decide on a mechanism that will allow the client and server to politely exchange private keys.  The diffie-hellman exchange is described in [8. Diffie-Hellman Key Exchange](https://tools.ietf.org/html/rfc4253#section-8).  It is basically a mechanism for generating a set of hashes based on well known values.  We will cover this in detail when we implement our KEX algorithm.  However, once the KEX is done, then both sides will send one more packet (SSH_MSG_NEWKEYS) before switching to the selected algorithm sets.

Finally, at any time, either side may choose to trigger another KEX.  The RFC recommends doing this after 24 hours of connectivity or after 1GB of transferred data.

####Host Key Algorithms####
I found this to be confusing, but mostly because it wasn't really explained in the RFC.  The host key algorithm is referred to as [6.6. Public Key Algorithms](https://tools.ietf.org/html/rfc4253#section-6.6).  The RFC requires ssh-dss and recommends ssh-rsa.

OpenSSH supports:
<pre>
ssh-rsa-cert-v01@openssh.com
rsa-sha2-512
rsa-sha2-256
ssh-rsa
ecdsa-sha2-nistp256-cert-v01@openssh.com
ecdsa-sha2-nistp384-cert-v01@openssh.com
ecdsa-sha2-nistp521-cert-v01@openssh.com
ssh-ed25519-cert-v01@openssh.com
ecdsa-sha2-nistp256
ecdsa-sha2-nistp384
ecdsa-sha2-nistp521
ssh-ed25519
</pre>

Ironically, it doesn't support the ssh-dss, so it doesn't support the "required" choice.  In our case, we'll add ssh-rsa support.  As stated before, we'll be able to add more choices later if we want.

The purpose of the host (public) key algorithm is to allow the server to provide public key data to the client. The client can use this data to confirm the server is who they claim to be.  When you connect with OpenSSH, it will ask you to confirm that you recognize the server's hash.  The RFC expresses that it would like to see a centralized server that allows you to look up servers by hash so you can safely identify the server is who they claim to be, but I haven't seen any real implementation of this.

Finally, the host key is also used to generating part of the exchange hash.  We'll cover this in more detail when we implement our ssh-rsa provider.

####test####