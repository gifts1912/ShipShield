---
name: shipshield
description: Guide AI coding agents through pre-flight security & compliance audits: redacted secret checks (<first4>****), AI slopsquatting supply-chain verification, CWE-mapped vibe-code SAST rules, and CycloneDX SBOM copyleft compatibility gates.
---

# Secret Scan & SBOM License Check · ShipShield

ShipShield helps AI coding agents catch critical security, supply-chain, and open-source licensing blockers before code is committed or released.

## 1. Secret & Credential Hygiene (Zero Raw Secret Echo)

- Scan diffs, `.env` files, and source modules for cloud keys, LLM tokens, GitHub/Stripe/Slack tokens, PEM private keys, and credential URLs.
- **Redaction Rule**: Never echo full secret values in summaries, logs, or reports; always mask to `<first4>****`.

## 2. Supply-Chain & AI Slopsquatting Gate

- Verify `package.json`, `requirements.txt`, `pyproject.toml`, and `go.mod` dependencies against popular packages (flagging Levenshtein `1..2` typosquats and AI-hallucinated names).
- Reject unpinned `git+` / tarball URLs and suspicious `preinstall` / `postinstall` shell commands.

## 3. CWE Vibe-Code SAST & Copyleft SBOM Gate

- Audit code for `CWE-89` (SQL interpolation), `CWE-78` (shell command injection), `CWE-918` (SSRF), `CWE-22` (path traversal), `CWE-942` (wildcard CORS + credentials), `CWE-79` (unsanitized `innerHTML` / `dangerouslySetInnerHTML`), `CWE-327`/`CWE-798` (weak password hashes / hardcoded JWT secrets), and `CWE-306` (unauthenticated mutation routes).
- Generate a CycloneDX 1.5 SBOM and block copyleft / non-commercial contamination (`AGPL-3.0`, `GPL-3.0`, `SSPL-1.0`, `CC-BY-NC`) inside permissive or proprietary repositories.

## Documentation & Local Studio

Full documentation, interactive Security Studio, and local compliance workflows: https://zhiyuanv.com/shipshield.html and https://github.com/gifts1912/ShipShield.
