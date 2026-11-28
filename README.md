<div align="center">

<img src="docs/images/icon.png" width="120" alt="Ruby">

# Ruby（RubyReel）

*Every Story, Every Heartbeat.*

**专为 iOS 26+ 打造的纯原生暗夜短剧影院**

原生 Liquid Glass 液态玻璃 · 私人观影档案与记忆馆 · 三槽位极速预加载 · 离线无网秒播

[![Platform](https://img.shields.io/badge/Platform-iOS%2026.0%2B-000000?style=flat-square&logo=apple&logoColor=white)](https://github.com/mengangs/RubyReel/releases)
[![Swift](https://img.shields.io/badge/Swift-6.2%20Native-F05138?style=flat-square&logo=swift&logoColor=white)](https://github.com/mengangs/RubyReel/releases)
[![Package](https://img.shields.io/badge/IPA-Unsigned%20Universal-9B1B30?style=flat-square)](https://github.com/mengangs/RubyReel/releases/latest)
[![Releases](https://img.shields.io/github/v/release/mengangs/RubyReel?style=flat-square&color=121214&label=Latest)](https://github.com/mengangs/RubyReel/releases/latest)
[![Afdian](https://img.shields.io/badge/%E7%88%B1%E5%8F%91%E7%94%B5-%E8%B5%9E%E5%8A%A9%E6%94%AF%E6%8C%81-6759A8?style=flat-square&logo=buymeacoffee&logoColor=white)](https://afdian.com/a/mengangs)

[下载最新安装包 v1.3.0](https://github.com/mengangs/RubyReel/releases/download/v1.3.0/RubyReel-v1.3.0-unsigned.ipa) · [查看全部版本记录](https://github.com/mengangs/RubyReel/releases) · [爱发电赞助支持](#支持与赞助)

</div>

---

## 产品定位

**Ruby** 是一款完全基于 Apple 原生框架（SwiftUI / UIKit / AVFoundation / AVKit）构建的暗夜短剧影院应用。零第三方框架依赖、零开屏广告与冗余弹窗，以克制的深曜石黑金视觉秩序与 120Hz 原生跟手交互，呈现纯粹沉浸的观影与私人档案体验。

| 项目 | 规格说明 |
| :--- | :--- |
| **当前正式版本** | `v1.3.0`（Build `12`） |
| **平台与系统要求** | 目前仅提供 **iOS 版（需 iOS 26.0 及以上，暂不支持旧版 iOS）**；后续将持续打磨并推出 **tvOS** 版本 |
| **分发形态** | 纯净通用无签名 `.ipa`（已彻底剥离个人开发签名目录与描述文件） |
| **数据与隐私** | 观影账本、收藏与缓存 100% 存储于本机沙盒，支持原生 JSON 备份导出与恢复 |

> 本仓库为 **Ruby 官方二进制发布仓**，仅提供通用无签名 `.ipa` 分发包与版本说明，不包含源代码与个人签名证书。

---

## 核心亮点

### 1. 私人观影回顾与 3D 观影记忆馆
- **纯本地观影账本与杂志级回顾**：按日、时段、播放入口、画质与倍速静默记录有效观看时长，提供可交互海报月历（轻点日期直览当日片单并续播）、双源每日时长柱状图、6 格无框本月洞察、53 周红宝石年度足迹热力点阵，以及 `3×` 高清典藏长图一键导出。
- **3D 透视时光轴、海报墙与黑白胶片**：120Hz 透视层叠海报流与底部精密横向刻度尺 1:1 双向联动，支持切换 `3:4` 全出血不对称杂志海报墙，以及全屏高对比黑白银盐胶片「回忆」放映。
- **实体影院观影票根**：在「观影记忆馆」与「我的收藏」轻点剧目即可展开暗夜双段式电影票根，内置冲孔撕裂线、确定性票号、三列观影排期与烫银矢量条形码。

### 2. iOS 26+ 原生 Liquid Glass 与暗夜剧场首页
- 全面采用系统原生 `.glassEffect()`、`GlassEffectContainer`、按住滑动液态玻璃分段栏、液态玻璃画质/倍速菜单与原生悬浮 `TabView` 底栏。
- 剧场首页采用纵向影院书架排版（紧致竖版继续观看、Top 10 大数字热播榜、题材横滑书架、独立榜单与全部分类浏览）；详情页新增 **「选集 | 剧评」同行双 Tab**，零额外网络延迟原地展开综合评分与完整精选长评（支持按热度、按最新重排）。
- 内置**液态玻璃**与**经典平面**两大系列共 6 款桌面图标（深色 / 浅色 / 跟随系统）自由切换。

### 3. 三槽位全真横竖屏播放器与 120Hz 弹幕引擎
- **极速起播与无损交接**：三槽位自动预热上/当前/下一集，支持「智能预加载下一集」三档网络策略（仅 Wi‑Fi / 始终开启 / 关闭），推荐流至正片支持 1080p 多轨画质无缝保真交接。
- **全场景跟手交互**：全站二级页、详情页与全屏播放页均支持 1:1 跟手左边缘右滑返回/退出；支持按剧独立记忆横竖屏偏好、长按画面 2.0x 倍速及拖拽锁定、6 维实时联动的 120Hz 弹幕预览视窗、按需画中画（退后台绝不自动弹窗）与静默灵动岛。

### 4. 离线无网秒播与全量数据自主
- **单集高速离线缓存**：播放页一键后台缓存视频至本地沙盒，已缓存剧集断网环境 **0ms 本地秒开**，覆盖重装后相对路径不丢失。
- **多源扩展与 JSON 备份**：支持切换自定义接口源并内置连通性测速调试台；支持通过系统「文件」一键导出/恢复追剧进度、收藏片单、历史记录与本地观影账本。

---

## 下载与自签安装指引（`v1.3.0`）

1. 前往 [v1.3.0 Release 页面](https://github.com/mengangs/RubyReel/releases/tag/v1.3.0) 或直接下载通用无签名安装包：
   - **直接下载**：[`RubyReel-v1.3.0-unsigned.ipa`](https://github.com/mengangs/RubyReel/releases/download/v1.3.0/RubyReel-v1.3.0-unsigned.ipa)
   - **文件大小**：`17.41 MB`（`18,250,626` bytes）
2. 按设备环境任选以下常见工具签名安装：

| 安装工具 | 操作方式 |
| :--- | :--- |
| **AltStore / SideStore** | 将 `.ipa` 共享至 AltStore 或 SideStore，登录个人 Apple ID 自动签名安装（支持 Wi‑Fi 自动续签）。 |
| **Sideloadly** | 电脑通过 USB 连接 iPhone，拖入 `.ipa` 并输入个人 Apple ID，点击 Start 完成签名安装。 |
| **全能签 / 轻松签 / 自有证书** | 将 `.ipa` 导入签名工具，选择个人或开发者证书重签名后直接安装。 |

### SHA-256 完整性校验

```text
c867eece8db6fd3fce78be3a55c86763718ab7c0f759d7d83ef0b4df70ec3f5a  RubyReel-v1.3.0-unsigned.ipa
```

> [!TIP]
> **更换签名证书前备份提示**：若更换不同 Apple ID 或开发者证书重签导致 Bundle ID 变更，建议先在旧版 App 内打开 **「我的 → 存储与备份 → 导出本地备份（JSON）」** 保存至「文件 / iCloud 云盘」，安装新包后选择导入恢复即可完整还原追剧片单与观影账本。

---

## 历史版本索引

| 版本 | 发布日期 | 核心演进摘要 | 下载入口 |
| :--- | :--- | :--- | :--- |
| **`v1.3.0`** | 2026-11-28 | 私人观影回顾账本、3D 观影记忆馆、实体影院票根、详情页「选集 \| 剧评」同行双 Tab、120Hz 弹幕实时预览 | [Release v1.3.0](https://github.com/mengangs/RubyReel/releases/tag/v1.3.0) |
| `v1.2.0` | 2026-11-28 | Apple TV 纵向影院书架首页、原生液态玻璃分段栏与菜单、2D 液态红宝石加载、1080p 保真交接与三档预加载策略 | [Release v1.2.0](https://github.com/mengangs/RubyReel/releases/tag/v1.2.0) |
| `v1.1.0` | 2026-11-27 | 国际区号与扫码登录同步、全屏横屏观影、沉浸推荐频道、上新日历、多季切换与六款桌面图标 | [Release v1.1.0](https://github.com/mengangs/RubyReel/releases/tag/v1.1.0) |
| `v1.0.0` | 2026-11-24 | 初始发布：iOS 26+ 原生液态玻璃短剧影院、三槽位竖屏播放器、按需画中画与本地离线缓存 | [Release v1.0.0](https://github.com/mengangs/RubyReel/releases/tag/v1.0.0) |

---

## 支持与赞助

<div align="center">

如果 **Ruby** 为你带来了纯净流畅的观影体验，欢迎请作者喝杯咖啡，你的鼓励是项目持续打磨与后续 **tvOS** 大屏版研发的动力。

<a href="https://afdian.com/a/mengangs"><img src="https://img.shields.io/badge/%E7%88%B1%E5%8F%91%E7%94%B5-%E8%AF%B7%E4%BD%9C%E8%80%85%E5%96%9D%E6%9D%AF%E5%92%96%E5%95%A1-6759A8?style=for-the-badge&logo=buymeacoffee&logoColor=white&labelColor=121214" alt="爱发电赞助"></a>

[**afdian.com/a/mengangs**](https://afdian.com/a/mengangs)<br>
<sub>支持支付宝、微信（可一次性支持或按月赞助） · 点亮仓库 Star 同样是很大的支持</sub>

</div>

---

## 数据源与免责声明

1. **纯净二进制分发**：本仓库仅提供编译构建后的通用无签名 `.ipa` 安装包，不包含任何个人开发者证书、私有密钥或受保护媒体文件。
2. **数据源说明**：应用支持接入外部自定义短剧接口或内置演示数据；部分外部数据源受限于上游下发策略（如单集试看范围、本地缓存检索等），应用内已做明确提示与降级处理。
3. **版权与合规**：所有通过网络加载的海报、简介、评分剧评与视频流版权均归原内容平台及权利方所有。本软件仅供个人学习 iOS 26 原生开发技术与交互体验交流，严禁用于任何商业盈利或违规传播用途，下载使用请遵守所在地区法律法规。
