# infp-nb Design

## Purpose

Create a Codex skill that helps INFP-like users move from inner friction to action while protecting their creative strengths. The skill should not be a broad personality encyclopedia. It should operate like a warm creative producer: diagnose the block, protect the useful INFP asset, select an action mode, and define a small completion loop.

## Recommended Name

`infp-nb`

The display name can be `INFPnb.skills`, while the machine-readable skill name stays `infp-nb` to follow Codex skill naming rules.

## Core Design

The skill has one main file and three references:

- `SKILL.md`: trigger conditions, stance, operating loop, output template, and mode router.
- `references/infp-operator-model.md`: INFP execution assumptions, strengths, blocks, tone rules, and safety boundary.
- `references/modules.md`: fused Creative Operator playbooks.
- `references/research-distillation.md`: online research distillation and source-informed execution mechanisms.

## Fused Playbooks

The user supplied ten prior skill ideas as raw material, but the final skill should not use them as a direct menu. The skill now fuses those ideas into its own execution system:

- `Fog-to-Shape`: turn messy feelings, ideas, drafts, and options into one visible shape.
- `Meaning-to-Motion`: reconnect a task to a human reason, then draft the first move.
- `Taste-to-Version-Zero`: protect the aesthetic intention while creating a rough first version.
- `Gentle-Pressure Sprint`: create a calm 10-15 minute execution container.
- `Feedback Alchemy`: convert judgment, metrics, or criticism into craft-level signal.
- `Finish Gate`: lock scope, define release conditions, and create a handoff.
- `Expression-to-Offer`: turn personal expression into a useful artifact, product, or offer.

The skill should combine one or two playbooks per user request and produce a concrete artifact, not just advice.

## Source-Informed Mechanisms

The skill now includes research-informed mechanisms:

- `Mood Shield`: procrastination often protects mood, so reduce shame before execution.
- `If-Then Rail`: convert intention into a cue-action plan.
- `Taste Kernel`: protect one aesthetic/meaning constraint while making a rough version.
- `Exposure Ladder`: use staged showing/publishing instead of forcing full public release.
- `Autonomy Hook`: connect the action to the user's chosen value or audience.
- `Visible Trace`: require an artifact, not a vague feeling of progress.

## Output Contract

Default response:

```text
你现在卡住的不是能力，而是：<specific block>
这件事真正值得保护的是：<INFP asset>
今天不要解决整个人生，只做这个最小闭环：<one focus>

1. <5-15 minute action>
2. <5-15 minute action>
3. <5-15 minute action>

防内耗提醒：<one precise sentence>
完成定义：<clear enough-for-today condition>
```

## Scope

Included:

- procrastination
- creative blocks
- perfectionism
- feedback sensitivity
- finishing and shipping
- turning expression into artifacts or products
- quiet focus and low-shame action

Excluded:

- clinical mental-health treatment
- deterministic MBTI claims
- generic discipline coaching
- large productivity systems before a small action loop works
