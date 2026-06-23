---
name: founder-messaging-skill-stack
description: Self-contained founder messaging workflow that bundles and credits four marketing strategy skills in the best order to turn fuzzy founder beliefs into product marketing context, positioning, buyer narrative, sticky messaging, pitch language, homepage direction, and proof gaps. Use when the user asks for marketing strategy, founder messaging, pitch ladder, homepage copy grounding, early-category positioning, or a playbook for using product-marketing-context, obviously-awesome, storybrand-messaging, and made-to-stick together.
---

# Founder Messaging Skill Stack

## Purpose

Turn scattered founder beliefs into a usable marketing strategy package by chaining four original skills in this order:

1. `product-marketing-context`
2. `obviously-awesome`
3. `storybrand-messaging`
4. `made-to-stick`

This is an orchestration skill. It credits and bundles the original skills. It does not replace the upstream projects; it packages the relevant source skill folders so this workflow can run from one install.

This skill also bundles the four source skills under `references/original-skills/`, so the user does not need to install them separately. Prefer the bundled copies unless the user explicitly asks to use their locally installed versions.

## Credits And Original Skills

| Step | Original skill | Source | Role in this workflow |
| --- | --- | --- | --- |
| 1 | `product-marketing-context` | https://github.com/coreyhaines31/marketingskills/tree/main/skills/product-marketing | Capture product, audience, pains, alternatives, differentiation, objections, proof gaps, founder beliefs, and voice. |
| 2 | `obviously-awesome` | https://github.com/wondelai/skills/tree/main/obviously-awesome | Convert the context into positioning, alternatives, value themes, best-fit customers, and market category. |
| 3 | `storybrand-messaging` | https://github.com/wondelai/skills/tree/main/storybrand-messaging | Turn positioning into a buyer-facing narrative, one-liner, CTA, and homepage story. |
| 4 | `made-to-stick` | https://github.com/wondelai/skills/tree/main/made-to-stick | Make the message memorable with simple phrases, analogies, demo frames, and a SUCCESs-style audit. |

Bundled source files:

- `references/original-skills/product-marketing-context/SKILL.md`
- `references/original-skills/obviously-awesome/SKILL.md`
- `references/original-skills/storybrand-messaging/SKILL.md`
- `references/original-skills/made-to-stick/SKILL.md`
- `references/original-skills/LICENSES.md`

Note: the current upstream Corey Haines skill is named `product-marketing`; this wrapper uses the `product-marketing-context` alias because the workflow is about creating the context document first.

## When To Use

Use this when the user needs to answer questions like:

- What is our 30-second pitch?
- What is our 2-minute pitch?
- What should the homepage say first?
- Which customer segment should we lead with?
- Which category should we claim first?
- What do we believe that competitors do not?
- Which terms need explaining before prospects can understand us?

## Inputs

Accept any of these:

- Repo or product workspace
- Existing marketing pages
- Founder notes or beliefs
- Product docs
- Competitive notes
- Customer language
- Previous strategy docs

If local product-marketing or marketing-strategy docs exist, read them before asking questions. Check likely paths:

- `.agents/product-marketing.md`
- `.claude/product-marketing-context.md`
- `product-marketing-context.md`
- `docs/marketing-strategy/`
- `docs/marketing/`
- `README.md`
- marketing pages, pricing pages, comparison pages, and docs landing pages

## Workflow

### 1. Capture The Raw Truth

Read `references/original-skills/product-marketing-context/SKILL.md`, then run that workflow. Load its extra files only if the bundled skill instructs you to and they exist.

Capture:

- Product overview
- Target audience
- Personas
- Problems and pain
- Alternatives
- Differentiation
- Objections
- Proof gaps
- Founder beliefs
- Terminology
- Voice and language

Mark inferred claims. Do not invent customer quotes, traction, metrics, or proof.

### 2. Position The Product

Read `references/original-skills/obviously-awesome/SKILL.md`, then run that workflow. Load its reference files only as needed for the current positioning task.

Create:

- Competitive alternatives
- Unique attributes
- Value themes
- Best-fit customer segments
- Market category recommendation
- Positioning statement
- Positioning risks

Prefer a credible first category over the broadest long-term category.

### 3. Turn Positioning Into Buyer Story

Read `references/original-skills/storybrand-messaging/SKILL.md`, then run that workflow. Load its reference files only as needed for the current messaging task.

Create:

- Customer-as-hero framing
- External, internal, and philosophical problem
- Guide framing
- Simple plan
- CTA
- Success and failure stakes
- One-liner options
- Homepage narrative flow

The customer is the hero. The product is the guide.

### 4. Make The Message Stick

Read `references/original-skills/made-to-stick/SKILL.md`, then run that workflow. Load its reference files only as needed for the current sticky-message task.

Create:

- Core sticky message
- SUCCESs-style audit
- Memorable phrases
- Analogies
- Demo frames
- Lines to avoid
- Remaining proof gaps

Keep proof gaps visible. Do not let memorable language hide weak evidence.

## Output Package

Return or write a compact package with:

- Product marketing context summary
- Positioning canvas summary
- StoryBrand-style narrative
- Sticky-message layer
- 30-second pitch
- 2-minute pitch
- Homepage outline
- CTA options
- Proof gaps
- Next customer-learning questions

If the user asks for a file, write the package to a sensible project path such as:

```text
docs/marketing-strategy/
```

## Quality Rules

- Run the skills in order. Do not skip to copy before context and positioning are clear.
- Credit the original skills when presenting the workflow.
- Do not copy long passages from original skill files into the output.
- Use the bundled original skill folders unless the user asks for separately installed versions.
- Distinguish founder belief from customer evidence.
- Do not invent proof.
- Keep the category narrow enough for the first audience to understand.
- Use concrete product details over broad marketing language.
- If a companion `stop-slop` skill is available, use it on final pitch and homepage copy.

## Suggested User Prompt

```text
Use founder-messaging-skill-stack to build a marketing strategy package for this product.

Read the repo and existing marketing pages first.
Run the workflow in order:
1. product-marketing-context
2. obviously-awesome
3. storybrand-messaging
4. made-to-stick

Mark inferred claims, keep proof gaps visible, and finish with a 30-second pitch, 2-minute pitch, homepage outline, CTA options, and next customer-learning questions.
```
