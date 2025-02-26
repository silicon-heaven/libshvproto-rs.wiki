Welcome to the libshvproto-rs wiki!


## CPON-JSON
| CPON   | JSON |
| ------ | ------ |
| `<foo:bar>42`   | `["!shvM", "foo":"bar", 42]` |
| `d"2025-01-06"` | `["!shvT": "DateTime", "2025-01-06"]` |
| `<foo:bar>d"2025-01-06"` | `["!shvT", "DateTime", "!shvM", "{foo":"bar"}, "2025-01-06"]` |
| `i{}`   | `["!shvT", "IMap", {}]` |
| `i{1:2}`   | `["!shvT", "IMap", {"1":2}]` |
| `x"6162ab"`   | `["!shvT", "HexBlob", "6162ab"]` |
| `b"ab\31"`   | `["!shvT", "Blob", "ab\u0031"]` |
| `123` | `123` |
| `123u` | `123` |
| `1.25p-2` | `0.3125` |
| `1.25e-2` | `0.0125` |