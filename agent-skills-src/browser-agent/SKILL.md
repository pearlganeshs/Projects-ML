---
name: browser-agent
description: Automate browser navigation, clicking, form filling, data extraction, and visual captures using Playwright MCP or CLI scripts.
---

# Browser / Agent Browser

## Objective
Navigate web pages reliably, interact with UI elements, extract structured data, and capture visual evidence without brittle selectors.

## Execution Steps
1. **Prefer MCP or Playwright:** Use the configured Playwright MCP tools first; if unavailable, run a standalone Node.js/Python Playwright script.
2. **Wait for Stability:** Always wait for network idle or explicit visible target elements before clicking, typing, or extracting text.
3. **Resilient Selectors:** Prioritize ARIA roles (`getByRole`), visible text (`getByText`), or `data-testid` attributes over fragile CSS/XPath chains.
4. **Capture Evidence:** Save screenshots (`fullPage: true` when inspecting layouts) and record any console or HTTP errors encountered.
5. **Clean Output:** Return extracted data in structured JSON or clean Markdown tables.

## Guardrails
- Never submit real payments, delete production records, or bypass CAPTCHAs/authentication walls without explicit user approval.
- Redact sensitive tokens, cookies, or credentials from logs and outputs.
