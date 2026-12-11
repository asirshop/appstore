# Siwey 应用商店

一个微软商店风格的个人应用分发主页，部署在 GitHub Pages 上。

**在线地址**：https://asirshop.github.io/appstore/

## 功能

- 分类导航 + 关键词搜索
- 应用卡片、详情弹窗、版本信息
- 每款应用的**真实下载次数**（读取 GitHub Releases 官方 `download_count`）
- 商店**浏览量**（访客徽章计数，图片形式，服务端统计）
- 桌面 / 手机响应式布局

## 计数原理（无需服务器、无需 token 暴露）

| 指标 | 数据源 | 说明 |
|---|---|---|
| 下载数 | `https://api.github.com/repos/{user}/{repo}/releases` 里每个 asset 的 `download_count` | GitHub 官方统计，匿名可读，支持跨域；用户从 Releases 下载 APK 时自动 +1 |
| 浏览量 | `https://visitor-badge.laobi.icu/badge?page_id=asirshop.appstore` | 以 `<img>` 加载，图片请求不受跨域限制，服务端按访客计数 |

> GitHub token 全程不出现在前端代码里，仅用于推送文件到本地仓库，安全。

## 添加新应用

编辑 `index.html` 中的 `APPS` 数组，增加一个条目：

```js
{
  id: "唯一英文标识",
  name: "应用名称",
  developer: "Siwey",
  category: "分类名",          // 侧边栏会自动生成该分类
  emoji: "📖",                 // 需在 ICONS 里有对应 SVG，否则显示 emoji
  color: "linear-gradient(145deg,#5b8cff,#7b6cff)",
  desc: "一句话简介",
  version: "1.0",
  tags: ["标签1", "标签2"],
  downloadUrl: "APK 或在线地址",
  sourceUrl: "https://github.com/asirshop/xxx",
  releaseRepo: "xxx",          // GitHub 仓库名，用于读取真实下载数；无则留空
  isNew: false,
  baseDownloads: 0             // 冷启动基线下载数（无 Release 时显示）
}
```

改完把 `index.html` 推送到本仓库即可，Pages 会自动更新（通常几十秒）。

## 上新流程（标准做法）

1. 在对应应用仓库打一个 Release，上传 APK / 安装包
2. 把该 Release 的下载链接填到 `downloadUrl`
3. `releaseRepo` 填仓库名，下载数会自动读取官方统计
4. 更新商店的 `index.html` 并推送

## 目录结构

- `index.html` — 商店主页（单文件，含全部样式与逻辑）
- `README.md` — 本说明
