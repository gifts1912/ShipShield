# Secret Scan & SBOM License Check · ShipShield

Check a project before you release it: leaked API keys, look-alike and suspicious packages, code vulnerabilities and license conflicts. Works in VS Code, Cursor, Windsurf, TRAE, Claude Code, Codex, DeepSeek Harness and Antigravity. Every check runs on your computer.

## Features

- **Secrets**: 220+ rules for API keys, plus private keys, database passwords and `.env` values, in files, staged changes and git history. Provider keys keep at most their public prefix (`ghp_****`); passwords are shown as `****`.
- **Packages**: look-alike names, names AI is known to invent, names to confirm before installing (names are compared with a local list, so it cannot tell whether a package exists), unpinned sources and risky install scripts.
- **Code**: follows request data into SQL, shell, file and URL calls in JavaScript, TypeScript, Vue, Python and Go, with CWE ids and example fixes.
- **Licenses and SBOM**: reads npm, yarn, pnpm, bun, poetry, uv and pipenv lockfiles, exports a CycloneDX 1.5 SBOM and flags GPL and AGPL conflicts.
- Every check, every finding and the GO / NO-GO verdict are free, without sign-in and without a usage limit. Exporting the release certificate and the SBOM file needs Pro, a one-time purchase: ¥19.9 lifetime in mainland China (WeChat Pay) or $5 lifetime elsewhere (card), both with a 7-day full refund.

Homepage: https://zhiyuanv.com/shipshield.html
