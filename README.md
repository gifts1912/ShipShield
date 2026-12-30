# Secret Scan & SBOM License Check · ShipShield

[![gifts1912/ShipShield MCP server](https://glama.ai/mcp/servers/gifts1912/ShipShield/badges/score.svg)](https://glama.ai/mcp/servers/gifts1912/ShipShield)

> **Check a project before you release it: leaked API keys, look-alike and suspicious packages, code vulnerabilities and license conflicts. Everything runs on your computer.**

![ShipShield Demo](assets/demo-shipshield-en.gif)

## Features

AI coding agents write code quickly, and leave four kinds of trouble behind: API keys in the repository, packages that do not exist or only look like the real one, request data pasted into SQL or shell commands, and GPL code inside a closed product. ShipShield looks for all four before you release. The check runs on your computer and uses no AI model. Your code is never uploaded; the plugin contacts zhiyuanv.com only about your plan, usage counts and notices.

- **One answer before release (`shipshield_scan_all`)**: checks secrets, packages, code and licenses, then gives a score from 0 to 100 and `GO` or `NO-GO`. Only critical and high findings, and secrets that would ship, block the release; the rest is listed for you to check.
- **Leaked secrets (`shipshield_audit_secrets`)**: 220+ rules taken from [gitleaks](https://github.com/gitleaks/gitleaks), plus `.env` values and passwords written in code. Looks at files, staged changes and diffs, and at git history when you ask. Provider keys keep at most their public prefix (`ghp_****`); passwords are shown as `****`. Test samples and git-ignored `.env` files are listed as notes and do not block. Add `shipshield:allow` to a line, or a path to `.shipshieldignore`, to skip it.
- **Packages (`shipshield_audit_deps_and_licenses`)**: compares names with 20,000+ widely used npm packages and the most downloaded PyPI packages to find look-alikes and names AI is known to invent; reports names that are missing from the lockfile, unpinned sources and risky install scripts. Without a lockfile, it lists the names that are not in its offline list so you can confirm them first. Names are not looked up online, so it cannot tell whether a package really exists.
- **Licenses and SBOM**: reads npm, yarn, pnpm, bun, poetry, uv and pipenv lockfiles, exports a CycloneDX 1.5 SBOM with exact versions and indirect dependencies, and flags GPL, AGPL and non-commercial licenses that clash with yours.
- **Code**: parses JavaScript, TypeScript, Vue, Python and Go and follows request data into SQL, shell, file, URL and HTML calls. Each finding names the CWE id, the parameter it came from and an example fix. It follows data within one function, so it does not replace a full security review.
- **Studio (`shipshield_open`)**: a local page in English and Chinese with all findings, the SBOM, a release certificate and a fix list to hand to your coding agent.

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

In a terminal the results are printed as text; add `--json` for JSON. The exit code is 1 when something blocks the release.

```bash
npx -y shipshield-mcp@latest scan --repo .
npx -y shipshield-mcp@latest secrets --repo . --history
npx -y shipshield-mcp@latest deps --repo . --license MIT
npx -y shipshield-mcp@latest sbom --repo . --out sbom.cdx.json
npx -y shipshield-mcp@latest certificate --repo . --write --locale en
npx -y shipshield-mcp@latest serve --open
```

### Team Git `pre-commit` & Lefthook Gate

Drop a 5-line gate into `lefthook.yml` (or `.husky/pre-commit`) to stop a commit when something blocks the release:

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
- **Free**: Every check, every finding with its fix, the score and the GO / NO-GO verdict are free, without sign-in and without a usage limit. The built-in example in the Studio is always free.
- **Pro**: exporting the release certificate and the CycloneDX SBOM file needs Pro. ¥19.9 one-time lifetime in mainland China (WeChat Pay; the payment code is shown at once and Pro unlocks on payment) or $5 one-time lifetime elsewhere (card), both. Earlier purchases remain valid forever.

## Links

- Homepage: https://zhiyuanv.com/shipshield.html
- Pricing & All Products: https://zhiyuanv.com/software.html#shipshield
- Issues & Support: https://github.com/gifts1912/ShipShield/issues
- Privacy Policy: https://zhiyuanv.com/software.html#shipshield-privacy

<!-- related-plugins:start (generated by scripts/sync-related-plugins.mjs; edit scripts/related-plugins.json instead) -->
## More plugins from Zhiyuan Vision · 同作者的其他插件

Free and paid DeepSeek Harness / VS Code / Cursor / Claude Code plugins from the same team. If this one helps, a ⭐ on its repository helps others find it. 同一团队的其他插件，觉得有用欢迎到仓库点个 ⭐。

- **[AI Notes & To-Do for Focus · NoteHandoff](https://github.com/gifts1912/ai-notes-memo-todo-agent-task-manager-notehandoff)** — AI笔记·待办·任务交接 · NoteHandoff
- **[Markdown Mindmap · Inkmap](https://github.com/gifts1912/markdown-mindmap-inkmap)** — Markdown 思维导图 · Inkmap
- **[AI Humanizer & Chinese Rewrite · PlainTone](https://github.com/gifts1912/ai-humanizer-chinese-rewrite-plaintone)** — 去AI味改写与文章润色 · PlainTone
- **[AI Slop UI Linter & WCAG Contrast · DomCraft](https://github.com/gifts1912/frontend-ui-design-linter-domcraft)** — 前端去AI味与UI规范检查 · DomCraft
- **[Git Diff Review & Split Commit · ClaimDiff](https://github.com/gifts1912/ClaimDiff)** — AI代码审查与Git拆分提交 · ClaimDiff
- **[AI Chat History & Session Handoff · WarmPass](https://github.com/gifts1912/ai-chat-history-resume-session-handoff-claude-code-codex-cursor-warmpass)** — AI 对话历史续聊与会话迁移 · WarmPass

<details>
<summary>All 64 plugins · 全部 64 个插件</summary>

- **[i18n Missing Keys & Locale Sync · GlotGrid](https://github.com/gifts1912/GlotGrid)** — 国际化漏翻检查与硬编码扫描 · GlotGrid
- **[Visual Regression & E2E Testing · ProofStage](https://github.com/gifts1912/ProofStage)** — 视觉回归测试与截图对比 · ProofStage
- **[Visual Data Pipeline & DAG Workflow · WireDag](https://github.com/gifts1912/WireDag)** — 可视化工作流与数据管道增量重跑 · WireDag
- **[Token Cost Estimate & Budget Limit · TokenLid](https://github.com/gifts1912/token-cost-budget-limit-tokenlid)** — Token费用预估与预算止损 · TokenLid
- **[Undo Delete & File Snapshot · UndoVault](https://github.com/gifts1912/undo-delete-file-snapshot-undovault)** — AI误删恢复与文件快照回滚 · UndoVault
- **[Codebase Graph & Blast Radius · ArchLens](https://github.com/gifts1912/codebase-architecture-code-graph-dependency-impact-analysis-archlens)** — 代码依赖图与改动影响分析 · ArchLens
- **[ER Diagram & SQL Migration Risk · SchemaDock](https://github.com/gifts1912/SchemaDock)** — 数据库ER图与SQL迁移风险检查 · SchemaDock
- **[Citation & Reference Checker · CiteProof](https://github.com/gifts1912/citation-reference-checker-citeproof)** — 参考文献核查与虚假引用检查 · CiteProof
- **[Duplicate Invoice & Expense Report · InvoSift](https://github.com/gifts1912/invoice-duplicate-expense-report-invosift)** — 电子发票查重与报销表 · InvoSift
- **[Thesis Defense PPT & Slides · DefenseDeck](https://github.com/gifts1912/thesis-defense-ppt-defensedeck)** — 论文答辩PPT与开题报告PPT · DefenseDeck
- **[Research Paper & PDF Translator · PaperLucid](https://github.com/gifts1912/pdf-translator-research-paper-translation-bilingual-paperlucid)** — 英文论文翻译与PDF文献翻译 · PaperLucid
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
- **[Content Repurpose & Cross-Post · CrossPost](https://github.com/gifts1912/multi-platform-content-repurpose-crosspost)** — 一稿多发与公众号转小红书 · CrossPost
- **[Banned Words & Ad Compliance · PostGuard](https://github.com/gifts1912/banned-words-ad-compliance-postguard)** — 违禁词检测与广告法极限词 · PostGuard
- **[Writing Style & Content Analytics · PenPrint](https://github.com/gifts1912/writing-style-content-analytics-penprint)** — 写作风格学习与账号复盘 · PenPrint
- **[Sponsored Script & Brief Checker · BriefCheck](https://github.com/gifts1912/sponsored-script-brief-checker-briefcheck)** — 商单脚本检查与Brief核对 · BriefCheck
- **[Video to Notes & Lecture Notes · LectureTrace](https://github.com/gifts1912/video-to-notes-lecture-notes-course-summary-lecturetrace)** — 网课笔记与视频转讲义 · LectureTrace
- **[PDF, Word, Excel & PPT Viewer · DocPeek](https://github.com/gifts1912/pdf-word-excel-ppt-docx-wps-office-document-viewer-preview-docpeek)** — Office文档预览与PDF预览 · DocPeek
- **[Image Viewer & GIF Player · PixPeek](https://github.com/gifts1912/image-photo-viewer-gif-player-psd-raw-pixpeek)** — 图片查看器与动图播放 · PixPeek
- **[Video Player & Audio Player · PlayPeek](https://github.com/gifts1912/video-audio-music-media-player-preview-playpeek)** — 视频播放器与音乐播放器 · PlayPeek
- **[Excel Data Cleaning & Pivot · SheetForge](https://github.com/gifts1912/SheetForge)** — Excel表格数据清洗与数据透视表 · SheetForge
- **[API Contract Drift & OpenAPI Mock · PactPulse](https://github.com/gifts1912/PactPulse)** — 接口调试与前后端联调 · PactPulse
- **[AI Refactor & Regression Guard · KeepFix](https://github.com/gifts1912/code-refactoring-regression-guardrail-git-bug-fix-keepfix)** — AI代码重构防回归与Bug修复保护 · KeepFix
- **[Software Copyright & Source Code · CopyReg](https://github.com/gifts1912/software-copyright-ruanzhu-copyreg)** — 软著申请材料与软著源代码整理 · CopyReg
- **[Figma to Code & Design QA · MockMend](https://github.com/gifts1912/figma-to-code-design-qa-mockmend)** — 设计稿还原度检查与Figma转代码 · MockMend
- **[PDF Binder & Bookmarks · DossierKit](https://github.com/gifts1912/pdf-binder-bookmarks-dossierkit)** — 职称评审材料组卷与PDF合并 · DossierKit
- **[Grant Proposal & Checklist · GrantProof](https://github.com/gifts1912/grant-proposal-review-grantproof)** — 基金申请书检查与形式审查 · GrantProof
- **[Research Flowchart & PPTX · ResearchMap](https://github.com/gifts1912/research-flowchart-pptx-researchmap)** — 科研技术路线图与可编辑PPT · ResearchMap
- **[Manuscript Data & Excel Check · DataProof](https://github.com/gifts1912/manuscript-data-check-dataproof)** — 论文数据核对与表文一致性检查 · DataProof
- **[Grant Budget & Justification · GrantBudget](https://github.com/gifts1912/grant-budget-calculator-grantbudget)** — 科研经费预算与预算说明 · GrantBudget
- **[Grant Number & Funding Check · GrantTrack](https://github.com/gifts1912/grant-number-funding-check-granttrack)** — 基金号核对与科研成果核验 · GrantTrack
- **[Statistics Check & P-value Review · StatProof](https://github.com/gifts1912/p-value-statistics-check-statproof)** — 论文统计复核与p值复算 · StatProof
- **[Scheduled Task Monitor · RunWatch](https://github.com/gifts1912/runwatch)** — 定时任务巡检 · RunWatch
- **[Word Mail Merge · BatchDoc](https://github.com/gifts1912/batchdoc)** — Word 批量套打 · BatchDoc
- **[Disk Space Monitor · DiskRadar](https://github.com/gifts1912/diskradar)** — 磁盘空间监控 · DiskRadar
- **[Assignment Submission Tracker · CollectCheck](https://github.com/gifts1912/collectcheck)** — 作业收交统计 · CollectCheck
- **[Manuscript Revision Review · RevisionCheck](https://github.com/gifts1912/revisioncheck)** — 论文返修核查 · RevisionCheck
- **[MCP Configuration Audit · ToolScope](https://github.com/gifts1912/toolscope)** — MCP 工具配置诊断 · ToolScope
- **[Agent Approval Inbox · ActionInbox](https://github.com/gifts1912/actioninbox)** — 智能体审批收件箱 · ActionInbox
- **[Demo Video Maker & Screen Recorder · DemoRedo](https://github.com/gifts1912/product-demo-video-maker-screen-recorder-demoredo)** — 产品演示视频制作与自动录屏 · DemoRedo
- **[Citation Impact Report · CiteFolio](https://github.com/gifts1912/citation-impact-report-citefolio)** — 论文查引与引用报告 · 引证簿 CiteFolio
- **[Next Prompt & Tab Completion · PromptWake](https://github.com/gifts1912/next-prompt-prediction-tab-completion-promptwake)** — 提示词预测与Tab补全 · PromptWake
- **[Lab Reports & Word Templates · LabReport](https://github.com/gifts1912/labreport)** — 实验报告整理与Word模板回填 · LabReport
- **[Equation Numbers & References · FormulaCheck](https://github.com/gifts1912/formulacheck)** — 公式编号与交叉引用检查 · FormulaCheck
- **[Thesis Consistency & Abstracts · ThesisSync](https://github.com/gifts1912/thesissync)** — 论文一致性检查与中英文摘要核对 · ThesisSync
- **[Mermaid to PPT & SVG · FigureBridge](https://github.com/gifts1912/figurebridge)** — Mermaid转PPT与流程图 · FigureBridge
- **[Project Defense & Code Map · ProjectDefense](https://github.com/gifts1912/projectdefense)** — 毕业设计答辩与源码核对 · ProjectDefense
- **[Reviewer Replies & Revisions · TutorReply](https://github.com/gifts1912/tutorreply)** — 盲审意见回复与论文修改说明 · TutorReply
- **[Research Code Packaging · ReproPack](https://github.com/gifts1912/repropack)** — 数学建模提交与科研代码打包 · ReproPack

</details>
<!-- related-plugins:end -->
