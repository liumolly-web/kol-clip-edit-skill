# KOL & UGC Short-Form Clip Editing（KOL / 达人短视频切片与投流二剪 Skill）

AI skill for editing vertical KOL, influencer, and UGC videos into punchy 25–33s short-form clips for Instagram Reels, TikTok, YouTube Shorts, Xiaohongshu, and paid social ads.

## 解决痛点

合作达人 / KOL / UGC 交来的竖屏原片动辄 1 分钟以上，开头慢热、废话多，直接发 Reels / TikTok / Shorts 或做信息流投流完播率低；人工二剪耗时，普通 AI 剪辑又常出现截断半句、烧录字幕闪帧残留、误留旧促销 CTA 等问题。

## 核心能力

- **高完播节奏控制**：自动将长原片精剪为 25–33 秒竖屏切片，保留完整句子与关键产品步骤，删掉冗长铺垫。
- **钩子画面前置**：支持将抓人的核心效果、前后对比或亮点画面前置（允许音画分离）。
- **按帧对齐防闪帧**：同时核对口播词边界与烧录字幕显示时间，避免接点闪过残留字幕或贴纸。
- **原声 + 内置轻量无版权音效**：保留原片口播不重配，叠加内置 5 个无版权网感音效（`kol-clip-edit/assets/sfx/`：`whoosh.wav`、`whoosh_down.wav`、`pop.wav`、`click.wav`、`ding.wav`）。
- **无损片尾 CTA 拼接**：默认剥离源片旧促销 CTA，支持按帧无损拼接新的竖屏 CTA 视频，输出可直接发布的 9:16 MP4。

## 适用场景

KOL 合作视频二剪、UGC 投流广告素材、Instagram Reels / TikTok / YouTube Shorts / 小红书竖屏切片、替换片尾促销 CTA。

## 快速开始

无需额外配置，开箱即用：

1. 获取核心规则文件：[kol-clip-edit/SKILL.md](kol-clip-edit/SKILL.md) 及自带音效目录 `kol-clip-edit/assets/sfx/`。
2. 将该 Skill 交给支持 Skill 的 AI 助手，直接发送达人竖屏原片即可按规则出片；需要加片尾时再附上 CTA 视频即可。
