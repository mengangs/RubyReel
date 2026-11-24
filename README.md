<div align="center">

# Ruby（RubyReel）

**专为 iOS 26+ 打造的纯原生暗黑短剧影院**

原生 Liquid Glass 液态玻璃 · 三槽位极速预加载 · 离线缓存无网秒播 · 数据完全自主

[![Platform](https://img.shields.io/badge/Platform-iOS%2026.0%2B-000000?style=flat-square&logo=apple&logoColor=white)](https://github.com/mengangs/RubyReel/releases)
[![Swift](https://img.shields.io/badge/Swift-6.2%20Native-F05138?style=flat-square&logo=swift&logoColor=white)](https://github.com/mengangs/RubyReel/releases)
[![Package](https://img.shields.io/badge/IPA-Unsigned%20Universal-E11D48?style=flat-square)](https://github.com/mengangs/RubyReel/releases/latest)
[![Releases](https://img.shields.io/github/v/release/mengangs/RubyReel?style=flat-square&color=1C1C1E&label=Latest)](https://github.com/mengangs/RubyReel/releases/latest)

[前往 Releases 下载最新安装包](https://github.com/mengangs/RubyReel/releases/latest)

</div>

---

## ✨ 产品简介

**Ruby** 是一款从零使用 Apple 原生框架（SwiftUI / UIKit / AVFoundation / AVKit）编写的短剧观影应用，无任何第三方冗余依赖，无开屏广告与杂乱弹窗，以接近 Apple TV 与 iOS 系统原生应用的克制美学，提供纯粹沉浸的竖屏短剧观影体验。

> 本仓库为 **Ruby 官方二进制发布仓**，仅提供通用未签名 `.ipa` 安装包与更新日志，不含源码与个人签名证书。

---

## 🎨 核心亮点

### 1. 纯正 iOS 26+ 原生 Liquid Glass 液态玻璃
- 全面接入 Apple 原生 `.glassEffect()`、`GlassEffectContainer`、`.buttonStyle(.glass)` 与系统原生悬浮液态玻璃 `TabView` 底栏，随画面实时产生自然光学折射与按压形变。
- 纯 OLED 暗黑画布搭配全出血（`y = 0`）海报头图与全屏画面，顶部零黑边遮挡，灵动岛与底部 Home 指示条精准避让。
- 支持**深色（默认）/ 浅色 / 跟随系统**三套应用图标自由切换。

### 2. 三槽位竖屏影院播放器与丝滑原生手势
- **三槽位预加载引擎**：自动预热上一集 / 当前集 / 下一集，手指上下轻滑即刻跟手切集。
- **零卡顿左边缘右滑退出**：全站二级页、剧集详情与全屏播放页均支持 1:1 跟手左边缘右滑返回/退出，松手瞬时静音并在退场后异步释放解码资源，告别半路掉帧与声音残留。
- **克制的系统交互**：0ms 无延迟单击播放/暂停、长按画面 2.0x 临时快进、主动点击才开启画中画（退出或切后台绝不强制弹画中画）、默认前台观影灵动岛零喇叭打扰。

### 3. 完整追剧中心与离线无网秒播
- **四栏追剧管理**：「正在追」「我的收藏」「观看历史」「离线缓存」全采用原生无框深色列表，支持左滑删除与防误删二次确认。
- **单集高速离线缓存**：播放页一键后台缓存 `.mp4` 至本地沙盒，实时查看下载进度与磁盘占用，已缓存剧集断网也能 **0ms 本地秒开**，重装覆盖后缓存路径不丢失。

### 4. 多源扩展、内置调试台与 JSON 备份
- **自定义接口与内置调试台**：支持灵活切换数据源及配置自定义 Base URL、Bearer Token 与请求头；内置连通性测速与格式化 JSON 响应预览（大文本自动截断防卡顿 + 一键复制全文）。
- **原生 JSON 数据备份**：通过系统「文件」App 一键导出/恢复追剧进度、收藏片单、观看历史与源配置，更换签名证书或重装零丢失。

---

## 📱 系统要求

- **设备**：iPhone
- **系统版本**：**iOS 26.0 及以上**（因深度使用 iOS 26+ 原生 Liquid Glass API，暂不支持旧版 iOS）

---

## 📦 下载与安装教程

1. 打开本仓库右侧 [Releases 页面](https://github.com/mengangs/RubyReel/releases/latest)，下载对应版本的通用未签名安装包：`RubyReel-vX.Y.Z-unsigned.ipa`。
2. 该安装包已完全剔除签名目录与描述文件，可按你的设备环境任选以下方式安装：

| 安装方式 | 操作步骤 |
| :--- | :--- |
| **巨魔商店（TrollStore）** | 在 Safari 下载 `.ipa` 后，点击分享菜单选择 **TrollStore** 导入即可永久安装（需设备系统支持）。 |
| **AltStore / SideStore** | 将 `.ipa` 分享至 AltStore / SideStore，使用个人 Apple ID 自动签名安装（支持 Wi-Fi 自动续签）。 |
| **Sideloadly** | 电脑连接 iPhone，将 `.ipa` 拖入 Sideloadly，登录个人 Apple ID 点击 Start 即可安装。 |
| **全能签 / 轻松签 / 自有证书** | 将 `.ipa` 导入签名工具，选择你的个人/企业证书重新签名后安装。 |

> [!TIP]
> **防丢数据建议**：每次覆盖重装或更换不同证书签名（导致 Bundle ID 变化）前，建议先在 App 内打开 **「我的 → 导出追剧备份（JSON）」** 保存至「文件 / iCloud 云盘」，新包安装后点击 **「从 JSON 文件导入恢复」** 即可一键还原全部追剧记录。

---

## ⚖️ 数据源与免责声明

1. **纯净二进制发布**：本仓库仅提供编译构建后的通用未签名 `.ipa` 安装包，不包含任何个人开发者证书、私有密钥或受保护媒体内容。
2. **数据源说明**：应用支持接入外部自定义短剧接口或内置演示数据；部分外部数据源受限于上游下发策略（如单集试看限制、本地缓存检索等），应用内已做清晰提示与优雅降级。
3. **版权与合规**：所有通过网络加载的海报、简介与视频流版权均归原内容平台及权利方所有。本软件仅供个人学习 iOS 26 原生开发技术与体验交流，请勿用于任何商业盈利或违规传播用途，下载后请遵守所在地区相关法律法规。
