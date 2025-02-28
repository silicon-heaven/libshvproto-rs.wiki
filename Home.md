Welcome to the libshvproto-rs wiki!


## CPON-JSON
| CPON   | JSON |
| ------ | ------ |
| `<"foo":"bar", 1:2>42`   | `["!shvM", {"foo": "bar", "1": 2}, 42]` |
| `<"foo":"bar", 1:2>[1,2,3]`   | `["!shvM", {"foo": "bar", "1": 2}, [1,2,3]]` |
| `d"2025-01-06"` | `["!shvT": "DateTime", "2025-01-06"]` |
| `<foo:bar>d"2025-01-06"` | `["!shvM", {"foo":"bar"}, "!shvT", "DateTime", "2025-01-06"]` |
| `i{}`   | `["!shvT", "IMap", {}]` |
| `i{1:2}`   | `["!shvT", "IMap", {"1":2}]` |
| `x"6162a1"`   | `["!shvT", "Blob", "6162a1"]` |
| `b"ab\a1"`   | `["!shvT", "Blob", "6162a1"]` |
| `123` | `123` |
| `123u` | `123` |
| `1.25p-2` | `0.3125` |
| `1.25e-2` | `0.0125` |