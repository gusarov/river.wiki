# Welcome to the river wiki!

Here I will collect all the features and supported workflows.

### Goal

* A flexible library to help you proxyfy your .Net application traffic
* Support lots of common ways and protocols, including SOCKS, HTTP Proxy, SSH, ShadowSocks, etc
* ultimate goal for now is NTLM Authentication for HTTP upstream proxy. I need this to break through corporate firewalls. The other guys (like GOST owner) declined NTLM support, so, I decided to create my own project on pure .Net.
* [Internal web server](https://github.com/gusarov/river/blob/develop/src/River.SelfService/RiverSelfService.cs) for statistics and remote administration

### Protocols
* [[SOCKS|SOCKS]]
* [[ShadowSocks|ShadowSocks]]

### Encryption
* [[ChaCha20|ChaCha20]]