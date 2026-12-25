# MJ 原图与提示词采集器 (v0.3.0)

面向 Windows 与 macOS 桌面版 Chrome / Edge 的 Midjourney 无损原图与提示词归档扩展（Manifest V3）。
在 Midjourney 网页看图时，一键或拖拽即可保存**与官方下载逐像素一致的无损 PNG 原图**，同时将完整提示词、`--p` 个性化码、`--sref` 参数字节级无损写入图片内部，无论是否安装 Eagle 均可开箱即用。

## 一、首次安装（3 步完成）

1. [点此直接下载最新 Chrome / Edge 安装压缩包 (.zip)](https://github.com/nuyoah-ai-works/mj-prompt-clipper/releases/latest/download/midjourney-eagle-clipper-chrome.zip)（也可在 [Releases 发行页](https://github.com/nuyoah-ai-works/mj-prompt-clipper/releases/latest) 查看历史版本，或点右上角 `Code -> Download ZIP`），**完整解压缩**到电脑固定位置（如 `文档/Chrome插件/`，安装后请勿删除该文件夹）。
2. 可双击解压目录里的 `00-双击看3步安装图解.html` 一键复制 `chrome://extensions`，粘贴到 Chrome 地址栏回车（Edge 浏览器输入 `edge://extensions`）。
3. 开启右上角**「开发者模式」**，点击左上角**「加载已解压的扩展程序」**，选中解压目录里的 **`midjourney-eagle-clipper`** 文件夹即可（已打开的 Midjourney 标签页无需刷新立即生效）。

## 二、插件内一键云端同步更新

- 装好一次后，后续版本更新**无需重新下载解压**：
  1. 点击浏览器右上角「MJ 原图与提示词采集器」图标；
  2. 当仓库有新版本推送时，弹窗顶部会自动提示 `发现新版本`，点击**「一键同步」**（也可随时手动点**「同步更新」**）；
  3. 首次同步时在系统目录框中选中一次加载插件时的 `midjourney-eagle-clipper` 文件夹，插件会逐文件校验 `SHA-256` 完整性、自动覆盖更新并原地热重载生效。

## 三、核心能力

- **真无损原图直存**：优先拉取 Midjourney 原始无损 `.png`（含 4K Upscale 大图），不经 `<canvas>` 重编码，画质与官方下载按钮 100% 一致。
- **元数据随图内嵌 + 本地读取器**：将完整提示词、模型版本、`--p` 与 `--sref` 直接写入 PNG `iTXt`/`XMP` 文件头（兼容 macOS 访达简介、Windows 文件属性与主流生图工具读取）；内置离线**「本地原图提示词读取器」**（弹窗内点 `读本地图提示词` 即可拖入任意本地原图一键复制指令）。
- **Eagle / 本地下载双通道**：已运行 Eagle（3 或 4）时支持拖拽秒选多级目录、实时搜索与新建文件夹；未安装或未打开 Eagle 时自动无损保存至系统「下载」目录。
- **四种顺手存图方式**：悬停图片点右上角胶囊、左键按住图片拖拽选目录、图片上右键菜单保存、`Alt / Option + Shift + 左键单击` 零弹窗快存（`Alt / Option + Shift + W` 随时显隐网页悬浮窗）。

## 四、隐私说明

- 图片与提示词 100% 在本机浏览器内存与本机磁盘 / 本机 Eagle（`127.0.0.1:41595`）之间处理，零统计、零广告、零图片或提示词上传。
- 仅在检查新版本或点击「同步更新」时匿名只读拉取本公开仓库的 `update-manifest.json` 与扩展静态文件，并通过 `SHA-256` 校验完整性。
