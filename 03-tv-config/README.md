# 03 · 影视 TV 配置

三个文件，**用途完全不同，互不合并、互不引用**，按客户端类型各选其一。

| 文件 | 什么时候用 | 结构 |
|---|---|---|
| `tvbox-all-in-one.json` | 只有一条订阅位 / 客户端不支持多仓 / 想开箱即用 | 单仓全量聚合（726+ 源），含 spider |
| `tvbox-multi.json` | 影视仓 / FongMi 等支持多仓的客户端，想自己挑仓 | 多仓入口，11 个子仓 |
| `tvbox-cms-only.json` | 老版 TVBox 报「缓存加载jar失败」/ 不认 dex / 只要最简保底 | 纯 CMS 36 源，无 spider |

> **别直连 `tv.soulchild.cn`**：该站是 GitHub Pages + Cloudflare，国内访问极慢且会中途断流。实测 `单仓聚合.json`（252 KB）下载 90 秒只拿到 78 KB 就断开，客户端拿到的是半截 JSON，必然报「解析失败」。本目录的文件都是从该站拉全后转存到本仓库的，走 `gh-proxy.com` 才是稳定入口。

---

## 1. `tvbox-all-in-one.json` — 网络接口汇总

**给谁用**：TVBox / 影视仓 等安卓播放器
**内容**：同步 `https://tv.soulchild.cn/output/单仓聚合.json`（11 个公开源自动聚合），含 spider、直播、解析、嗅探规则、广告过滤、DoH

| 项 | 值 |
|---|---|
| 源数 | 727（type 3: 642 / type 1: 83 / type 0: 1 / type 4: 1） |
| spider | `img2.gelonghui.com/.../3f9b9-....png`（jar 伪装成 png，内含 `classes.dex`，带 md5 校验） |
| 直播 | 25 个 |
| 解析 | 94 个（已剔除 5 个 url 为 `Demo`/`Web` 的占位项） |
| 规则 | 65 条嗅探 / 17 条 proxy / 5 条 hosts / 16 个 DoH / 74 个 flags / 3 条广告过滤 |
| 大小 | 252 KB |

**订阅地址**
```
https://gh-proxy.com/https://raw.githubusercontent.com/SuperMa-AI/Mtools/main/03-tv-config/tvbox-all-in-one.json
```

**注意**：spider 内含 `classes.dex`（无 `.class`），客户端必须支持 dex。老版 TVBox 会报「缓存加载jar失败」，此时换 FongMi 影视仓 或 takagen99/Box 新版，并清**应用数据**（不是清缓存）。642 个 type 3 源依赖 spider，加载失败则只剩 83 个 type 1 源可用。

**维护方式**：本文件不再手工合并多仓，直接同步上面那个单仓聚合地址；源站更新后重新拉一次覆盖即可。

---

## 1b. `tvbox-multi.json` — 多仓订阅

**给谁用**：支持「多仓」的客户端（影视仓 / FongMi 等）
**内容**：11 个子仓的入口文件。每个子配置已转存到本仓库 `multi/<id>.json`，入口指向 `gh-proxy.com` 镜像

| 子仓 | 文件 | 条数 | 数据来源 |
|---|---|---|---|
| 肥猫 | `multi/feimao.json` | 40 | 原始源 |
| 饭太硬 | `multi/fantaiying.json` | 49 | 原始源（JPEG 伪装 base64 已解码） |
| 王二小 | `multi/wangerxiao.json` | 97 | 原始源（12-19 更新） |
| 老刘备 | `multi/laoliubei.json` | 234 | 原始源（spider 相对路径已改绝对） |
| 小马 | `multi/xiaoma.json` | 62 | 原始源 |
| 讴歌 | `multi/ouge.json` | 12 | 站点 12-08 缓存（原站 403） |
| 4K小盒子 | `multi/4k.json` | 53 | 原始源（spider 403 未修） |
| 小盒子单仓 | `multi/xiaohezi.json` | 54 | 原始源 |
| 拾光多仓 | `multi/shiguang.json` | 54 | 站点 12-08 缓存（原站超时） |
| 挺好分享多仓 | `multi/tinghao.json` | 32 | 原始源 |
| 刺桐娱乐 | `multi/citong.json` | 127 | 原始源 |

**订阅地址**
```
https://gh-proxy.com/https://raw.githubusercontent.com/SuperMa-AI/Mtools/main/03-tv-config/tvbox-multi.json
```

**注意**：这是「仓库列表」不是「配置」——导入后客户端会先让你选一个仓库，选中才加载具体源。如果你的客户端不认 `{"urls":[...]}` 这种结构，就只用 `tvbox-all-in-one.json`。

**维护方式**：上游 `SoulChildTc/tvbox-ysc-config` 自 2026-12-08 起停止自动更新，所以改为按 `tv.soulchild.cn/config/sources.json` 的 11 个源直接抓原始地址。在工作区执行 `python3 build_tvbox_multi.py --push` 即可重新刷新并上传（脚本处理 BOM / 注释 / JPEG 伪装 / 截断括号，spider 相对路径转绝对；原站抓不到时回退到站点 12-08 缓存）。

---

## 2. `tvbox-cms-only.json` — VOD 资源汇总

**给谁用**：TVBox / 影视仓 等安卓播放器（**保底方案**）
**内容**：36 个纯苹果 CMS 采集源（`api.php/provide/vod`）

| 项 | 值 |
|---|---|
| 源数 | 36，全部 `type: 1` |
| spider | **无** |
| 直播 / 规则 | 无 |
| 大小 | 7.8 KB |

**订阅地址**
```
https://gh-proxy.com/https://raw.githubusercontent.com/SuperMa-AI/Mtools/main/03-tv-config/tvbox-cms-only.json
```

**注意**：不依赖任何 jar，任何版本的 TVBox 都能跑。源少但稳定，适合作为 `tvbox-all-in-one.json` 加载失败时的备选。

**与 all-in-one 的区别**：只含 CMS 采集接口，没有 csp 类源、没有 spider，所以不会触发 jar 加载问题。

---

## 3. `KVideo-vod.js` — KVideo 订阅专用

**给谁用**：KVideo（JS 格式源列表）
**内容**：JS 数组格式的 CMS 源清单（`id` / `name` / `baseUrl` / `group`）

**订阅地址**
```
https://gh-proxy.com/https://raw.githubusercontent.com/SuperMa-AI/Mtools/main/03-tv-config/KVideo-vod.js
```

**注意**：这是 **JS 格式**，不是 JSON 配置，**不能给 TVBox 用**。KVideo 里走「设置 → 订阅管理」导入。

---

## 其它文件

| 文件 | 说明 |
|---|---|
| `tvbox.txt` | 早期文本订阅清单（2026-11-30），历史留存 |
| `music.txt` | 洛雪音乐音源 19 个 |
| `OKvideoMac.txt` | 影视资源站精简配置，Mac 端使用 |

---

## 选哪个

| 你的情况 | 用这个 |
|---|---|
| TVBox / 影视仓（支持 dex，只想一条链接开箱即用） | `tvbox-all-in-one.json` |
| 影视仓 / FongMi（支持多仓，想切 11 个仓挑源） | `tvbox-multi.json` |
| TVBox 老版本（不认 dex / 报 jar 加载失败） | `tvbox-cms-only.json` |
| KVideo | `KVideo-vod.js` |

> 订阅地址统一走 `gh-proxy.com` 加速。raw.githubusercontent.com 在国内常被墙，直连会超时。
