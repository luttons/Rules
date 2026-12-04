# Rules

个人 Loon（iOS）规则仓库。配置文件与规则列表都在这里托管，Loon 里用 URL 导入。

## 在用的配置（不在这个仓库里）

手机上实际在用的「Loon 自用」配置**不在**这个仓库里：它含有机场订阅链接和 MITM 证书私钥，不能公开。

它的公开底版是下面的 `Loon-from-nodnsleak.conf`，在 Loon 里导入底版后自行添加订阅、安装证书即可。节点选择组已确认能显示节点（2026-12-04）。

## 配置文件

| 文件 | 作用 |
|---|---|
| `Loon-from-nodnsleak.conf` | **在用配置的公开底版。**由 [nodnsleak.ini](https://raw.githubusercontent.com/bulianglin/demo/main/nodnsleak.ini)（防 DNS 泄露）转换而来：9 条 ACL4SSR 远程规则、2 条内联域名、`GEOIP,CN`、FINAL，DNS 防泄露设置（国内 DNS 在前、`hijack-dns = *:53`、real-ip）。只有一个策略组「节点选择」（`select,可用节点,DIRECT`，用 `[Remote Filter]` 匹配全部节点，不写订阅名——直接写订阅名匹配不到节点，2026-11-28 已修）。导入地址：`https://raw.githubusercontent.com/luttons/Rules/main/Loon-from-nodnsleak.conf` |

## 规则列表（Loon「远程规则」用）

这些 `.list` 都是 Loon / Surge 列表格式（`TYPE,pattern[,no-resolve]`），在 Loon 里按「配置 → 远程规则 → + → 粘贴 URL → 选策略」添加。

### nodnsleak 合并规则（与在用配置配套）

| 文件 | 作用 |
|---|---|
| `Nodnsleak-all-proxy.list`（20 条） | nodnsleak.ini 的全部走代理规则合并 |
| `Nodnsleak-all-direct.list`（8,346 条，含 `GEOIP,CN`） | nodnsleak.ini 的全部走直连规则合并 |
| `Nodnsleak-all-reject.list`（1,595 条） | nodnsleak.ini 的全部拦截规则合并 |

共 9,961 条，按 ini 原顺序去重。加这 3 条就不要再加 `Loon-from-nodnsleak.conf` 自带的 9 条 ACL4SSR 远程规则（二选一）。添加顺序：**PROXY → DIRECT → REJECT**。

### Merge 合并规则

| 文件 | 作用 |
|---|---|
| `Merge-all-direct.list`（122,483 条） | Merge.yaml 的全部走直连规则合并 |
| `Merge-all-proxy.list`（29,299 条） | Merge.yaml 的全部走代理规则合并 |
| `Merge-all-reject-1.list` ~ `Merge-all-reject-4.list`（共 205,906 条） | Merge.yaml 的全部拦截规则合并，单文件 7.2 MB 太大拆成 4 段，4 段都要加 |

共 357,688 条，按 yaml 原顺序去重。添加顺序：**REJECT → PROXY → DIRECT**。与 nodnsleak 那套规则重合度很高，两套按需选一套加，不要重复加。

### Merge 尾部规则

| 文件 | 作用 |
|---|---|
| `Merge-tail-direct.list`（8,318 条） | Merge.yaml 尾部 10,019 条内联规则中走直连的部分（去重后） |
| `Merge-tail-proxy.list`（24 条） | 同上，走代理的部分，含 5 条自定义规则（googleapis.cn 等） |
| `Merge-tail-reject.list`（1,605 条） | 同上，拦截的部分 |

尾部规则三文件合计 9,947 条，是 `Loon-from-Merge.conf` 原来引用的远程规则，现作为独立文件保留。

## 其他文件

| 文件 | 作用 |
|---|---|
| `分流脚本.js` | Clash Verge 全局覆写脚本原文（Windows 端 Clash Verge 用），不是 Loon 配置。Loon 版转换已弃用，见下。 |

## 已删除的文件（2026-12-04）

- `Loon.conf`：Clash Verge 全局覆写 JS 脚本转的完整 Loon 配置（204 行），已弃用，改走远程规则方案。
- `Loon-from-Merge.conf`：Merge.yaml 转的完整 Loon 配置（154 行），整份导入会替换自带配置，已弃用，改走远程规则方案。

如需找回，git 历史里有。

## 注意

- 合并的 `.list` 文件都是 **2026-11-28 的快照**，源站（Loyalsoldier、ACL4SSR、blackmatrix7 等）之后的新规则不会自动进来；要刷新找 Muse 重新合并。
- `blackmatrix7/ios_rule_script` 已于 2026-11-28 被作者归档（只读），不再更新。
