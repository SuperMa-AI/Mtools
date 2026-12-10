# 01 · 联通优选 IP

- `IP_best.txt` — 沈阳联通实测 Cloudflare 优选 IP 主清单（人工指定保留/新增，延迟与带宽为本地实测值）
- `联通优选.txt` — **4 源**汇总的节点池，全量去重保留
- `hk优选.txt` — 天诚优选 1/2 代 HK/JP 4 源汇总池

以后新增的历史快照、地区分类清单放这里。订阅类文件请固定路径，不要移动。

## 联通优选.txt 的 4 个来源

| # | 来源 | 格式 | 标记 |
|---|---|---|---|
| 1 | `yuanxiawan/cfipv4db` → `cfip.txt` | `IP#地区`，无端口，统一补 `:443` | `-cfipv4db` |
| 2 | `nyoungo/bestIp` → `best_ips.txt` | `IP:端口#地区` | `-bestIp` |
| 3 | `LancelotRar/best-cf-ips` → `best-cf-ip-scanned-top20.txt` | `IP:端口#地区` | `-bestcf` |
| 4 | `love-ztm/cfip` → `ufull_ips.txt` | `IP:端口#地区 [延迟]` | `-cfip` |

去重规则：按 `ip:port` 去重，先到先得。

> **不要按源站延迟过滤。** 源站标注的延迟是它测速机所在地（如四川）的结果，跟本机所在地无关，本地实测经常完全相反。全量保留，由本地自行测速筛选。
> 生成脚本：工作区 `build_liantong.py`（`--dry-run` 只生成不上传，`--lat-max N` 可临时按延迟过滤）。
