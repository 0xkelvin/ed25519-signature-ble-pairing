# ED25519 Signature Example

In this example, we have three "parties", each of which communicates in its own thread via a Rust channel:

1. The server. This simulates an Ion Mobility server, which can be used to sign requests made to the bike.
2. The app. This is the equivalent of a program running on a user's phone. It can communicate to the Server via an encrypted, authenticated channel.
3. The bike. This runs within the bike itself, and is entirely offline.

The "bike" and "server" threads are both send/receive services where one message send always results in a received message. There is no attempt made at serialization. Additionally, there is no authentication, although that can be plugged in.

If the user attempts to pair with a bike that they are not allowed to, then the pairing will fail.

## The Source of Truth for Public Keys

Note that in the example, the bike's public key is passed to the app. This is done for the sake of simplicity, however in a real scenario the public key of the bike could be sent by the server. The public key shouldn't be broadcast by the bike, although doing so would not impact security in any way.

## Enabling deterministic keys

You can build with `--features deterministic_keys` in order to disable randomizing key material. However, this will not disable the seed that gets added to hashes.
