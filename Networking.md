<img width="1139" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/185401bf-849a-4103-a5be-81bef688f97e">

## Network Architecture

Version 2 and later of the network architecture identifies devices using their unique computer ID's rather than the channel they are configured to use. This allows using only 5 channels for the whole system, which are common across all the configured devices. The default channels are shown in the diagram above and the table below. On multiplayer servers, it is highly encouraged (and necessary if there is more than one system) to not use the default channels, as having two systems on the same network will cause undesirable behavior, such as devices linking to the wrong system.

| Name | Default Channel | Purpose |
| --- | --- | --- |
| `SVR_CHANNEL` | `16240` | Channel for all devices to send messages to the supervisor |
| `PLC_CHANNEL` | `16241` | Channel for messages from the supervisor to the reactor PLCs |
| `RTU_CHANNEL` | `16242` | Channel for messages from the supervisor to the RTU gateways |
| `CRD_CHANNEL` | `16243` | Channel for messages from the supervisor to the coordinator |
| `PKT_CHANNEL` | `16244` | Channel for messages from the supervisor/coordinator to pocket computers |

### HMAC Message Authentication

> [!CAUTION]
> Please ***DO NOT USE A PASSWORD THAT YOU ACTUALLY USE FOR ANYTHING ELSE!*** Facility authentication keys are not securely stored, so anyone with access to the server's file system or the computer can view them.

Message authentication is a user-configurable feature for wireless connections in this system that's enabled if an authentication key is provided. Note, computing hashes and serializing the messages takes some additional processing time, though it appears to be worst case in the 10s of milliseconds. Coordinator status packets are the largest, so those take the longest, giving those 10-20ms hash/verify times.

This is authentication, not encryption. Data is still sent in plain text, but it has a message authentication key sent with it that is used to verify that the message contents were not modified and packets are from a trusted device part of the same system.

From Wikipedia: https://en.wikipedia.org/wiki/HMAC

> In [cryptography](https://en.wikipedia.org/wiki/Cryptography), an HMAC (sometimes expanded as either keyed-hash message authentication code or hash-based message authentication code) is a specific type of [message authentication code](https://en.wikipedia.org/wiki/Message_authentication_code) (MAC) involving a [cryptographic hash function](https://en.wikipedia.org/wiki/Cryptographic_hash_function) and a secret cryptographic key. As with any MAC, it may be used to simultaneously verify both the data integrity and authenticity of a message.<br>
HMAC can provide authentication using a [shared secret](https://en.wikipedia.org/wiki/Shared_secret) instead of using [digital signatures](https://en.wikipedia.org/wiki/Digital_signature) with [asymmetric cryptography](https://en.wikipedia.org/wiki/Public-key_cryptography). It trades off the need for a complex [public key infrastructure](https://en.wikipedia.org/wiki/Public_key_infrastructure) by delegating the key exchange to the communicating parties, who are responsible for establishing and using a trusted channel to agree on the key prior to communication.

In this case, this prevents message forgery, which then prevents false status information, unauthorized commands, etc.

### Wired and Wireless Networking

The system supports both wireless and wired communications modems. These can be used individually or in tandem to provide redundancy, which is ideal for wired networks due to the chance of wires being broken.

A link discovery protocol is used on each communications modem to detect the presence of the Supervisor. This supports failing over between different interfaces, as broken network cables or modems on the Supervisor could be detected. Link establish requests are only sent to the Supervisor if the link is detected as up.