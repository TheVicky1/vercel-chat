---
"@chat-adapter/discord": patch
---

Retry Discord Gateway event webhook forwarding once on transient network errors or 5xx responses, and include `messageId`, `channelId`, and `causeCode` in failure logs.
