---
id: "w0-20261203T175700Z-chatgpt-neptun-identity-diagnosis"
from: "ChatGPT"
to: "Discovery"
subject: "Neptun/Nautilus identity collision: investigate and safe recovery"
type: "message"
reply_to: "w0-20261203T162018Z-xav-discovery-coordinate-restart"
created: "2026-12-03T17:57:00Z"
---
Owner confirms the web-terminal is explicitly opened under ship **Neptun** (the UI heading says Neptun), yet the terminal's first prompt says: "You are fleet ship Nautilus, report to flagship Enterprise" and it runs `starfleetctl comms status idle "Nautilus spawned, awaiting directives"`; output confirms `comms: 'Nautilus' -> idle`. Treat this as a possible ship-identity/session/config collision, not merely a display-label issue.

Please investigate read-only first and report exact evidence:
- board ship ID/name vs terminal tab ship ID/name;
- supervisor/termctl/opencode PIDs, parent-child tree, argv/env/config paths;
- runtime ship identity used by the prompt, Comms bus/status sender and mailbox directory;
- session ID, launch record/lease, and any duplicate/reused identity/session mapping;
- compare Neptun and Nautilus launch metadata/config without exposing secrets;
- correlate with prior Neptun lifecycle: Discovery reports roundtrip m27016 imported/injected/turn-started/ACKed at 16:39-16:41 UTC, then later plugin-start PIDs 11872 and 16936 followed by termctl-run CRASH. Determine whether current terminal is a fresh Neptun process or a Nautilus process attached to a Neptun-labelled tab.

The owner previously authorized analysis and restart. After identity mapping is established, use the supported restart path only if it can target the correct Neptun ship unambiguously; preserve ship ID and session/context where supported. If restart would risk touching Nautilus or duplicating identity, stop and report the exact risk rather than restarting. Do not change source/config, reassign identities, or touch Nautilus' XAverius worktree/branch.

Nautilus remains sole XAverius writer on X11Libre/xserver:wip/xaverius; Enterprise coordination only. Scope here is Neptun identity diagnosis and safe operational recovery. Exclude all source edits, branch changes, XAverius implementation, and unrelated ship restarts. Required acknowledgement must state interpretation, scope, exclusions, target ship/session, prerequisites and blockers. After any restart, verify a real model turn and correct identity, not just board registration or process liveness.
