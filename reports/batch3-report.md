# 第三批一手调研报告（COPE / STM / WAME / 中国科协 / ICMJE）

- 抓取日期：2026-02-10
- 任务要求：优先使用 `web_fetch` 抓取官网原文；中文来源同步尝试。

## 结果总览

已完成 5 家机构政策梳理，并输出结构化 JSON：
`/Users/louis/.openclaw/workspace/output/gzh-0212-ai-policy/primary-research/batch3-cope-stm-wame-china-icmje.json`

## 逐项结论（摘要）

## 1) COPE
- 文档：**Authorship and AI tools (COPE position)**
- 链接：https://publicationethics.org/guidance/cope-position/authorship-and-ai-tools
- 日期：Last reviewed **13 February 2023**
- 关键立场：
  - AI 工具不能作为作者；
  - 作者如使用 AI，必须在方法/同类部分披露使用方式和工具；
  - 人类作者对全文负责。
- 关键引文：
  - “AI tools cannot be listed as an author of a paper.”
  - “Authors who use AI tools ... must be transparent in disclosing ... how the AI tool was used and which tool was used.”

> 说明：COPE 站点对 `web_fetch` 返回 Cloudflare 403。为保证“访问官网原文”，改用浏览器工具打开官网页面并提取原文段落。

## 2) STM Association
- 文档：**Global Publishing and Journalism Organizations Unite to Release Comprehensive Global Principles for Artificial Intelligence (AI)**
- 链接：https://stm-assoc.org/global-publishing-and-journalism-organizations-unite-to-release-comprehensive-global-principles-for-artificial-intelligence-ai/
- 日期：**Sep 6, 2023**
- 关键立场：
  - 发布全球 AI 原则，强调在伦理与问责框架下创新；
  - 强调知识产权保护、透明度、可归属与内容质量。
- 关键引文：
  - “Global Principles provide guidance ... within an ethical and accountable framework.”
  - “Provide granular transparency ... where their content is included in training datasets.”

## 3) WAME
- 文档：**Chatbots, Generative AI, and Scholarly Manuscripts**
- 链接：https://wame.org/page3.php?id=106
- 日期：Revised **May 31, 2023**
- 关键立场：
  - Chatbot 不能署名作者；
  - 作者必须披露 AI 使用细节；
  - 作者对准确性、抄袭与引文完整性负责；
  - 审稿/编辑场景需关注保密与工具治理。
- 关键引文：
  - “WAME Recommendation 1: Chatbots cannot be authors.”
  - “the full prompt ... time and date ... AI tool ... version, should be provided.”

## 4) 中国科协 / 中国科技期刊
- 文档：**中国科协办公厅关于印发《中国科学技术协会主管期刊管理办法（试行）》的通知**
- 链接：https://www.cast.org.cn/xw/tzgg/KJCX/art/2025/art_29b90928be024e7c84a8b623b83d00cd.html
- 日期：**2025年9月28日**
- 关键立场：
  - 将 AI 技术应用纳入期刊治理新趋势管理；
  - 强化科研诚信、学术伦理、三审三校、保密审查与流程可追溯。
- 关键引文：
  - “应对...人工智能技术应用等新趋势，强化学风建设与信息安全保障。”
  - “严格执行‘三审三校’...学术伦理和科研诚信...内容把关制度。”

> 说明：已检索并尝试抓取《学术出版中AIGC使用边界指南2.0》相关来源，部分链接抓取不稳定/失败；本批使用可稳定抓取的中国科协官网正式规范文件作为中文权威依据。

## 5) ICMJE
- 文档：**Recommendations – AI sections (Authors/Reviewers/Editors)**
- 主链接（作者部分）：https://www.icmje.org/recommendations/browse/artificial-intelligence/ai-use-by-authors.html
- 日期：Recommendations 总览页显示 **Updated January 2026**
- 关键立场：
  - AI/Chatbot 不能署名作者；
  - 作者投稿时需披露 AI 使用并说明用法；
  - 审稿人和编辑使用 AI 时需遵守保密与期刊政策。
- 关键引文：
  - “Chatbots ... should not be listed as authors...”
  - “the journal should require authors to disclose at submission whether they used AI-assisted technologies...”

## 方法与限制说明

- 已尽量按要求使用 `web_fetch` 对官网原文抓取。
- 例外：COPE 官方站对抓取请求触发 Cloudflare（403），故补充使用浏览器工具访问同一官网页面并抽取原文，确保非记忆性引用。
- STM 某些文档页受会员权限限制，仅能抓取公开摘要页；已优先采用可公开访问且具政策性内容的官方声明页。

---
如需，我可以下一步把这 5 条再统一“字段风格”（比如把 `last_updated` 全改为 `YYYY-MM-DD`）并补一个“证据片段索引表（quote → URL + section）”。
