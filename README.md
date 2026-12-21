# Secret Scan & SBOM License Check · ShipShield

[![gifts1912/ShipShield MCP server](https://glama.ai/mcp/servers/gifts1912/ShipShield/badges/score.svg)](https://glama.ai/mcp/servers/gifts1912/ShipShield)

> **Pre-flight code security, redacted secret scanning (`<first4>****`), AI slopsquatting supply-chain gate, CWE-mapped vibe-code SAST rules, and CycloneDX 1.5 SBOM copyleft compliance — 100% locally.**

![ShipShield Demo](assets/demo-shipshield-en.gif)

## Features

AI coding agents ship features fast, but frequently introduce four release-blocking risks: leaked API keys in `.env` or source files, AI-hallucinated slopsquatting dependencies or malicious `postinstall` hooks, CWE security flaws (`CWE-89`, `CWE-78`, `CWE-918`, `CWE-22`, `CWE-942`, `CWE-79`, `CWE-327`/`CWE-798`, `CWE-306`), and copyleft/non-commercial license contamination (`AGPL-3.0`, `GPL-3.0`, `SSPL-1.0`, `CC-BY-NC`).

ShipShield runs deterministically on Node.js >= 24 with zero cloud calls and zero LLM costs:

- **Full Release Gate (`shipshield_scan_all`)**: Computes a `0..100` readiness score and `GO` / `NO-GO` gate decision across all four audit engines (`secrets`, `supply-chain`, `CWE SAST`, and `license compliance`).
- **Redacted Secret & Entropy Scanner (`shipshield_audit_secrets`)**: Pattern + Shannon entropy scan across files and git diffs for AWS, OpenAI, Anthropic, DeepSeek, GitHub, Stripe, Slack tokens, PEM private keys, and database credential URLs. **Strict Invariant**: raw secrets are always redacted to `<first4>****` and never leave your machine.
- **AI Slopsquatting & CycloneDX 1.5 SBOM Gate (`shipshield_audit_deps_and_licenses`)**: Audits `package.json`, `requirements.txt`, `pyproject.toml`, and `go.mod` for Levenshtein `1..2` typosquatting, known hallucinated packages, unpinned `git+`/tarball URLs, risky `preinstall`/`postinstall` hooks, copyleft contamination, and exports a CycloneDX 1.5 SBOM.
- **CWE Vibe-Code SAST & Readiness Certificate (`shipshield_export_certificate`)**: Detects 9 critical CWE patterns with ready-to-apply remediation diffs and generates `.shipshield/certificate.md` plus `<shipshield_brief>` for coding agents.
- **Local Security Studio (`shipshield_open`)**: Opens a `127.0.0.1` bilingual Security Studio with a 0–100 readiness meter, 4-tab audit views, remediation diffs, 1-click `?demo=1` sandbox, and agent brief export.

## Install

### DeepSeek Harness (`dsh`)

```bash
dsh plugin --profile web add dsh-shipshield
```

### Claude Code / Codex / Cursor / Antigravity (CLI + MCP)

```bash
npx -y shipshield-mcp@latest install --hosts claude-code
npx -y shipshield-mcp@latest install --hosts codex
npx -y shipshield-mcp@latest install --hosts cursor
npx -y shipshield-mcp@latest install --hosts antigravity
```

### VS Code / Cursor / Windsurf / TRAE

Install **Secret Scan & SBOM License Check · ShipShield** (`inkmap.shipshield-vscode`) from the [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=inkmap.shipshield-vscode) or [Open VSX](https://open-vsx.org/extension/inkmap/shipshield-vscode).

### ChatGPT & OpenAI Codex (Universal Agent Plugin & GitHub Marketplace)

- **ChatGPT Web & Desktop (`chatgpt.com/plugins`)**: Download [`shipshield-chatgpt-plugin.zip`](https://github.com/gifts1912/ShipShield/releases/latest/download/shipshield-chatgpt-plugin.zip) and upload it via **Add → Upload plugin archive**.
- **Codex CLI & GitHub Marketplace**:

```bash
codex plugin marketplace add gifts1912/ShipShield
```

## Example

Run a full pre-flight gate scan, redacted secret audit, supply-chain + CycloneDX SBOM check, or launch the local Security Studio from the CLI:

```bash
npx -y shipshield-mcp@latest scan --repo .
npx -y shipshield-mcp@latest secrets --repo .
npx -y shipshield-mcp@latest deps --repo . --license MIT
npx -y shipshield-mcp@latest certificate --repo . --write --locale en
npx -y shipshield-mcp@latest serve --open
```

### Team Git `pre-commit` & Lefthook Gate

Drop a 5-line gate into `lefthook.yml` (or `.husky/pre-commit`) so every teammate automatically blocks leaked secrets, hallucinated packages, and copyleft dependencies before pushing:

```yaml
pre-commit:
  commands:
    shipshield:
      run: npx -y shipshield-mcp@latest scan --repo .
```

```bash
# .husky/pre-commit
npx -y shipshield-mcp@latest scan --repo .
```

## Configuration

Add ShipShield directly to any MCP client (`mcp.json` / `.cursor/mcp.json` / `.mcp.json`):

```json
{
  "mcpServers": {
    "shipshield": {
      "command": "npx",
      "args": ["-y", "shipshield-mcp@latest", "mcp"]
    }
  }
}
```

Optional environment variables:

- `SHIPSHIELD_HOME`: Overrides local state directory (default `~/.shipshield`).
- `SHIPSHIELD_LOCALE`: Forces UI and certificate output language (`zh` or `en`).
- `SHIPSHIELD_NO_BROWSER=1`: Disables auto-opening the browser when `shipshield serve` starts.

## Pricing & Privacy

- **100% Local**: Zero source code uploaded to external servers, zero raw secrets echoed or stored unredacted.
- **Free for your first 5 codebases**: no sign-in needed. Scans, audits and the certificate for the same codebase within two hours are one use. The built-in example in the Studio never counts and stays free.
- **Pro**: once the free uses are used up, new code needs Pro. ¥19.9 one-time lifetime in mainland China (WeChat Pay; the payment code is shown at once and Pro unlocks on payment) or $5 one-time lifetime elsewhere (card), both with a 7-day full refund. Earlier purchases remain valid forever.

## Links

- Homepage: https://zhiyuanv.com/shipshield.html
- Pricing & All Products: https://zhiyuanv.com/software.html#shipshield
- Issues & Support: https://github.com/gifts1912/ShipShield/issues
- Privacy Policy: https://zhiyuanv.com/software.html#shipshield-privacy

<!-- related-plugins:start (generated by scripts/sync-related-plugins.mjs; edit scripts/related-plugins.json instead) -->
## More plugins from Zhiyuan Vision · 同作者的其他插件

Free and paid DeepSeek Harness / VS Code / Cursor / Claude Code plugins from the same team. If this one helps, a ⭐ on its repository helps others find it. 同一团队的其他插件，觉得有用欢迎到仓库点个 ⭐。

- **[AI Notes & Agent Task Manager · NoteHandoff](https://github.com/gifts1912/ai-notes-memo-todo-agent-task-manager-notehandoff)** — 程序员AI笔记与Agent任务管理·NoteHandoff
- **[Markdown Mindmap · Inkmap](https://github.com/gifts1912/markdown-mindmap-inkmap)** — Markdown 思维导图 · Inkmap
- **[AI Humanizer & Chinese Rewrite · PlainTone](https://github.com/gifts1912/ai-humanizer-chinese-rewrite-plaintone)** — 去AI味改写与文章润色 · PlainTone
- **[AI Slop UI Linter & WCAG Contrast · DomCraft](https://github.com/gifts1912/frontend-ui-design-linter-domcraft)** — 前端去AI味与UI规范检查 · DomCraft
- **[Git Diff Review & Split Commit · ClaimDiff](https://github.com/gifts1912/ClaimDiff)** — AI代码审查与Git拆分提交 · ClaimDiff
- **[AI Chat History & Session Handoff · WarmPass](https://github.com/gifts1912/ai-chat-history-resume-session-handoff-claude-code-codex-cursor-warmpass)** — AI 对话历史续聊与会话迁移 · WarmPass

<details>
<summary>All 31 plugins · 全部 31 个插件</summary>

- **[i18n Missing Keys & Locale Sync · GlotGrid](https://github.com/gifts1912/GlotGrid)** — 国际化漏翻检查与硬编码扫描 · GlotGrid
- **[Visual Regression & E2E Testing · ProofStage](https://github.com/gifts1912/ProofStage)** — 视觉回归测试与截图对比 · ProofStage
- **[Visual Data Pipeline & DAG Workflow · WireDag](https://github.com/gifts1912/WireDag)** — 可视化工作流与数据管道增量重跑 · WireDag
- **[Token Cost Estimate & Budget Limit · TokenLid](https://github.com/gifts1912/token-cost-budget-limit-tokenlid)** — Token费用预估与预算止损 · TokenLid
- **[Undo Delete & File Snapshot · UndoVault](https://github.com/gifts1912/undo-delete-file-snapshot-undovault)** — AI误删恢复与文件快照回滚 · UndoVault
- **[Codebase Graph & Blast Radius · ArchLens](https://github.com/gifts1912/codebase-architecture-code-graph-dependency-impact-analysis-archlens)** — 代码依赖图与改动影响分析 · ArchLens
- **[ER Diagram & SQL Migration Risk · SchemaDock](https://github.com/gifts1912/SchemaDock)** — 数据库ER图与SQL迁移风险检查 · SchemaDock
- **[Citation & Reference Checker · CiteProof](https://github.com/gifts1912/citation-reference-checker-citeproof)** — 参考文献核查与虚假引用检查 · CiteProof
- **[Duplicate Invoice & Expense Report · InvoSift](https://github.com/gifts1912/invoice-duplicate-expense-report-invosift)** — 电子发票查重与报销表 · InvoSift
- **[AIGC Check & AI Detector · AigcCheck](https://github.com/gifts1912/aigc-check-ai-detector-aigccheck)** — 论文AI率自查与论文改写 · AigcCheck
- **[Thesis Defense PPT & Slides · DefenseDeck](https://github.com/gifts1912/thesis-defense-ppt-defensedeck)** — 论文答辩PPT与开题报告PPT · DefenseDeck
- **[Journal Figure & Three-Line Table · PaperPlot](https://github.com/gifts1912/scientific-figure-three-line-table-paperplot)** — 论文作图与三线表 · PaperPlot
- **[Thesis Format & Word Template · ThesisFit](https://github.com/gifts1912/thesis-format-word-template-thesisfit)** — 毕业论文排版与论文格式调整 · ThesisFit
- **[Resume Optimizer & JD Match · CVTailor](https://github.com/gifts1912/resume-optimizer-jd-match-cvtailor)** — 简历优化与JD岗位匹配 · CVTailor
- **[Payslip Generator & Payroll Split · PaySlice](https://github.com/gifts1912/payslip-payroll-split-payslice)** — 工资条拆分与工资表加密 · PaySlice
- **[Exam Paper Maker & Quiz Builder · ExamPress](https://github.com/gifts1912/exam-paper-quiz-builder-exampress)** — 试卷排版与题库组卷 · ExamPress
- **[Official Document Format & Gongwen · RedMast](https://github.com/gifts1912/gongwen-official-document-format-redmast)** — 公文排版与公文格式检查 · RedMast
- **[Tender Compliance & Bid Checker · BidMatch](https://github.com/gifts1912/tender-bid-checker-bidmatch)** — 标书检查与投标文件响应核对 · BidMatch
- **[Grade Analysis & Student Comments · GradeNote](https://github.com/gifts1912/grade-analysis-student-comments-gradenote)** — 成绩分析与学生评语生成 · GradeNote
- **[Shenlun Essay Grading & Feedback · ScoreLens](https://github.com/gifts1912/shenlun-essay-grading-scorelens)** — 申论批改与采分点分析 · ScoreLens
- **[WeChat Markdown & Article Format · WeLayout](https://github.com/gifts1912/wechat-markdown-article-format-welayout)** — 公众号排版与Markdown转公众号 · WeLayout
- **[Excel Data Cleaning & Pivot · SheetForge](https://github.com/gifts1912/SheetForge)** — Excel表格数据清洗与数据透视表 · SheetForge
- **[API Contract Drift & OpenAPI Mock · PactPulse](https://github.com/gifts1912/PactPulse)** — 接口调试与前后端联调 · PactPulse
- **[AI Refactor & Regression Guard · KeepFix](https://github.com/gifts1912/code-refactoring-regression-guardrail-git-bug-fix-keepfix)** — AI代码重构防回归与Bug修复保护 · KeepFix
- **[Software Copyright & Source Code · CopyReg](https://github.com/gifts1912/software-copyright-ruanzhu-copyreg)** — 软著申请材料与软著源代码整理 · CopyReg

</details>
<!-- related-plugins:end -->
