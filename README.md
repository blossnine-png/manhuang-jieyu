# 蛮荒界域 · 万灵天鉴

《道渊》v5.7.1 蛮荒界域专属前端脚本与写实图片托管仓库。


## 远程 import 短链（固定版本 1.1.0）

在酒馆助手中新建脚本，内容只填下面一行并启用（须先关闭旧的同名或本地版脚本，避免重复运行）：

```js
import 'https://cdn.jsdelivr.net/gh/blossnine-png/manhuang-jieyu@1.1.0/manhuang-jieyu.js'
```

- 入口文件：`manhuang-jieyu.js`，由图片托管版主脚本同步提取（内嵌版本 `1.1.0`），加载后与导入正式 JSON 脚本等效。
- 短链已锁定标签 `1.1.0`，不会随 `main` 分支更新而变化；升级版本时请改用新标签或导入新版 JSON。
- 备用 CDN：`import 'https://testingcf.jsdelivr.net/gh/blossnine-png/manhuang-jieyu@1.1.0/manhuang-jieyu.js'`
- 该入口加载的是图片托管版：14 张图片仍经 jsDelivr 固定提交 `bb4953c9` 加载，异常时自动回退 GitHub Raw；首次加载需联网。
- 请勿使用 `raw.githubusercontent.com` 地址做 `import`：其返回的 `text/plain` MIME 会被浏览器模块加载拦截。

仓库内 `import.txt` 即上述一行短链原文，可直接复制。

## 脚本文件

- **`酒馆助手脚本-蛮荒界域-万灵天鉴.json`**（推荐日常使用）：图片托管版，体积轻巧（约 120 KB），自动经 jsDelivr CDN 加载图片并在异常时回退 GitHub Raw；界面标题保持「蛮荒界域 · 万灵天鉴」，内嵌版本 `1.1.0`。
- **`酒馆助手脚本-蛮荒界域-万灵天鉴-本地离线版.json`**：完整离线版，全部 14 张 WebP 图片均以 base64 内嵌，无网络环境亦可直接运行。
- **`蛮荒界域-万灵天鉴-本地预览.html`**：独立浏览器预览页（同步图片托管版脚本）。

## 托管图片资源（`assets/`）

| 路径 | 用途 | CDN 直链 |
| --- | --- | --- |
| `assets/scenes/zone0.webp` | 临荒边带 · 场景底图 | [打开](https://cdn.jsdelivr.net/gh/blossnine-png/manhuang-jieyu@bb4953c913e0eebe8ea14db437f8ab7d72aaf803/assets/scenes/zone0.webp) |
| `assets/scenes/zone1.webp` | 八荒圣境 · 场景底图 | [打开](https://cdn.jsdelivr.net/gh/blossnine-png/manhuang-jieyu@bb4953c913e0eebe8ea14db437f8ab7d72aaf803/assets/scenes/zone1.webp) |
| `assets/scenes/zone2.webp` | 极北寒荒 · 场景底图 | [打开](https://cdn.jsdelivr.net/gh/blossnine-png/manhuang-jieyu@bb4953c913e0eebe8ea14db437f8ab7d72aaf803/assets/scenes/zone2.webp) |
| `assets/scenes/zone3.webp` | 十患魔荒 · 场景底图 | [打开](https://cdn.jsdelivr.net/gh/blossnine-png/manhuang-jieyu@bb4953c913e0eebe8ea14db437f8ab7d72aaf803/assets/scenes/zone3.webp) |
| `assets/scenes/zone4.webp` | 莽林荒海 · 场景底图 | [打开](https://cdn.jsdelivr.net/gh/blossnine-png/manhuang-jieyu@bb4953c913e0eebe8ea14db437f8ab7d72aaf803/assets/scenes/zone4.webp) |
| `assets/scenes/zone5.webp` | 碎星古荒 · 场景底图 | [打开](https://cdn.jsdelivr.net/gh/blossnine-png/manhuang-jieyu@bb4953c913e0eebe8ea14db437f8ab7d72aaf803/assets/scenes/zone5.webp) |
| `assets/scenes/codex.webp` | 法门与取血 · 玉册底图 | [打开](https://cdn.jsdelivr.net/gh/blossnine-png/manhuang-jieyu@bb4953c913e0eebe8ea14db437f8ab7d72aaf803/assets/scenes/codex.webp) |
| `assets/scenes/other.webp` | 另择真灵 · 异血底图 | [打开](https://cdn.jsdelivr.net/gh/blossnine-png/manhuang-jieyu@bb4953c913e0eebe8ea14db437f8ab7d72aaf803/assets/scenes/other.webp) |
| `assets/scenes/combine.webp` | 融合神通 · 底图 | [打开](https://cdn.jsdelivr.net/gh/blossnine-png/manhuang-jieyu@bb4953c913e0eebe8ea14db437f8ab7d72aaf803/assets/scenes/combine.webp) |
| `assets/scenes/temple.webp` | 惊蛰十二变 · 底图 | [打开](https://cdn.jsdelivr.net/gh/blossnine-png/manhuang-jieyu@bb4953c913e0eebe8ea14db437f8ab7d72aaf803/assets/scenes/temple.webp) |
| `assets/scenes/sync.webp` | 变量更新 · 底图 | [打开](https://cdn.jsdelivr.net/gh/blossnine-png/manhuang-jieyu@bb4953c913e0eebe8ea14db437f8ab7d72aaf803/assets/scenes/sync.webp) |
| `assets/scenes/config.webp` | 天鉴设置 · 底图 | [打开](https://cdn.jsdelivr.net/gh/blossnine-png/manhuang-jieyu@bb4953c913e0eebe8ea14db437f8ab7d72aaf803/assets/scenes/config.webp) |
| `assets/map/map.webp` | 蛮荒界域写实舆图主图 | [打开](https://cdn.jsdelivr.net/gh/blossnine-png/manhuang-jieyu@bb4953c913e0eebe8ea14db437f8ab7d72aaf803/assets/map/map.webp) |
| `assets/spirits/spirits.webp` | 十二真灵图集（原版头像精灵图） | [打开](https://cdn.jsdelivr.net/gh/blossnine-png/manhuang-jieyu@bb4953c913e0eebe8ea14db437f8ab7d72aaf803/assets/spirits/spirits.webp) |
