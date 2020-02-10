Initial .Net ChaCha20 Codebase is from the first .Net implementation by Scott Bennett. This code significantly reworked to support streams and partial block. Also ChaChaStream is implemented on top of it to support simple wrapping of a network stream.

```cs
using River.ChaCha;

var stream = new ChaCha20Stream(networkStream, "p@$$word");
var data = Encoding.UTF8.GetBytes("Test Data");
stream.Write(data, 0, data.Length);
var c = stream.Read(buf, 0, buf.Length);
```

If you want to work manually with the cryptor:

```cs
using River.ChaCha;

new ChaCha20("p@$$word", 8); // create a cryptor for 8-byte chacha20
new ChaCha20("p@$$word", 12); // create a cryptor for 12-byte chacha20-ietf
```

you can pass a key instead of password:

```cs
byte[] key = GetKey();
new ChaCha20(key, 8);
```

you can pass a custom nonce (e.g. retrieved from 3rd party):

```cs
byte[] key = GetKey();
byte[] nonce = GetNonce();
new ChaCha20(key, nonce);
```

you can use Key Deviation function manually:

```cs
byte[] key = ChaCha20.Kdf("p@$$word");
```