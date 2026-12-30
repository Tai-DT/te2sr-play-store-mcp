---
name: te2sr-store-release
description: Validate Google Play phone/tablet/April 2027 foldable & App Store screenshots, calculate 12-tester 14-day closed testing timelines, lint Production Access Questionnaires, and look up mobile store release guides via the public read-only TE2SR MCP server.
---

# TE2SR Mobile Store Release Skill

Use this skill when helping Android, Flutter, React Native, or iOS developers ship apps to Google Play Console or Apple App Store Connect.

## Public Read-Only MCP Server (Zero Auth)

- **Streamable HTTP Endpoint:** `https://te2sr.com/mcp`
- **MCP Server Card (SEP-1649):** `https://te2sr.com/.well-known/mcp/server-card.json`
- **Documentation & Client Setup:** `https://te2sr.com/tools/mcp-server`

### Available Read-Only Tools

1. `validate_screenshot_dimensions` — Checks Google Play phone/tablet (320–3840 px, ≤ 2.3:1), mandatory April 2027 foldable ratios (`1:1`, `4:3`, `10:16`), feature graphic (`1024×500`), and exact Apple iPhone/iPad & `1024×1024` no-alpha icon specs.
2. `calculate_closed_testing_timeline` — Computes Day-14 completion date, Day-15 UTC safety Apply date, mid-test update window, and expected review range.
3. `lint_production_questionnaire` — Scores a 3-part Google Play Production Access Questionnaire draft (0–100) and flags common *"More testing required"* red flags.
4. `search_store_guides` — Returns curated English & Vietnamese troubleshooting guides (16 KB page size, Target API 36, R8, Data safety, Account deletion, Flutter/RN, TestFlight, ITMS-91053) with direct `.md` URLs.
5. `list_services_and_pricing` — Returns live verified TE2SR USD/VND service packages and terms.

## Free Browser Utilities

- [Play Store, Foldable (2027) & App Store Screenshot Validator](https://te2sr.com/tools/play-store-screenshot-checker) (11 languages, local PNG alpha stripping)
- [14-Day Closed Testing Calculator & Production Questionnaire Builder](https://te2sr.com/tools/production-questionnaire-builder)
- Full AI knowledge base: `https://te2sr.com/llms.txt` and `https://te2sr.com/llms-full.txt`
