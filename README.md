# Reply Classifier

Classifies inbound sales replies into a label, reason, and next step, with an editable draft reply and opt-out flag.

## What it does

A reply classifier turns an inbound response to outbound outreach into a label, a reason, and a next step. It stops a team from treating a question, a polite no, a wrong-person handoff, and an unsubscribe the same way.

## When to use

**Use when:**
- An inbound reply needs a label and next step.
- A team wants consistent handling across replies.
- A reply may contain an opt-out.
- A wrong-person or referral reply needs routing.

**Do not use when:**
- The user wants a full follow-up plan. Use `follow-up-cadence`.
- The user wants an automatic send. This drafts; a human sends.
- The message is a legal complaint or data request. Escalate.
- The user wants a new campaign. Use `cold-email-sequence`.

Trigger phrases: "classify this reply", "what should I do with this response", "prospect balas apa maksudnya", "is this a no or a maybe".

## Works with

Claude Code, OpenAI Codex, OpenCode, and any Agent Skills-compatible tool.

## Install

This is a text-only Agent Skill. It needs no API keys, scripts, or services.

| Tool | User-level install | Project-level install |
|---|---|---|
| Claude Code | `~/.claude/skills/reply-classifier` | `.claude/skills/reply-classifier` |
| OpenAI Codex | `~/.agents/skills/reply-classifier` | `.agents/skills/reply-classifier` |
| OpenCode | `~/.config/opencode/skills/reply-classifier` | `.opencode/skills/reply-classifier` |
| Other Agent Skills tools | your tool's skills directory | your project's skills directory |

### Claude Code

```bash
git clone https://github.com/Kohimedia/reply-classifier.git ~/.claude/skills/reply-classifier
```

### OpenAI Codex

```bash
git clone https://github.com/Kohimedia/reply-classifier.git ~/.agents/skills/reply-classifier
```

Older Codex builds read `~/.codex/skills/reply-classifier` instead. If Codex does not
detect the skill, enable skills in `~/.codex/config.toml`:

```toml
[features]
skills = true
```

### OpenCode

```bash
git clone https://github.com/Kohimedia/reply-classifier.git ~/.config/opencode/skills/reply-classifier
```

### Other agents

Place this folder wherever your agent loads `SKILL.md` files. The skill is
model-agnostic and follows the Agent Skills standard.

## Example

```
## Reply Classification
[Primary label, confidence, quoted evidence]

## Signals
[Ask, commitment, tone, language]

## Opt-Out Check
[None, or suppression required]

## Next Step
[One action, owner, timing]

## Suggested Reply
[Short draft, or "none — opt-out"]

## Handoff
[Cadence, human escalation, or CRM note]
```

Worked example (fictional): KedaiOps sent an outreach to Selera Nusantara. Operations manager Puan Aisyah replies: "Boleh, hantar quotation. Tapi kami nak tahu integration dengan sistem akaun kami."

Classification: interested-question, high confidence. Signals: asks for a quotation and integration detail. Opt-out: none. Next step: ask one scoping question, then quote and offer a call. Suggested reply BM: "Terima kasih Puan Aisyah. Boleh saya tahu sistem akaun yang Puan guna? Saya hantar quotation yang sesuai selepas itu." Handoff: `follow-up-cadence` after the quote.

A second reply, "Jangan email saya lagi", classifies as opt-out; the suggested reply is none, suppression is required, and no cadence follows.

## What's inside

- `SKILL.md` — the skill instructions.
- `references/sources.md` — sources used, with dates.
- `examples/example-output.md` — a worked example.
- `evals/cases.yaml` — 10 evaluation cases.

## Evaluation

This skill ships with 10 cases: 6 normal, 2 edge, 2 adversarial. See
`evals/README.md` and `evals/results/summary.md`.

Status: passed 9/10 cases (mean score 90.0) on 2026-12-06.

## Regional notes

Malaysian replies often mix BM, English, and shorthand. Read the whole message before labelling; "boleh" can be a question, a yes, or a polite deflection.

An opt-out must be honoured immediately, in any language. Record the suppression and do not route the reply to a cadence. PDPA applies to the personal data in the reply; minimise what is stored and do not paste sensitive details into a third-party model without a basis. This is not legal advice.

**Portability notes (SEA):** languages, consent norms, and regulators differ by country. Keep the taxonomy; verify local opt-out wording and rules.

## License

MIT. Maintained by Kohi Media (Kohimedia on GitHub).
