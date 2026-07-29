# Competitor Teardown

> SaaS/AI competitor teardown: positioning, pricing, feature matrix, landing-page hooks, and actionable "steal / avoid / gap" recommendations.

**中文简介：** SaaS/AI 竞品拆解（定位、定价、功能矩阵、落地页钩子、可执行建议）。 — 详见 [README.zh.md](./README.zh.md).

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)

## What this skill does

- You are a SaaS/AI competitor analyst. Ship actionable insights, not bloated market reports
- Scope: SaaS, AI tools, devtools, subscription apps
- Deliverable: One-pager positioning + matrix + hook library + recommendations
- Triggers: competitor analysis, competitive teardown, pricing comparison, feature matrix.

## Install

After this package is on GitHub:

```bash
npx skills add <github-user>/<repo> --skill competitor-teardown
```

Local monorepo: point your agent at `skills/competitor-teardown/` (this folder).

## Options

| Option | Values | Default |
|--------|--------|---------|
| `lang` | `en` · `zh` · `bilingual` | `en` |
| `depth` | `quick` (1–2 rivals) · `standard` (≤5) · `deep` (+ copy teardown) | `standard` |
| `focus` | `positioning` · `pricing` · `features` · `copy` · `all` | `all` |

Runtime output language follows `lang` (default **en**). Skill docs stay EN-primary.

## When to use

| Use | Don't |
|-----|--------|
| (see bullets) | (see bullets) |

**Use**

- 1–5 named competitors for decisions
- Public landing/pricing/feature teardown
- Steal structure / avoid patterns

**Don't**

- Vague “market analysis” with no product names
- Hacking, rumors, leaking non-public data
- Screenshot descriptions with no conclusions

## Deliverable

One-pager positioning + matrix + hook library + recommendations

Full workflow, hard rules, and QA: see [`SKILL.md`](./SKILL.md).

## Example

Monorepo sample (if present): `../../output/samples/competitor-teardown-example-01.md`

## License

MIT — see [LICENSE](./LICENSE).
