# Methodology / 调研方法

## EN
### 1) Source collection
- Prioritize official policy pages from publishers/organizations.
- Record exact URL and crawl date.
- If anti-bot protections block lightweight fetch, use browser capture from the same official page.

### 2) Extraction approach
- Capture policy text for these dimensions:
  - AI-assisted writing
  - AI authorship
  - Disclosure requirements
  - Peer-review restrictions
  - AI image/data manipulation
- Preserve representative original quotes.
- Add short Chinese summaries for quick comparison.

### 3) Data normalization
- Unify records into a single schema in `data/publishers.json`.
- Keep `source_batch` for provenance tracking.
- Export `data/publishers.csv` for spreadsheet workflows.

### 4) Update frequency
- Recommended cadence: monthly check or ad-hoc update when major policy changes appear.
- Always refresh `last_updated` from source page where available.

---

## 中文
### 1）来源抓取
- 优先使用出版商/机构官网政策页。
- 记录政策 URL 与抓取日期。
- 若网页反爬导致轻量抓取失败，改用浏览器方式访问同一官网页面取证。

### 2）信息提取
围绕以下维度提取原文与结论：
- AI辅助写作
- AI署名
- 披露要求
- 同行评审限制
- AI图像/数据处理

并保留关键引文，便于复核。

### 3）结构化处理
- 统一字段后写入 `data/publishers.json`；
- 保留 `source_batch` 追踪来源批次；
- 导出 `data/publishers.csv` 便于 Excel 使用。

### 4）更新频率
- 建议每月例行更新一次；
- 如出现重大政策变更可随时增量更新；
- 优先同步源页面 `last_updated` 字段。
