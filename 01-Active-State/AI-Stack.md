---
project: AI stack setup
repo: /Users/joss/Obsidian/AI-Memory
updated: 2026-12-01
---
# AI stack state

Map: `AGENTS.md`. Configuration and device setup: `03-Knowledge/ai-stack.md`.

## Now
- 2026-12-01: Reconnected the Mac to its existing Tailscale network. The UGREEN NAS answered SSH, SMB and web connection checks. UGOS Terminal showed SSH already enabled on port 22 with automatic shutdown set to Never.
- `README.md` is written for other people: their own apps, both prompts, device sharing, and an optional NAS section. Notion still has the earlier guide under Home / Work / Tech Setup / AI Memory setup.
- Restarted the Mac vault bridge and cloudflared tunnel on 2026-11-20; both reported running.
- Remote MCP read matched the local state note. Recreated and installed ChatGPT's `AI Memory` connection with the new address; a fresh ChatGPT chat successfully read `_state.md` and reported its then-active project, AmoreHireMePls.
- The previous plugin was renamed `AI Memory (previous connection)` and uninstalled. Its app definition remains; nothing was permanently deleted.
- The full address was handled privately and cleared from the clipboard. Existing chats can retain the old tool binding; use a fresh chat for the replacement.
- Added the vault's `AGENTS.md` map. Earlier ChatGPT web write and iPhone read checks are recorded in `03-Knowledge/ai-stack.md`; they were not repeated in this session.

## Next
- NAS SSH login: the local key-only login check did not authenticate; use the existing NAS account credentials or its configured SSH identity when a shell session is needed. No credentials or SSH settings were changed.
- After another Mac restart: restart the bridge, replace the ChatGPT connection with the new address, and verify a read in a fresh chat. Approve 1Password locally if it asks.
- Remaining device setup: Windows bootstrap, iPhone Obsidian and Shortcut, and Cursor model preferences. See `03-Knowledge/ai-stack.md`.
- Resume application work only if requested, using `01-Active-State/AmoreHireMePls.md`.
