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