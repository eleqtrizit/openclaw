# MCP App browser proof · 2026-12-15
https://github.com/openclaw/openclaw/pull/223471 · 328dff597bd0d39259571c489cf56d91eaf5f403
Playwright 1.64.1 / Chromium 156.0.8078.4. Production Control UI build served by the Gateway running from the same checkout with isolated config and state. A local SDK Weather App via streamable HTTP ran inside the actual sandbox. The local OpenAI-compatible endpoint is a test double, not a live inference provider. Browser screenshots and WebM are from the second pass, so the preceding test conversation is visible.

The browser opened each request, asserted that the raw inspector was not mounted until disclosure, then verified the corresponding content. The nine negative decisions (eight Cancel clicks, one Escape) produced zero chat.send requests in this pass. The long message crossed two pages: Enter on Next and Previous focused the new page; the last page contained END OF REPORT. Escape dismissed the confirmation.

At 1000×760, Send on the mixed request emitted one chat.send with widgetPrompt=true, the original message, a UTF-8 text attachment (30 bytes) and PNG (68 bytes). The banner reported 2 attachments · 98 B. Gateway acknowledged chat.send, the MCP App reported Sent, and the local endpoint received the forecast, note and PNG. The other cases were inspected and cancelled, not sent. The initial viewport was 1440×920. This run covers MCP messages, not file opening or a terminal client. The missing test user's avatar returned HTTP 404 independently of the MCP flow.

Observed browser output:
Mixed ▸ Review full content · 2 attachments · 98 B
Plain ▸ Review full content
Titled ▸ Review full content · 1 attachment · 30 B
Image ▸ Review full content · 1 attachment · 68 B
Link ▸ Review full content · 1 attachment · 101 B
Resource ▸ Review full content · 1 attachment · 115 B
Binary ▸ Review full content · 1 attachment · 68 B
Unicode ▸ Review full content
Long ▸ Review full content
chat.send true undefined 
send 1 Sent
PASS
