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
- **Try before you subscribe**: the built-in example in the Studio runs without Pro and without signing in, so you see the full scan (secrets, supply chain, CWE SAST, licenses and SBOM), the Go / No-Go gate and the certificate text first. Scanning your own code, and downloading or copying anything out, needs Pro.
- **Pro subscription with a 7-day free trial**: ShipShield's tools need Pro. Pro is a subscription: ¥3.9 / month in mainland China (WeChat Pay) or $19.9 / year elsewhere (card), renewing automatically. First-time subscribers get a 7-day free trial: you sign the WeChat auto-renewal contract or enter a card, nothing is charged that day, and the first charge comes 7 days later. Cancel during the trial and you pay nothing; cancel any time later and access lasts to the end of the paid period.
- There is no trial without an account: sign in from the Studio (`shipshield serve --open`) to subscribe. Earlier one-time purchases remain valid forever.

## Links

- Homepage: https://zhiyuanv.com/shipshield.html
- Pricing & All Products: https://zhiyuanv.com/software.html#shipshield
- Issues & Support: https://github.com/gifts1912/ShipShield/issues
- Privacy Policy: https://zhiyuanv.com/software.html#shipshield-privacy

---

## More Local-First Tools by Zhiyuan Vision

- **[AI Notes, Memo & Second Brain · NoteRecall](https://www.zhiyuanv.com/en/noterecall.html?utm_source=github_crosspromo)** ([GitHub](https://github.com/gifts1912/NoteRecall)) — Native macOS, Windows & Linux desktop app + local `stdio` MCP server. Keep plain-text Markdown notes in `~/NoteRecall` and your own LLM API keys strictly in `~/.noterecall` (zero cloud upload, GDPR / UK-GDPR / PIPEDA / PDPA friendly), with confirm-before-filing capture, per-item TODO progress, and character-verified date-cited Q&A (`brew install --cask gifts1912/tap/noterecall`).
- **[Inkmap](https://www.zhiyuanv.com/en/inkmap.html?utm_source=github_crosspromo)** ([GitHub](https://github.com/gifts1912/InkMap)) — Two-way editable Markdown mind map, logic chart & Mermaid visual canvas.
- **[ClaimDiff](https://www.zhiyuanv.com/en/claimdiff.html?utm_source=github_crosspromo)** ([GitHub](https://github.com/gifts1912/ClaimDiff)) — Feature-grouped AI git diff verification & split-commit studio.
- **[WarmPass](https://www.zhiyuanv.com/en/warmpass.html?utm_source=github_crosspromo)** ([GitHub](https://github.com/gifts1912/WarmPass)) — Cross-agent (<1,500-token) live coding session handoff across Cursor, Claude Code, Codex & Antigravity.

