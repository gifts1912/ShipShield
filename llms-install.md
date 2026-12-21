# Secret Scan & SBOM License Check · ShipShield — One-Click MCP Installation Guide (`llms-install.md`)

ShipShield (`shipshield-mcp`) is a 100% local Node.js (>= 24) MCP server and pre-flight release security Studio. It performs deterministic regex + Shannon entropy secret scanning (values always masked: provider prefix at most, passwords fully hidden), AI slopsquatting / Levenshtein typosquatting & lifecycle hook checks, CWE-mapped vibe-code SAST rules (`CWE-89`, `CWE-78`, `CWE-918`, `CWE-22`, `CWE-942`, `CWE-79`, `CWE-327`, `CWE-798`, `CWE-306`), and CycloneDX 1.5 SBOM copyleft license compliance checks. **Zero cloud calls, zero telemetry on source code, and zero API keys required.**

## MCP Configuration (`cline_mcp_settings.json` / `mcp.json`)

Add the following entry under `"mcpServers"`:

```json
{
  "mcpServers": {
    "shipshield": {
      "command": "npx",
      "args": ["-y", "shipshield-mcp@latest", "mcp"],
      "disabled": false,
      "autoApprove": [
        "shipshield_scan_all",
        "shipshield_audit_secrets",
        "shipshield_audit_deps_and_licenses",
        "shipshield_export_certificate",
        "shipshield_open"
      ]
    }
  }
}
```

## Verification

1. Ensure Node.js 24+ (`node -v`) and `npx` are available on the user's `PATH`.
2. Once connected over `stdio`, ShipShield exposes `shipshield_scan_all`, `shipshield_audit_secrets`, `shipshield_audit_deps_and_licenses`, `shipshield_export_certificate`, and `shipshield_open`.
