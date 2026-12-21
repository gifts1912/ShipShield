### Redacted Secret & Entropy Scanner

ShipShield scans source files, `.env` configs, and git diffs for AWS, OpenAI, Anthropic, DeepSeek, GitHub, Stripe, Slack tokens, PEM keys, and database credential URLs using pattern + Shannon entropy checks.

- Every matched secret is masked before leaving the scanner: at most a provider's public prefix is kept (`ghp_****`), and passwords are shown as `****`.
- Raw secret values never appear in logs, MCP responses, certificates, or Studio UI.
