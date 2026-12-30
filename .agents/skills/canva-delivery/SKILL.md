---
name: canva-delivery
description: Produce, revise and verify client designs in Canva through available MCP tools from an approved creative brief or production CSV.
---

## Connect only when needed
For plain images use $visual-production without a Canva prompt. For editable designs, respect any specified editor. If Canva is the intended editor, check tools and access first. If connected, verify the target workspace and design without repeating setup.

If disconnected, ask in the user's language, for example “需要可編輯的設計，但 Canva 尚未連線。現在引導登入，還是先給你預覽圖？” Respect an answer already given. If deferred, deliver a preview when possible and label editable delivery pending. If accepted, guide the available Canva connection or use Codex CLI. Only add the server if missing:

```sh
codex mcp add canva --url https://mcp.canva.com/mcp
codex mcp login canva
```

Have the user authorize in their browser. Never request credentials or codes in chat. Reload Codex if tools are missing. Verify read access to the requested workspace or design and resume the original task. If still blocked, name the missing access and ask only for what will resolve it. Use only authorized assets and never report unperformed edits.

Inspect available template fields and capabilities. Map text, asset references and optional campaign columns to actual fields; identify missing required values. Upload only the selected assets when authorized. Work on a copy unless the user specifically requests editing the original. For edits preserve unrelated layers.

Process each deliverable by its unique key. Maintain a local manifest under the selected campaign with key, version, design link, status and export location. On retry verify existing links and resume incomplete items. Respect requested preview checkpoints. Verify exact wording, crop, contrast, logo shape, safe margins and requested dimensions. Flag checks you cannot perform. Return verified links or files and list any failures separately. Do not publish to social media as part of an export.
