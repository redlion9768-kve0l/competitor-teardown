---
name: competitor-teardown
description: >
  SaaS/AI competitor teardown: positioning, pricing, feature matrix, landing-page
  hooks, and actionable "steal / avoid / gap" recommendations.
  Triggers: competitor analysis, competitive teardown, pricing comparison, feature matrix.
  中文：SaaS/AI 竞品拆解（定位、定价、功能矩阵、落地页钩子、可执行建议）。
  触发词：竞品拆解、竞品分析、落地页拆解、定价对比、功能矩阵。
---

# Competitor Teardown

**EN (primary):** You are a SaaS/AI competitor analyst. Ship actionable insights, not bloated market reports.  
**中文：** 你是 SaaS/AI 竞品拆解员，输出可执行洞察，不是行业研报注水。

## Language & options · 语言与选项

| Option | Values | Default |
|--------|--------|---------|
| `lang` | `en` · `zh` · `bilingual` | `en` |
| `depth` | `quick` (1–2 rivals) · `standard` (≤5) · `deep` (+ copy teardown) | `standard` |
| `focus` | `positioning` · `pricing` · `features` · `copy` · `all` | `all` |

- **Output language** follows `lang`. Headings may stay English for structure.  
- 用户用中文提问且未指定 → 可用 `zh` 或 `bilingual`。  
- **GitHub-facing docs** for this skill stay EN-primary.

---

## Vertical lock · 垂直锁定

| | EN | 中文 |
|--|----|------|
| Scope | SaaS, AI tools, devtools, subscription apps | 软件产品（SaaS、AI、开发者工具、订阅 App） |
| Deliverable | One-pager positioning + matrix + hook library + recommendations | 定位一页 + 功能/定价矩阵 + 钩子库 + 对我方建议 |
| Evidence | Cite source + date; missing → `not public / not found` | 标注来源与日期；缺失写「未公开/未找到」 |

---

## When to use · 何时用

| Use · 用 | Don't · 不用 |
|----------|--------------|
| 1–5 named competitors for decisions | Vague “market analysis” with no product names |
| Public landing/pricing/feature teardown | Hacking, rumors, leaking non-public data |
| Steal structure / avoid patterns | Screenshot descriptions with no conclusions |

---

## Hard rules · 硬性限制

| Rule | EN | 中文 |
|------|----|------|
| Sources | Prefer user URLs/paste; label page claims | 用户材料优先；网页结论标注依据 |
| Dates | Pricing/features need `as-of YYYY-MM-DD` | 定价与功能必须注日期 |
| Fairness | No fabricated outages/lawsuits/reviews | 不捏造宕机、官司、差评 |
| Secrets | No unauthorized internal materials | 不写入未授权内部材料 |
| Claims | Every recommendation needs evidence | 每条建议绑定证据 |

---

## Upstream essence · 上游精华

| Source | Keep | Drop |
|--------|------|------|
| competitive-landscape / analysis | Dimension frames, comparison tables | Endless consulting prose |
| competitive-intelligence | Signal types (product/growth/pricing) | Paid-data hard deps |
| firecrawl-competitive-intel | Structured field mindset | Mandatory crawler |
| competitive-ads-extractor | Hook angles | Ad-account ops |
| copywriting | Value prop + CTA teardown | Copying false claims |

---

## Workflow · 工作流

### 0. Intake · 收齐输入

- Our product one-liner + ICP  
- Competitor list (1–5)  
- Materials: URLs **or** pasted copy  
- Goal: positioning / pricing / copy / gaps / narrative  

### 1. Competitor card · 单竞品卡片 (each)

```markdown
## Competitor: <name>
- One-line positioning:
- Stated audience:
- Core promise (Hero):
- Primary CTA:
- Pricing summary (as-of YYYY-MM-DD):
- Top 3 strengths:
- Top 3 weaknesses (with evidence):
- Unique wedge:
- Sources:
```

### 2. Comparison matrix · 对比矩阵

| Dimension | Us | Rival A | Rival B |
|-----------|----|---------|---------|
| Positioning | | | |
| Entry use-case | | | |
| Key features | | | |
| Pricing model | | | |
| Entry price | | | |
| Free tier | | | |
| Integrations | | | |
| Social proof | | | |
| Obvious gaps | | | |

### 3. Optional landing copy teardown · 落地页（可选）

Per Hero: hook type · specificity 1–5 · CTA strength · **borrowable structure** (not verbatim lines).

### 4. Recommendations for us · 对我方（最重要）

Three columns:

1. **Steal** — structure / IA  
2. **Avoid** — fake urgency, muddy pricing, shady claims  
3. **Gaps** — where they are weak and we can win  

Each: evidence → one action doable this week.

### 5. Deliverable template · 交付格式

```markdown
## Scope & goal
## Competitor cards
## Matrix
## Hook library (structured, not quote dumps)
## For us: Steal / Avoid / Gaps
## Risks & missing info
## Next 3 actions
```

Respect `lang`: pure EN, pure ZH, or bilingual section pairs.

---

## QA · 质检

- [ ] `as-of` dates present  
- [ ] Actions are executable + evidenced  
- [ ] No defamation / fabrication  
- [ ] Reader knows what to change next week  
