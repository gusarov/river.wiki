I've been searching for Shadow Socks documentation for a while. Unfortunately there is no detailed spec, so, after successful intensive reverse-engineering I'll try to cover the spec here.

### Crypto Stream

Crypto stream is a first layer of data inside Shadow Socks stream. Crypto stream looks like this:

For chacha20:
```
[8 bytes nonce][encrypted data....]
```
For chacha20-ietf
```
[12 bytes nonce][encrypted data....]
```
When you are going to write chacha20 encrypted data, first you send 8 bytes of the nonce of **your** encrypter. When you are reading the stream, first you will get a 8 bytes nonce of remote encrypter to be able to decrypt this.

### Algorythm state
Symmetric algorythms have an IV (Initialization Vector) and Key (Secret Preshared Part). IV is a public while key is private.

ChaCha20 IV contains Nonce and Counter (strictly speaking nonce is a big number that includes counter, to make every transfer unique, but only counter is actually ticking, so all text about ChaCha20 separate **static** nonce from **dynamic** counter).

When you initializing algorythm, you must have same IV (Nonce, Counter) and pre-shared Key. Key usually have a fixed size, e.g. 32 bytes for ChaCha, but to have efficient key with easy sharing, passwords are usually used. To get 32 byte key out of a password, Key Derivation Function exists. Using multi-pass sliding hash function it allows to generate efficient key out of small password.
