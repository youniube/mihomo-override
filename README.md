# mihomo-override

基于 powerfullz `override-rules` 2.5.5 的 Sparkle/Mihomo 覆写脚本，并增加可长期维护的自定义分流规则列表。

## Sparkle 远程覆写地址

推荐使用 GitHub Raw，仓库更新后刷新较快：

```text
https://raw.githubusercontent.com/youniube/mihomo-override/main/convert.min.js
```

备用 jsDelivr 地址（可能存在 CDN 缓存延迟）：

```text
https://cdn.jsdelivr.net/gh/youniube/mihomo-override@main/convert.min.js
```

## 添加自定义分流

只修改 `convert.min.js` 顶部的 `CUSTOM_RULES`：

```javascript
const CUSTOM_RULES = [
  "DOMAIN-SUFFIX,pc528.net,DIRECT",
  "DOMAIN-SUFFIX,example.com,DIRECT",
  "DOMAIN-SUFFIX,google.com,选择代理",
];
```

规则从上到下匹配，越具体的规则越靠前。修改后应运行：

```powershell
node --check .\convert.min.js
```

## 上游

- 项目：https://github.com/powerfullz/override-rules
- 基础版本：2.5.5

