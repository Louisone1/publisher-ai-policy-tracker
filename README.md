# Publisher AI Policy Tracker / 出版商AI政策追踪

Tracking AI policies of major academic publishers and publication-ethics organizations, with structured datasets and source-traceable evidence.

追踪主流学术出版商与出版伦理机构的 AI 政策，并提供可追溯来源的结构化数据集。

## Coverage / 覆盖范围

- **Publishers / 出版商**: Elsevier, Springer Nature, Wiley, Taylor & Francis, IEEE, SAGE, ACM, Cambridge University Press
- **Organizations / 机构**: COPE, STM, WAME, ICMJE, China CAST-related source

## Repository Structure / 仓库结构

- `data/publishers.json` — full merged structured dataset / 合并后的完整结构化数据
- `data/summary.md` — comparison table / 对照汇总表
- `reports/batch1-report.md` — batch 1 research notes
- `reports/batch2-report.md` — batch 2 research notes
- `reports/batch3-report.md` — batch 3 research notes
- `docs/methodology.md` — methods and normalization rules / 调研方法与标准化规则

## Data Schema / 数据字段说明

Core fields include:

- `name`: publisher/organization name
- `type`: `publisher` or `organization`
- `document_title`: policy document title (if available)
- `policy_url`: official source link
- `last_updated`: source page update time (if available)
- `crawl_date`: collection date
- `ai_writing`: policy on AI-assisted writing
- `ai_authorship`: policy on AI as author
- `disclosure`: disclosure/transparency requirements
- `peer_review`: peer-review related AI rules
- `ai_images`: policy on AI-generated/edited images
- `summary`, `key_quotes`, `notes`: concise findings and evidence context

## Usage / 使用方式

### EN
1. Browse `data/summary.md` for quick comparison.
2. Use `data/publishers.json` for analysis and downstream apps.
3. Check `reports/` and source URLs for traceability.

### 中文
1. 先看 `data/summary.md` 进行快速横向比较。
2. 使用 `data/publishers.json` 做数据分析或二次开发。
3. 结合 `reports/` 与原始链接进行复核。

## Contributing / 贡献指南

### EN
- Open an issue with the target organization and official source URL.
- Keep updates factual, source-based, and auditable.
- Submit PRs with changed records and summary updates.

### 中文
- 通过 Issue 提供目标机构与官方来源链接。
- 更新内容需基于原文、可复核、可追溯。
- 提交 PR 时同步更新结构化数据与汇总文档。

## License / 许可证

MIT License. See `LICENSE`.
