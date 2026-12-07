# Compact China domain rules for Mihomo

`cn.mrs` contains 3,530 patterns for mobile clients. `cn.txt` is the editable source for the binary. The source list is by blackmatrix7 and is distributed under the included GNU GPL v2 license. [Upstream China domain list](https://github.com/blackmatrix7/ios_rule_script/blob/master/rule/Clash/China/China_Domain.yaml)

The source snapshot was filtered to domains covered by the full MetaCubeX CN provider. For a suffix pattern, its base hostname or a parent must appear as a suffix in the full provider. For an exact pattern, its hostname must match a suffix in the full provider. This keeps the compiled list within the original direct coverage. [Full CN provider](https://github.com/MetaCubeX/meta-rules-dat/blob/meta/geo/geosite/cn.mrs)

The upstream source blob was `91b21380f3a49296f4b6ce4df2b4828380023a75`. The full CN provider snapshot had SHA-256 `0b8c7c4d9773471991dd65737fdb16f3bf1baf2512c8b764d4c235318f01b7c6`.

Build the binary from this directory with Mihomo.

```sh
mihomo convert-ruleset domain text cn.txt cn.mrs
```
