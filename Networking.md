<img width="1103" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/987763e5-f62e-4d93-ad9c-325ca4880fbf">

## Network Architecture

Version 2 of the network architecture identifies devices using their unique computer ID's rather than the channel they are configured to use. This allows using only 5 channels for the whole system, which are common across all the configured devices. The default channels are shown in the diagram above. On multiplayer servers, it is highly encouraged (and necessary if there is more than one system) to not use the default channels, as having two systems on the same network will cause undesirable behavior, such as devices linking to the wrong system.

### HMAC Message Authentication

Message authentication is a user-configurable feature that's enabled if an authentication key is provided. Please *DO NOT USE A PASSWORD THAT YOU ACTUALLY USE FOR ANYTHING ELSE!* Do note that facility authentication keys are not securely stored, so anyone with access to the server's file system or the computer can view them. Note, computing hashes and serializing the messages takes some additional processing time, though it appears to be worst case in the 10s of milliseconds. Coordinator status packets are the largest, so those take the longest, giving those 10-20ms hash/verify times.

From Wikipedia: https://en.wikipedia.org/wiki/HMAC

> In [cryptography](https://en.wikipedia.org/wiki/Cryptography), an HMAC (sometimes expanded as either keyed-hash message authentication code or hash-based message authentication code) is a specific type of [message authentication code](https://en.wikipedia.org/wiki/Message_authentication_code) (MAC) involving a [cryptographic hash function](https://en.wikipedia.org/wiki/Cryptographic_hash_function) and a secret cryptographic key. As with any MAC, it may be used to simultaneously verify both the data integrity and authenticity of a message.<br>
HMAC can provide authentication using a [shared secret](https://en.wikipedia.org/wiki/Shared_secret) instead of using [digital signatures](https://en.wikipedia.org/wiki/Digital_signature) with [asymmetric cryptography](https://en.wikipedia.org/wiki/Public-key_cryptography). It trades off the need for a complex [public key infrastructure](https://en.wikipedia.org/wiki/Public_key_infrastructure) by delegating the key exchange to the communicating parties, who are responsible for establishing and using a trusted channel to agree on the key prior to communication.

In this case, this prevents message forgery, which then prevents false status information, unauthorized commands, etc.