# Brand Voice Skills - Automations.app

**If these skills help, [please give this repository a star ⭐](https://github.com/email-marketing-skills-hub/brand-voice-skills).**

![Brand Voice Skills by Automations.app: one brand voice across strategy, writing, review and AI-agent handoff](assets/cover.png)

[Automations.app](https://automations.app/) · [MIT License](LICENSE)

12 independent Brand Voice Agent Skills for brand voice strategy, tone of voice, editorial style guides, brand messaging, brand consistency and on-brand copywriting. Build evidence-based voice guidelines, create a shared terminology glossary, adapt tone across audiences and channels, review product microcopy and support messages, localize content, and prepare reusable writing context for AI agents. These instruction-only workflows work with supplied text, sanitized exports or sources the assistant is already authorized to read. They do not connect accounts, access brand data automatically, edit production copy, or publish content.

## Install

Download or clone the repository, then load it as a local plugin in Claude Code where supported:

```bash
claude --plugin-dir ./brand-voice-skills
```

For other [Agent Skills](https://agentskills.io/specification)-compatible hosts, install individual skill folders under `skills/` following that host's instructions. No provider account or API credentials are required.

## Try it

> Review these approved writing samples and draft a voice guide. Give me concrete do/don't examples, distinguish evidence from assumptions, and flag any claims that require approval. Do not publish anything.

See the [worked brand voice example](examples/voice-review.md).

## Skills

| Skill | Use it to |
|---|---|
| [Brand voice audit](skills/brand-voice-audit/SKILL.md) | Audit approved brand writing samples, identify recurring voice traits, language patterns and inconsistencies, and separate observed evidence from guesses. |
| [Brand voice guide](skills/brand-voice-guide-builder/SKILL.md) | Create a practical brand voice and tone style guide from approved examples, audience needs, positioning and editorial rules. |
| [Messaging pillars and proof](skills/brand-voice-message-pillars/SKILL.md) | Build a brand messaging hierarchy with positioning, audience problems, value pillars, proof points, objections and claims controls. |
| [On-brand rewrite](skills/brand-voice-rewrite/SKILL.md) | Rewrite supplied copy to match an approved brand voice while preserving meaning, facts, offers, scope and disclosures. |
| [Audience and tone matrix](skills/brand-voice-tone-matrix/SKILL.md) | Create a voice-consistent tone matrix across customer segments, journey stages and message sensitivity. |
| [Multi-channel voice adaptation](skills/brand-voice-channel-adaptation/SKILL.md) | Adapt one approved message into consistent website, email, social, in-app and sales variants with channel-appropriate structure and tone. |
| [Terminology and lexicon](skills/brand-voice-terminology/SKILL.md) | Build or clean up a brand terminology glossary, naming conventions, inclusive language rules and approved alternatives. |
| [Product microcopy](skills/brand-voice-product-microcopy/SKILL.md) | Draft and review on-brand UI copy for onboarding, empty states, errors, permissions, account settings and confirmations. |
| [Customer support and sensitive moments](skills/brand-voice-support-tone/SKILL.md) | Draft empathetic, accurate on-brand support replies, incident notices, apologies and difficult customer messages. |
| [Localized voice and transcreation](skills/brand-voice-localization/SKILL.md) | Adapt supplied brand copy for another language or market while preserving the brand voice, factual meaning, terminology and cultural suitability. |
| [Brand consistency and drift review](skills/brand-voice-consistency-review/SKILL.md) | Review a batch of copy against supplied approved voice rules, terminology and claims evidence. Identify brand drift, prioritize concrete revisions and keep a transparent audit rubric without inventing a performance score. |
| [Brand voice for AI agents](skills/brand-voice-agent-handoff/SKILL.md) | Convert an approved brand voice guide into concise, reusable AI writing context, templates and review instructions. |


## Practical boundaries

- Use the brand's approved writing samples, claims evidence and editorial rules; mark proposals and unknowns.
- No unsupported product, performance, pricing, endorsement or availability claims. Preserve the meaning, limitations and consent language in copy.
- Do not paste credentials, private customer details or other confidential data into examples or shared AI context.
- Human review remains necessary for consequential claims, localization, public statements and legal text. Drafts are never a publishing authorization.

Made by [Automations.app](https://automations.app/). MIT-licensed independent instruction pack for brand and marketing teams.
