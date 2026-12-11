# Siwey 应用市场

一个微软商店风格的个人应用分发主页，部署在 GitHub Pages 上。

**在线地址**：https://asirshop.github.io/appstore/

## 功能

- 分类导航 + 关键词搜索
- 应用卡片、详情弹窗、版本信息
- 每款应用的**真实下载次数**（读取 GitHub Releases 官方 `download_count`）
- 市场**浏览量**（访客徽章计数，图片形式，服务端统计）
- **APK 安全校验**：详情页展示 SHA-256 校验值与文件大小，用户可复制核对
- 桌面 / 手机响应式布局
- **数据驱动**：应用清单独立放在 `apps.json`，加应用不用改页面代码

## 计数原理（无需服务器、无需 token 暴露）

| 指标 | 数据源 | 说明 |
|---|---|---|
| 下载数 | `https://api.github.com/repos/{user}/{repo}/releases` 里每个 asset 的 `download_count` | GitHub 官方统计，匿名可读，支持跨域；用户从 Releases 下载 APK 时自动 +1 |
| 浏览量 | `https://visitor-badge.laobi.icu/badge?page_id=asirshop.appstore` | 以 `<img>` 加载，图片请求不受跨域限制，服务端按访客计数 |

> GitHub token 全程不出现在前端代码里，仅用于推送文件到仓库，安全。

## 添加新应用（只改 apps.json）

应用数据全部在 `apps.json` 的 `apps` 数组中。新增一个条目即可，页面会自动读取：

```json
{
  "id": "唯一英文标识",
  "name": "应用名称",
  "developer": "Siwey",
  "category": "分类名",
  "emoji": "📖",
  "color": "linear-gradient(145deg,#5b8cff,#7b6cff)",
  "desc": "一句话简介",
  "version": "1.0",
  "tags": ["标签1", "标签2"],
  "downloadUrl": "APK 或在线地址",
  "sourceUrl": "https://github.com/asirshop/xxx",
  "releaseRepo": "xxx",
  "releaseTag": "v1.0",
  "isNew": false,
  "baseDownloads": 0,
  "sha256": "APK 文件的 SHA-256 校验值（可选，填了详情页会展示）",
  "fileSize": 3.17
}
```

字段说明：

| 字段 | 含义 |
|---|---|
| `category` | 侧边栏分类，写新名字会自动生成该分类 |
| `emoji` | 图标键，需在 `index.html` 的 `ICONS` 里有对应 SVG，否则显示原 emoji |
| `color` | 图标背景渐变 |
| `downloadUrl` | 下载/跳转地址，留空显示"即将上架" |
| `releaseRepo` | GitHub 仓库名，用于读取官方下载数；无则留空 |
| `releaseTag` | 可选，只统计指定 tag 的下载数，避免同仓库多 Release 串数 |
| `baseDownloads` | 冷启动基线下载数（无 Release 时显示） |
| `sha256` | APK 的 SHA-256 校验值，详情页展示，提升下载可信度（网页应用可省略） |
| `fileSize` | 文件大小（MB），与 sha256 配套显示 |

> 生成校验值：`sha256sum 应用.apk`（Linux）或 `certutil -hashfile 应用.apk SHA256`（Windows）。应用更新后需重新计算并填写。

> `index.html` 里也内嵌了一份相同数据作为兜底——仅在你**本地双击打开**文件（file:// 无法读取 apps.json）时生效。线上永远以 `apps.json` 为准，所以日常只需维护 `apps.json` 即可。若本地预览想看到最新数据，可同步更新内嵌的 `FALLBACK`。

改完把 `apps.json` 推送到本仓库即可，Pages 会自动更新（通常几十秒）。

## 上新流程（标准做法）

1. 在对应应用仓库打一个 Release，上传 APK / 安装包
2. 把该 Release 的下载链接填到 `apps.json` 的 `downloadUrl`
3. `releaseRepo` 填仓库名，下载数会自动读取官方统计
4. 推送更新后的 `apps.json`

## 目录结构

- `index.html` — 市场主页（样式与逻辑，数据从 apps.json 读取）
- `apps.json` — **应用清单数据**（新增/修改应用改这里）
- `README.md` — 本说明
