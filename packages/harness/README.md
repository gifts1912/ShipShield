# Secret Scan & SBOM License Check · ShipShield (`dsh-shipshield`)

Secret scan and SBOM license check for DeepSeek Harness. One click in the right sidebar tells you whether the project is ready to release:

- Secrets: API keys, private keys and database passwords in code, staged changes, `.env` files and git history, always masked (`ghp_****` for a provider key, `****` for a password)
- Packages: look-alike names (typosquatting), names AI is known to invent (slopsquatting), names to confirm before installing (names are compared with a local list, so it cannot tell whether a package exists), unpinned sources and risky install scripts
- Code: follows request data into SQL, shell, file and URL calls in JavaScript, TypeScript, Vue, Python and Go, with CWE ids and example fixes
- Licenses and SBOM: reads lockfiles, exports a CycloneDX 1.5 SBOM and flags GPL and AGPL conflicts

You can also ask the model to run the check in chat, or use `/shipshield`.

- Every check runs on your computer; code is not uploaded
- Every check, every finding with its fix, the score and the GO / NO-GO verdict are free, without sign-in and without a usage limit. Exporting the release certificate and the CycloneDX SBOM file needs Pro. Pro is ¥19.9 lifetime (7-day full refund) in mainland China or $5 lifetime (7-day full refund) elsewhere

Homepage: https://zhiyuanv.com/shipshield.html

To open it without a file, click “+” in the right sidebar and pick the **ShipShield** card.
