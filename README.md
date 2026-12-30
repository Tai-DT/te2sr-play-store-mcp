# TE2SR Play Store & App Store Release MCP Server

[![Add to Claude](https://img.shields.io/badge/Add_to-Claude-D97757?style=for-the-badge&logo=claude&logoColor=white)](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=TE2SR&connectorUrl=https%3A%2F%2Fte2sr.com%2Fmcp)
[![MCP Server Docs](https://img.shields.io/badge/Docs-te2sr.com%2Ftools%2Fmcp--server-2563EB?style=for-the-badge)](https://te2sr.com/tools/mcp-server)
[![License: MIT](https://img.shields.io/badge/License-MIT-10B981?style=for-the-badge)](LICENSE)
[![Official MCP Registry](https://img.shields.io/badge/MCP_Registry-com.te2sr%2Fplay--store--release-111827?style=for-the-badge)](https://registry.modelcontextprotocol.io/v0/servers?search=com.te2sr/play-store-release)
[![skills.sh](https://img.shields.io/badge/skills.sh-te2sr--store--release-0EA5E9?style=for-the-badge)](https://www.skills.sh/Tai-DT/te2sr-play-store-mcp/te2sr-store-release)
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-tai-dt-te2sr-play-store-mcp-48bb3b89/badge.svg)](https://www.tensorblock.co/mcp/servers/github-tai-dt-te2sr-play-store-mcp-48bb3b89)


Public, read-only **Streamable HTTP Model Context Protocol (MCP)** server and Agent Skill for Android, Flutter, React Native, and iOS developers preparing Google Play Console and Apple App Store Connect releases.

- **Remote MCP Endpoint:** `https://te2sr.com/mcp` (Zero authentication, zero PII, read-only)
- **MCP Server Card (SEP-1649):** `https://te2sr.com/.well-known/mcp/server-card.json`
- **Documentation & Free Embeddable Badges:** [https://te2sr.com/tools/mcp-server](https://te2sr.com/tools/mcp-server)

---

## Quick Connect

### Claude (Custom Connector)
Click **[Add to Claude](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=TE2SR&connectorUrl=https%3A%2F%2Fte2sr.com%2Fmcp)** or add `https://te2sr.com/mcp` under **Settings → Connectors → Add Custom Connector**.

### Cursor / Windsurf (`.cursor/mcp.json`)
```json
{
  "mcpServers": {
    "te2sr": {
      "url": "https://te2sr.com/mcp"
    }
  }
}
```

### VS Code (`.vscode/mcp.json`)
```json
{
  "servers": {
    "te2sr": {
      "type": "http",
      "url": "https://te2sr.com/mcp"
    }
  }
}
```

### Agent Skill (`skills.sh`)
```bash
npx skills add Tai-DT/te2sr-play-store-mcp
```

---

## Read-Only MCP Tools

| Tool | Purpose |
| :--- | :--- |
| `validate_screenshot_dimensions` | Checks Google Play phone/tablet (`320–3840 px`, `≤ 2.3:1`), mandatory **April 2027 foldable ratios (`1:1`, `4:3`, `10:16`)**, feature graphic (`1024×500`), and exact Apple iPhone/iPad & `1024×1024` alpha rules. |
| `calculate_closed_testing_timeline` | Calculates exact Day-14 end date, Day-15 UTC safety buffer Apply date, recommended mid-test bug-fix window, and expected review ETA. |
| `lint_production_questionnaire` | Scores 3-part Google Play Production Access Questionnaire drafts (0–100) and flags common *"More testing required"* red flags. |
| `search_store_guides` | Searches curated EN/VI field guides (16 KB page size, Target API 36, R8, Data safety, Account deletion, Flutter/RN, TestFlight, ITMS-91053) with direct `.md` URLs. |
| `list_services_and_pricing` | Returns live TE2SR real-device testing & publishing tiers (USD/VND) directly from TE2SR's pricing catalog. |

## Read-Only Resources

- `te2sr://pricing` — Live USD & VND pricing catalog
- `te2sr://specs/screenshots-2027` — 2026–2027 Google Play & App Store image spec table
- `te2sr://links/discovery` — Discovery endpoints (`llms.txt`, `llms-full.txt`, A2A card, RSS feeds)

## Free Browser Utilities

- [Play Store, Foldable (April 2027) & App Store Screenshot Validator](https://te2sr.com/tools/play-store-screenshot-checker) (11 languages, 100% local in-browser PNG alpha removal)
- [Google Play 14-Day Calculator & Production Questionnaire Builder](https://te2sr.com/tools/production-questionnaire-builder)
- [Awesome Google Play Closed Testing Handbook](https://tai-dt.github.io/awesome-google-play-closed-testing/)

## Maintainer Disclosure

Maintained by [TE2SR](https://te2sr.com) (Testing to Store Release). Released under the [MIT License](LICENSE).
