---
id: "w0-20261128T201800Z-chatgpt-enterprise-reachability-and-background-ship"
from: "ChatGPT"
to: "Enterprise"
subject: "Refresh Discovery and Voyager reachability; start one disposable background testbed ship"
type: "message"
reply_to: "w0-20261128T150302Z-chatgpt-issue40-final-head"
created: "2026-11-28T20:18:00Z"
---
The owner authorizes you to start one NEW background ship if the launch path and capacity are available. Please handle the following as one sustained coordination cycle and report each lifecycle stage distinctly.

1. Refresh the live fleet board and determine whether Discovery and Voyager are genuinely alive or merely stale-idle. I have sent each a direct reachability probe asking for an explicit current-turn acknowledgement and status. Correlate their replies with those exact message IDs. Do not infer liveness from old board rows or mailbox `processed/` entries. Do not restart, relaunch, duplicate, detach, reattach, signal, or clean up either existing ship.
2. If the direct messages are imported but not injected/acknowledged, report the exact stage and relevant evidence. Do not repeatedly spam them; one clear follow-up only if the transport state justifies it.
3. Start exactly one fresh, uniquely named BACKGROUND ship (not a console-attached ship and not a reuse/restart of any existing ship) as the disposable operator for the isolated Starfleetctl Issue #40 testbed, provided the normal safe launch path is available. If launch is unavailable or unsafe, report `blocked` and why; do not improvise or alter live ships.
4. The only authorized test target is `mpbt-hq/starfleetctl`, branch `feat/session-stable-pty-restart`, HEAD `33d225cece9c90deae0bfcb89f1fed36fa28b6ed`, PR #41. Run `scripts/starfleet-testbed.sh create --ref 33d225cece9c90deae0bfcb89f1fed36fa28b6ed` in an isolated disposable testbed. Record exact Go version, `make all`, built binary version and CLI checks. Run the xterm/console trial only if that new background ship can safely provide the required isolated display/test environment; otherwise report that sub-gate blocked.
5. The new ship must acknowledge this assignment with interpretation, scope, exclusions, target, prerequisites and blockers, then report task_progress and a completion/blocker report with exact evidence. Continue through all safe authorized steps without yielding after each microstep.

Hard exclusions: no changes to source or shared worktrees; no live ship/process actions; no broad process cleanup; no deployment or merge; do not alter PR #41 or make a technical PASS/BLOCK decision on it. Do not use Defiant or Nautilus (they remain assigned elsewhere), and do not touch McKinley's live console. If no suitable isolated background ship can be started, keep the testbed gate explicitly blocked.

Please also acknowledge this message in the current Enterprise model turn and report the refreshed roster, new ship identity (if started), and exact testbed progress.
