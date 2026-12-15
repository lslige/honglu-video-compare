# 红炉同屏 · 多视频同步对比

[简体中文](README.md) · [English](README.en.md)

红炉出品 · [作者网站](https://honglu-mengyi-ai.pages.dev/)

**一屏之内，细微自见。**

红炉同屏是一款免费的视频对比工具。把几路视频放在同一条时间线上，逐帧查看、滑动比较或高亮差异，方便核对不同版本的剪辑、字幕与画面效果。

视频在本机浏览器中处理，不上传到服务器。无需注册账号；支持下载官方离线包后使用。

[打开红炉同屏](https://lslige.github.io/honglu-video-compare/) · [下载离线包](https://github.com/lslige/honglu-video-compare/releases/latest)

## 功能概览

- **多路同步查看**：同时载入 2～4 路视频，按数量、比例与窗口宽度自动排布，共用播放进度。
- **画面内单路播放**：点击某个视频，只播放或暂停这一路，其他画面保持暂停，声音自动跟随；底部播放按钮恢复全部同步播放，已有偏移保持不变。
- **三种对比方式**：分屏查看多路画面；拖动分界比较两路视频；用亮色显示 RGB 差异。
- **逐帧与偏移校准**：步长可选 1 / 5 / 10 / 30 帧，默认 5 帧；可拖动刻度尺，或用铅笔图标输入帧数。刻度尺、输入和归零合为一行，为画面留出更多空间。
- **循环与书签**：一键重复播放附近 5 秒，也可自选区间；保存当前画面位置，备注稍后再补。
- **同一时刻截图**：按原始比例拼接各路画面，直接复制图片或下载 PNG；图片保留文件名与顶部主时间，预览弹窗可按 Esc 关闭。
- **声音、主题与语言**：按视频切换音源，支持纸白与中性炭黑主题，以及 11 种界面语言。
- **继续上次的对比**：在本机浏览器中保存历史；恢复时可能需要重新选择或授权访问原文件。

## Agent 批量对比 CLI

网页版适合同时审看 2～4 路视频；`tongping` CLI 可提交任意数量的视频，按基准逐个对比，或每组最多 4 路自动拼接。支持多个时间点、三种对比方式、逐张 PNG / JSON 和批量结果清单。

从[官方发布页](https://github.com/lslige/honglu-video-compare/releases/latest)下载 `tongping-cli-0.1.2.tgz`。需要 Node.js 20+ 和本机 Chrome / Chromium：

```bash
npm install -g ./tongping-cli-0.1.2.tgz
tongping --help
tongping schema --json
tongping plan --config jobs.json --json
tongping batch --config jobs.json --out ./results --jobs 2 --json
```

`--json` 的 stdout 只输出一个 JSON 对象，进度写入 stderr。并发默认 1，可设 1～4。视频在本机处理，已有输出不覆盖；源时间越界或解码失败会逐项记录错误。配置示例与完整说明包含在安装包内。CLI 的 macOS Chrome 路径已验证，Windows/Linux 尚未实测。

## 开始使用

1. 打开[在线版](https://lslige.github.io/honglu-video-compare/)，点击「选择视频」，或把文件拖入窗口。
2. 点击底部播放键同步播放全部视频，或直接点某个画面单独播放。单路时，时间轴和跳转只控制这一路；点击底部播放键切回同步。需要校准时，在对应视频下方调整偏移。
3. 切换对比方式，或使用循环、书签与截图导出核对细节。

离线使用时，下载[最新发布包](https://github.com/lslige/honglu-video-compare/releases/latest)，完整解压后用 Chrome 打开 `index.html`。保留同目录中的 `assets` 文件夹和许可文件。

常用快捷键：

| 操作 | 快捷键 |
| --- | --- |
| 播放 / 暂停 | 空格 |
| 单路播放 / 暂停 | 点击画面；画面聚焦时按 Enter / 空格 |
| 前后跳转 5 秒 | ← / → |
| 前后跳转 1 秒 | Shift + ← / → |
| 保存当前画面位置 | M |

## 隐私与兼容性

视频、偏移、书签及历史在本机处理或保存，应用不上传视频。首次访问在线版需要加载网页资源；官方离线包运行时无需联网。

建议使用最新版 Chrome。可播放的格式取决于浏览器与本机解码能力；多路 4K、高码率或较复杂的编码仍可能受设备性能限制。

差异高亮用于显示 RGB 画面差别，不是视频质量评分。浏览器按时间定位，对不同编码或可变帧率素材，不能保证数学意义上的同一帧。CLI 的 JSON 清单用于记录参数，暂不支持导入网页。

## 许可与免费使用

红炉同屏是**免费使用的专有软件，应用开发源码不公开**。本仓库提供官方网页运行文件、文档及发布包，按[红炉同屏免费使用许可](LICENSE)授权。

允许个人、教育及组织内部使用，包括商业工作中的内部使用。未经作者书面许可，不得复用应用源码、修改并发布软件、建立镜像站、白标服务或将其嵌入其他产品。您自己的视频、截图及导出数据不受这些软件再发布限制。

第三方字体保留原有许可证，详见[第三方说明](THIRD_PARTY_NOTICES.md)。浏览器可以查看前端运行文件，这不构成开源授权。

## 反馈

遇到问题或有功能建议，可以在 [Issues](https://github.com/lslige/honglu-video-compare/issues) 留下反馈。说明浏览器版本、操作步骤和视频规格即可；请勿提交不便公开的原始素材。

## 致谢

交互参考：[Vivict](https://github.com/vivictorg/vivict)、[video-compare](https://github.com/pixop/video-compare)、[video-compare-player](https://github.com/renningg/video-compare-player) 与 [Kinovea](https://github.com/Kinovea/Kinovea)。界面使用 Instrument Sans 字体。

Copyright © 2026 [红炉（lslige）](https://github.com/lslige). All rights reserved.
