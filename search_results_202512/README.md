# TCO 光伏太阳能电池文献检索结果（2015-2026）

- **检索源**：OpenAlex（英文期刊论文，复杂Boolean查询）
- **检索时间**：2026-12-18
- **文献总数**：10,980
- **严格匹配**（material + application + transmittance OR conductivity）：441
- **宽泛匹配**（material + application only）：10,539
- **已下载 PDF**：3,094 篇（本地存储，~9.3 GB，未上传）
- **下载失败**（有链接但被反爬/超时）：5,103 篇
- **无免费拷贝**（closed access）：2,783 篇

## literature.csv 列说明
| 列 | 说明 |
|---|---|
| title | 论文标题 |
| authors | 作者 |
| year | 发表年份 |
| journal | 期刊名 |
| doi | DOI |
| oa_status | 开放获取类型（gold/hybrid/green/diamond/bronze/closed）|
| is_oa | 是否开放获取（yes/no）|
| download_status | downloaded / failed / no_free_copy |
| local_pdf | 本地 PDF 文件路径（downloaded 时有值）|
| free_pdf_source | PDF 来源（unpaywall/openalex等）|
| free_pdf_url | 免费 PDF 链接（如有）|
| journal_url | 文章 DOI 链接 |
| journal_homepage | 期刊官网 |
| abstract | 摘要 |
| keywords | 关键词（OpenAlex自动提取，分号分隔）|
| match_tier | strict（高效精准）= 材料+应用+透光/导电；broad = 材料+应用 |

## 本地文件
- `oa_pdfs/`：已下载的 3,094 篇 PDF（9.3 GB）
- `literature.csv`：主产物清单（18 MB）
- `run_full.log`：运行日志
