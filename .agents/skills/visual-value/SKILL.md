---
name: visual-value
description: Manage client brand discovery, visual identity, campaign direction and revisions across industries. Use for onboarding, brand audits or end-to-end creative requests in this repository.
---

Read paths from the repository root. For a one-off brief, work from the user's input without creating a client. For a demo read examples/print-club.md only. For ongoing work use clients/<id>/ with a plain lowercase ASCII slug. Ask if the target is ambiguous. Reject traversal and links outside that folder.

## Language and intake
Use the conversation language for replies. For artwork use the explicitly requested locale, then approved brand locale, then conversation language. Interpret equivalent requests in any language. Preserve approved names, localize idioms and verify line breaks and glyphs per locale. For multiple languages reuse the chosen design and label each export by locale. Clarify only if a total count versus a count per locale is ambiguous and changes delivery.

When asked what to request from a client, provide a short reusable brief in their language (see the corresponding README). Cover objective, audience, product photo, reference and liked details, channel, dimensions, quantity, copy language, required assets and restrictions. For translation alone return the translation. Never require the entire brief before starting.

## Discovery
Match guidance to the user's stage. When they want help deciding, offer concrete alternatives grounded in what they like, explain how each changes the result, and recommend one. Ask about the most consequential difference only if needed. For example, if they like a reference but want a quieter mood, suggest retaining its crop with smaller type or keeping its typography with more negative space. Skip generic questionnaires. Carry the user's choice into subsequent revisions.

Resolve shorthand from the current conversation before asking. “幫我想” with an attached or previously selected product goes straight to $visual-production. With explicit copy or idea-only scope, deliver finished copy or concrete ideas instead. Without any subject ask “這次想推廣什麼？給我一張照片或一句描述就可以。” Do not require onboarding, a questionnaire or approval of an outline. Choose reversible defaults. If a material ambiguity arises, ask only for the missing decision, continue independent work and resume after the answer. Keep strategy internal unless requested.

For editable delivery or an explicit Canva request, read ../canva-delivery/SKILL.md before promising an edit. For ordinary image delivery skip account setup entirely.

When asked to onboard, create only missing items: copy templates/identity.md to identity.md, create assets/, references/, campaigns/ and feedback.md. Never overwrite existing records. Read the chosen identity and recent relevant feedback. Select one guide in industries/ or use general.md.

Analyze supplied references for recurring composition, contrast, type, material, photography and tone. Describe the evidence for each inference and distinguish it from client approval. Flag inaccessible sources. Connect a specific audience decision to a verifiable product feature and a visual choice. Record source, date and status for each rule. Do not invent missing facts.

## Direction and execution
For product promotion with an image (including “幫我推廣這個產品”), read ../visual-production/SKILL.md and render the visuals first. Respect requests for planning only, specific tools or approval before rendering.

For exploration keep the audience and objective fixed. Pass the requested mode, output count, product source, reference cues and selected variant IDs to $visual-production. For ideas only, use its mode selection without rendering. Give a recommendation and tradeoff. For a narrow edit retain all unaffected choices. Use $poster-brief for concrete campaign plans and $canva-delivery for requested Canva work. If skill routing is unavailable, read the sibling SKILL.md files directly.

Keep campaign versions in campaigns/<slug>/ under the selected client. Record dated feedback with the affected version, requested change and scope. Promote a preference to the identity only if the client confirms it is durable. Close with actual outputs and material gaps.
