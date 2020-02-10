Decision making when forwarding request:

|target|proxyDns|DNS|decision|comment|
|:----:|:------:|---|-----|-|
| ipv4 |        |   | ipv4||
| ipv4 |  true  |   | as dns| |
| ipv6 |        |   |ipv6 | |
| ipv6 | true   |   |as dns| ||
|domain|  null  |   | as dns    ||
|domain|  true  |   | as dns    ||
|domain|  false |   | as IPv6 then as IPv4    ||

