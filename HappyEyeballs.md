Decision making when forwarding request:

|target|proxyDns|DNS|decision|comment|
|:----:|:------:|---|-----|-|
| ipv4 |        |   | ipv4||
| ipv4 |  true  |   | ip as host name| |
| ipv6 |        |   |ipv6 | |
| ipv6 | true   |   |ip as host name| ||
|domain|  null  |   | as dns    ||
|domain|  true  |   | as dns    ||
|domain|  false |   | as IPv6 then as IPv4    ||

