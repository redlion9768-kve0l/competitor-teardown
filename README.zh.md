# SaaS/AI 竞品拆解（定位、定价、功能矩阵、落地页钩子、可执行建议）

> SaaS/AI 竞品拆解（定位、定价、功能矩阵、落地页钩子、可执行建议）。

**English：** SaaS/AI competitor teardown: positioning, pricing, feature matrix, landing-page hooks, and actionable "steal / avoid / gap" recommendations. — 主文档见 [README.md](./README.md).

## 这个 skill 做什么

- 你是 SaaS/AI 竞品拆解员，输出可执行洞察，不是行业研报注水
- 范围：软件产品（SaaS、AI、开发者工具、订阅 App）
- 交付：定位一页 + 功能/定价矩阵 + 钩子库 + 对我方建议
- 触发词：competitor analysis, competitive teardown, pricing comparison, feature matrix.

## 安装

上传到 GitHub 后：

```bash
npx skills add <github-user>/<repo> --skill competitor-teardown
```

本地 monorepo：让 Agent 读取 `skills/competitor-teardown/`（本目录）。

## 选项

| 选项 | 取值 | 默认 |
|--------|--------|---------|
| `lang` | `en` · `zh` · `bilingual` | `en` |
| `depth` | `quick` (1–2 rivals) · `standard` (≤5) · `deep` (+ copy teardown) | `standard` |
| `focus` | `positioning` · `pricing` · `features` · `copy` · `all` | `all` |

运行时输出语言跟随 `lang`（默认 **en**）。公开文档仍以英文 README 为主。

## 何时用

**用**

- 1–5 named competitors for decisions
- Public landing/pricing/feature teardown
- Steal structure / avoid patterns

**不用**

- Vague “market analysis” with no product names
- Hacking, rumors, leaking non-public data
- Screenshot descriptions with no conclusions

## 交付物

定位一页 + 功能/定价矩阵 + 钩子库 + 对我方建议

完整工作流、硬性限制与质检见 [`SKILL.md`](./SKILL.md)。

## 示例

若 monorepo 中有样例：`../../output/samples/competitor-teardown-example-01.md`

## 许可

MIT — 见 [LICENSE](./LICENSE)。
