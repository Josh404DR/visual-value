# Visual Value

[繁體中文](README.md) · **English** · [Bahasa Indonesia](README.id.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

Open-source Codex skills for brand consultants, designers and marketing teams. Turn client materials into brand guidelines, plan a series of posts and optionally produce and review designs with Canva MCP.

[Download ZIP](https://github.com/Josh404DR/visual-value/archive/refs/heads/main.zip) · [Contribute](CONTRIBUTING.md) · [Questions and feedback](https://github.com/Josh404DR/visual-value/issues)

## Design from a reference

- **Reference Match** — Follow the reference in 1 image or compare 2
- **Creative Exploration** — Explore 8 styles as separate images
- **Campaign Series** — Extend a selected style into 6 images by default, typically 6–12

> $visual-value Image 1 is the product. Use the backlighting in image 2 as inspiration. Make 8 Instagram feed designs. Reply in English and write the headlines in Indonesian.

> Combine the lighting from 3 with the type from 7 for 4 Stories.

**Ask the client**

Who should see this and what should they do next? Please share product photos, references and what you like about them, plus the channel, size, quantity, copy language, required assets and anything to avoid.

## Quick start

Download and extract the ZIP, or run these commands.

```sh
git clone https://github.com/Josh404DR/visual-value.git
cd visual-value
```

Attach a product photo and say “Come up with something.” Expect images first and questions only when essential. Connect Canva when you need editable designs.

Open the project folder containing `AGENTS.md` in Codex. Try this prompt without client files or a Canva account.

> $visual-value Use the fictional brand in examples/print-club.md to plan three social graphics. Give each a headline, composition and shot list. Flag missing information. Don't create the graphics yet.

If the skills don't appear, check that extraction preserved the hidden `.agents` folder and reopen the project. You can also ask Codex to read a SKILL.md linked below.

## Onboard a brand

> $visual-value Create a profile for oak-room, an interior design studio. Its clients own small homes and want to move easily between rooms. List the information you still need from me.

Put approved photos in `clients/oak-room/assets/` and reference work in `clients/oak-room/references/`. Then try these prompts.

> $visual-value Review the oak-room references. Separate observations from confirmed rules and propose two visual directions, explaining the tradeoffs.

> $poster-brief Plan six posts using oak-room’s confirmed guidelines. Save the production sheet to `clients/oak-room/campaigns/spring/production.csv`

| Skill | Purpose |
|---|---|
| [visual-production](.agents/skills/visual-production/SKILL.md) | Create two distinct 4:5 ads from a product photo by default. Requires an image tool. |
| [visual-value](.agents/skills/visual-value/SKILL.md) | Brand analysis, onboarding, visual strategy and revision history |
| [poster-brief](.agents/skills/poster-brief/SKILL.md) | Copy, composition, content series and batch planning |
| [canva-delivery](.agents/skills/canva-delivery/SKILL.md) | Canva production, previews, review and export |

The [industry guides](industries/) cover food, interiors, beauty and software. Start with the general guide for other fields. Add project-specific fields to the [templates](templates/) as needed.

## Optional Canva setup

Connect Canva in the Codex MCP settings using https://mcp.canva.com/mcp and sign in. Verify access to the intended design. Available actions depend on the connected tools and account permissions.

> $canva-delivery Use oak-room’s spring production sheet. Check the template and photos, then make only the first design on a copy. Show me a preview and wait for approval.

## Data and license

Git ignores `clients/` and `outputs/` by default. This provides no encryption, backup or access controls. Only share materials with AI or external tools as authorized by the client. Review `git diff --cached` before committing. Use fictional or authorized examples in public discussions.

Released under the [MIT License](LICENSE).
