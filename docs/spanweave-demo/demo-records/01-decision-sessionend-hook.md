---
type: decision
source: auto-extraction
confidence: 1.0
reasoning: This change ensures the hook fires when the Claude Code session terminates (close, /clear, exit), which matches the documented behavior and user expectation, fixing the previous issue where `Stop` fired after every assistant reply.
timestamp: 2026-05-28T14:01:06.435995+00:00
tags:
- architecture
- hook_event
---
The auto-capture hook will be wired to `SessionEnd` instead of `Stop`.
