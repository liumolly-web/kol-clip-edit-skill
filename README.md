# kol-marketing-skills

Practical AI skills for KOL & influencer marketing | KOL 达人营销 AI 工具箱

面向 KOL / 达人 / UGC 营销场景的可复用 AI Skill 合集。每个 Skill 以独立目录存放，核心文件为 `SKILL.md`，可直接交给支持 Skill 的 AI 助手加载使用。

## 如何使用

1. 打开下方目录中的目标 Skill，阅读 `SKILL.md`。
2. 若该 Skill 写明了使用前配置，按说明替换占位符；未要求配置的 Skill 可直接使用。
3. 将 Skill 提供给 AI 助手，按其中的规则与输出规范执行。

## Skill 目录

### KOL & UGC Short-Form Clip Editing（KOL / 达人短视频切片与投流二剪）

- **文档**：[kol-clip-edit/SKILL.md](kol-clip-edit/SKILL.md)
- **解决痛点**：合作达人 / KOL / UGC 交来的竖屏原片动辄 1 分钟以上，开头慢热、废话多，直接发 Reels / TikTok / Shorts 或做信息流投流完播率低；人工二剪耗时，普通 AI 剪辑又常出现截断半句、烧录字幕闪帧残留、误留旧促销 CTA 等问题。
- **核心能力**：将达人原片精剪为 25–33 秒高完播率竖屏切片，支持钩子画面前置（可音画分离）、按帧对齐口播与烧录字幕防闪帧、保留原声并叠加 5 个内置无版权轻量网感音效，以及无损拼接自定义片尾 CTA，直接输出可发布的 9:16 MP4。
- **适用场景**：KOL 合作视频二剪、UGC 投流广告素材、Reels / TikTok / YouTube Shorts / 小红书竖屏切片、替换片尾促销 CTA。
- **使用前配置**：无需配置，开箱即用；内置 5 个无版权音效（`kol-clip-edit/assets/sfx/`：`whoosh.wav`、`whoosh_down.wav`、`pop.wav`、`click.wav`、`ding.wav`），直接发来达人视频即可剪辑。
