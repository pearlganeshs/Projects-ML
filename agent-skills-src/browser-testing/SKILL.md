---
name: browser-testing
description: Launch the running web application in a real browser, test end-to-end user flows, detect console/network bugs, and verify UI fixes.
---

# Browser Testing

## Objective
Validate that the web application works end-to-end in a real browser environment and automatically resolve visual or functional regressions.

## Execution Steps
1. **Start App Server:** Launch the local dev/preview server in the background and confirm the local URL responds.
2. **Run E2E & UI Checks:** Open the app using Playwright MCP or automated Playwright test scripts across desktop (`1280x800`) and mobile (`390x844`) viewports.
3. **Verify Critical Paths:** Test navigation, form submissions, state updates, and interactive controls.
4. **Inspect Diagnostics:** Capture and inspect all browser `console.error` logs, uncaught page exceptions, and failed (`4xx`/`5xx`) network requests.
5. **Fix & Re-Verify:** For any bug or broken layout found, patch the source code, reload the browser, and re-test until all checks pass cleanly.
6. **Cleanup:** Terminate background dev servers started during testing and summarize test results.
