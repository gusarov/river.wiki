Initial .Net ChaCha20 Codebase is from the first .Net implementation by Scott Bennett. This code significantly reworked to support streams and partial block.

```cs
using River.ChaCha;

new ChaCha20("p@$$word", 8); // create a cipher for 8-byte ChaCha20 with random Nonce and 0 counter
new ChaCha20("p@$$word", 12); // create a cipher for 12-byte ChaCha20 with random Nonce and 0 counter
```

you can pass a key instead of password:

```
byte[] key = GetKey();
new ChaCha20(key, 8);
```

you can pass a custom nonce (e.g. retrieved from 3rd party):

```
byte[] key = GetKey();
byte[] nonce = GetNonce();
new ChaCha20(key, nonce);
```
