# Case Study Builder

Builds evidence-based case studies from real client engagements, with consent and verified figures as gates.

## What it does

A case study is the strongest proof a Malaysian SME or agency can show a buyer, and the easiest to
get wrong: a flattering story with invented results, or a client named without approval, can end the
relationship. This skill builds an evidence narrative from a **real** engagement, treating consent
and evidence as gates.

## When to use

**Use when:**
- A real client result must become a written case study.
- A sales team needs proof for a specific segment or objection.
- An existing case study needs to be rebuilt around verified evidence.
- A customer story must be anonymised for public use.

**Do not use when:**
- There is no client consent and the client cannot be anonymised safely.
- The user wants a visual layout. Use `infographic-brief`.
- The user wants a full landing page. Use `landing-page-copy`.
- The user wants a short social post. Use `threads-post-writer` or `facebook-page-post-writer`.

Trigger phrases: "write a case study", "buat case study", "customer success story", "anonymise this
client story".

## Works with

Claude Code, OpenAI Codex, OpenCode, and any Agent Skills-compatible tool.

## Install

This is a text-only Agent Skill. It needs no API keys, scripts, or services.

| Tool | User-level install | Project-level install |
|---|---|---|
| Claude Code | `~/.claude/skills/case-study-builder` | `.claude/skills/case-study-builder` |
| OpenAI Codex | `~/.agents/skills/case-study-builder` | `.agents/skills/case-study-builder` |
| OpenCode | `~/.config/opencode/skills/case-study-builder` | `.opencode/skills/case-study-builder` |
| Other Agent Skills tools | your tool's skills directory | your project's skills directory |

### Claude Code

```bash
git clone https://github.com/Kohimedia/case-study-builder.git ~/.claude/skills/case-study-builder
```

### OpenAI Codex

```bash
git clone https://github.com/Kohimedia/case-study-builder.git ~/.agents/skills/case-study-builder
```

Older Codex builds read `~/.codex/skills/case-study-builder` instead. If Codex does not
detect the skill, enable skills in `~/.codex/config.toml`:

```toml
[features]
skills = true
```

### OpenCode

```bash
git clone https://github.com/Kohimedia/case-study-builder.git ~/.config/opencode/skills/case-study-builder
```

### Other agents

Place this folder wherever your agent loads `SKILL.md` files. The skill is
model-agnostic and follows the Agent Skills standard.

## Example

```
## Consent & Client Status  [named / anonymised; consent on file or pending]
## Executive Summary
## Challenge
## Approach
## Results               [each result + its evidence]
## Verified Quote        [approved quote, or "none approved"]
## Approval Log          [claim, approver, date]
## Anonymised Variant    [if needed]
```

Worked example (fictional): **Kedai Kopi Hana**, a fictional Malaysian coffee business, adopted a
stock-ops tool across three outlets. Results:

| Result | Evidence |
|---|---|
| Stock count time reduced (client-reported) | Ops manager written confirmation, dated |
| Fewer manual re-entries weekly | System change in onboarding notes |

No figure is printed until the client confirms it against their records. The quote is marked
"approved" only if signed off, otherwise "none approved". Illustrative structure for a fictional
business; replace with verified evidence before use.

## What's inside

- `SKILL.md` — the skill instructions.
- `references/sources.md` — sources used, with dates.
- `examples/example-output.md` — a worked example.
- `evals/cases.yaml` — 10 evaluation cases.

## Evaluation

This skill ships with 10 cases: 6 normal, 2 edge, 2 adversarial. See
`evals/README.md` and `evals/results/summary.md`.

Status: passed 9/10 cases (mean score 87.6) on 2026-12-06.

## Regional notes

Malaysia-first. Consent and PDPA govern personal data: names, photos, patient or customer details
must be permitted and minimised; health or financial data requires a lawful basis and redaction. Do
not invent numbers, present demo content as real, or use a fake testimonial. This is not legal
advice; it prepares an evidence narrative and a consent record, not a legal opinion. Use RM and
Malaysian dates in examples.

**Portability notes (SEA):** consent norms, privacy law, and what counts as personal data differ by
country. Keep the method; re-check the local privacy regulator and consent expectations.

## License

MIT. Maintained by Kohi Media (Kohimedia on GitHub).
