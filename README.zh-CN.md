# Visual Value

[繁體中文](README.md) · [English](README.en.md) · [Bahasa Indonesia](README.id.md) · **简体中文** · [日本語](README.ja.md)

一套面向品牌顾问、设计师和营销团队的开源 Codex Skills。根据客户素材整理品牌规范，策划系列内容，还可以通过 Canva MCP 制作和检查设计。

[下载 ZIP](https://github.com/Josh404DR/visual-value/archive/refs/heads/main.zip) · [参与开发](CONTRIBUTING.md) · [问题与建议](https://github.com/Josh404DR/visual-value/issues)

## 从参考图延伸设计

- **Reference Match** — 贴近参考风格，默认 1 张，对比时 2 张
- **Creative Exploration** — 探索 8 种风格，每款单独出图
- **Campaign Series** — 延续选定风格，默认 6 张，通常为 6–12 张

> $visual-value 第一张是商品，第二张参考它的逆光。做 8 款 Instagram 帖子，用中文回复，图上用印尼语。

> 结合第 3 款的光线和第 7 款的字体，做 4 张快拍。

**可以问客户**

这次想让谁看到？希望他们看完做什么？请提供商品照、参考图和喜欢的细节，并注明平台、尺寸、数量、文案语言、必用素材和禁用元素。

## 快速上手

下载并解压 ZIP，或运行以下命令。

```sh
git clone https://github.com/Josh404DR/visual-value.git
cd visual-value
```

附上商品照，说“帮我想”就会优先出图。缺少关键信息时才会提问。需要可编辑文件时再连接 Canva。

在 Codex 中打开包含 `AGENTS.md` 的项目根目录。直接试用以下提示词，无需客户资料或 Canva 账号。

> $visual-value 以 examples/print-club.md 中的虚构品牌为例，策划三张社交媒体配图。列出每张图的标题、构图、拍摄清单和缺少的资料，先不要制图。

如果没有看到 Skill，请确认解压后保留了隐藏目录 `.agents`，然后重新打开项目。也可以请 Codex 直接读取下方链接中的 SKILL.md。

## 添加新品牌

> $visual-value 为室内设计客户 oak-room 建立品牌档案。目标受众是小户型业主，重点体现动线流畅。列出还需要我提供的资料。

把可用照片放在 `clients/oak-room/assets/`，参考作品放在 `clients/oak-room/references/`。接着可以这样提问。

> $visual-value 分析 oak-room 的参考作品，区分观察结果和已确认的规范。提出两个视觉方向，说明各自的取舍。

> $poster-brief 根据 oak-room 已确认的规范策划六篇社交媒体帖文，将批量制作表保存到 `clients/oak-room/campaigns/spring/production.csv`

| Skill | 用途 |
|---|---|
| [visual-production](.agents/skills/visual-production/SKILL.md) | 根据商品照直接出图，默认生成两张不同构图的 4:5 宣传图（需要图像工具） |
| [visual-value](.agents/skills/visual-value/SKILL.md) | 品牌分析、客户建档、视觉策略和修改记录 |
| [poster-brief](.agents/skills/poster-brief/SKILL.md) | 文案、构图、系列内容与批量制作表 |
| [canva-delivery](.agents/skills/canva-delivery/SKILL.md) | Canva 设计制作、预览、验收与导出 |

[行业指南](industries/)涵盖餐饮、空间设计、美妆和软件，其他行业可先使用通用指南。[模板](templates/)可根据项目需要添加字段。

## 连接 Canva（可选）

在 Codex 的 MCP 设置中通过 https://mcp.canva.com/mcp 连接 Canva，登录后确认能读取目标设计。可用功能取决于工具和账号权限。

> $canva-delivery 根据 oak-room 的 spring 批量制作表，先检查指定模板和照片是否可用。只在模板副本上制作第一张，给我预览，等我确认再继续。

## 数据与许可

Git 默认忽略 `clients/` 和 `outputs/`。这不提供加密、备份或访问控制。请根据客户授权选择可以交给 AI 或外部工具处理的素材，提交前检查 `git diff --cached`。公开讨论只使用虚构或已获授权的示例。

本项目采用 [MIT 许可证](LICENSE)。
