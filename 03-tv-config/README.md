# 03 · 影视 TV 配置

三个文件，**用途完全不同，互不合并、互不引用**，按客户端类型各选其一。

> **别直连 `tv.soulchild.cn`**：该站是 GitHub Pages + Cloudflare，国内访问极慢且会中途断流。实测 `单仓聚合.json`（252 KB）下载 90 秒只拿到 78 KB 就断开，客户端拿到的是半截 JSON，必然报「解析失败」。本目录的文件都是从该站拉全后转存到本仓库的，走 `gh-proxy.com` 才是稳定入口。

---

## 1. `tvbox-all.json` — 网络接口汇总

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
https://gh-proxy.com/https://raw.githubusercontent.com/SuperMa-AI/Mtools/main/03-tv-config/tvbox-all.json
```

**注意**：spider 内含 `classes.dex`（无 `.class`），客户端必须支持 dex。老版 TVBox 会报「缓存加载jar失败」，此时换 FongMi 影视仓 或 takagen99/Box 新版，并清**应用数据**（不是清缓存）。642 个 type 3 源依赖 spider，加载失败则只剩 83 个 type 1 源可用。

**维护方式**：本文件不再手工合并多仓，直接同步上面那个单仓聚合地址；源站更新后重新拉一次覆盖即可。

---

## 1b. `tvbox-multi.json` — 多仓订阅

**给谁用**：支持「多仓」的客户端（影视仓 / FongMi 等）
**内容**：11 个子仓的入口文件（肥猫、饭太硬、王二小、老刘备、小马、讴歌、4K小盒子、小盒子单仓、拾光、挺好分享、刺桐娱乐），子仓地址已走 `gh-proxy.org` 加速

**订阅地址**
```
https://gh-proxy.com/https://raw.githubusercontent.com/SuperMa-AI/Mtools/main/03-tv-config/tvbox-multi.json
```

**注意**：这是「仓库列表」不是「配置」——导入后客户端会先让你选一个仓库，选中才加载具体源。如果你的客户端不认 `{"urls":[...]}` 这种结构，就只用 `tvbox-all.json`。

---

## 2. `tvbox-cms.json` — VOD 资源汇总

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
https://gh-proxy.com/https://raw.githubusercontent.com/SuperMa-AI/Mtools/main/03-tv-config/tvbox-cms.json
```

**注意**：不依赖任何 jar，任何版本的 TVBox 都能跑。源少但稳定，适合作为 `tvbox-all.json` 加载失败时的备选。

**与 all 的区别**：只含 CMS 采集接口，没有 csp 类源、没有 spider，所以不会触发 jar 加载问题。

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

| 你的客户端 | 用这个 |
|---|---|
| TVBox / 影视仓（支持 dex） | `tvbox-all.json` |
| TVBox 老版本（不认 dex） | `tvbox-cms.json` |
| KVideo | `KVideo-vod.js` |

> 订阅地址统一走 `gh-proxy.com` 加速。raw.githubusercontent.com 在国内常被墙，直连会超时。
