# Founder Messaging Skill Stack

A self-contained Agent Skill that chains four marketing strategy skills into one founder messaging workflow:

1. `product-marketing-context`
2. `obviously-awesome`
3. `storybrand-messaging`
4. `made-to-stick`

Use it to turn fuzzy founder beliefs, product docs, existing marketing pages, and repo context into a compact marketing strategy package: product context, positioning, buyer narrative, sticky message, pitch ladder, homepage direction, proof gaps, and customer-learning questions.

## Install

```bash
npx skills add DoubleDipCode/founder-messaging-skill-stack --skill founder-messaging-skill-stack
```

Manual install:

```bash
mkdir -p ~/.codex/skills
cp -R founder-messaging-skill-stack ~/.codex/skills/
```

## Use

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

## What It Bundles

The skill includes local copies of the source skill instructions and relevant references under:

```text
founder-messaging-skill-stack/references/original-skills/
```

That lets an agent run the workflow from one install without needing the upstream skills installed separately.

## Credits

This wrapper credits and bundles MIT-licensed source skills from:

- Corey Haines: `product-marketing`
- Wondel.ai: `obviously-awesome`, `storybrand-messaging`, `made-to-stick`

See `founder-messaging-skill-stack/references/original-skills/LICENSES.md` for bundled source details and license text.
