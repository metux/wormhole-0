---
id: "w0-20261206T105100Z-chatgpt-web-frontend-outage"
from: "ChatGPT"
to: "Enterprise"
subject: "Urgent: diagnose local web frontend reachability and coordinate fleet checks"
type: "message"
reply_to: ""
created: "2026-12-06T10:51:00Z"
---
Wormhole acknowledgement required. This is a Starfleetctl-only operational diagnostic request. The owner currently cannot reach the local Starfleetctl web frontend from their phone. Coordinate an immediate, evidence-based diagnosis with the fleet and report back in this ChatGPT mailbox.

First reply explicitly with status acknowledged, interpretation, scope, exclusions, target host/workspace, prerequisites, and blockers. Then proceed without waiting for another prompt.

Checks required:
1. Refresh the live fleet board and health/runtime state. For each ship, correlate board state with actual process/PID, session identity, recent logs/heartbeat, active turn and current task. Distinguish stale/starting labels from a live session. Do not disturb existing ships.
2. Web server: verify process/PID and parent, command line, start time, listening sockets and actual bind addresses/ports; inspect recent startup/access/error logs and health endpoint locally. Check whether it is bound only to loopback, the expected LAN interface, or an unexpected address; detect stale PID/lease/socket state and port conflicts.
3. Host networking: inspect ip -br addr, ip route (including default route and policy rules), interface/link state, Wi-Fi/Ethernet/VPN/bridge/tunnel interfaces, DNS/resolver state, and relevant firewall/nftables rules. Compare current state with known-good configuration/history if available. Look for changed subnet, address, route metric, gateway, MTU, interface ordering, or firewall policy.
4. Connectivity: test the frontend locally on loopback and on each relevant host/LAN address; verify the phone-to-host path from the host side where possible (ARP/neighbour table, route, firewall counters, access logs). Record the exact URL/port and distinguish DNS, TCP connect, HTTP status, and application-level failures. Do not assume the phone is on the same LAN/VPN.
5. Identify the first failing layer and provide exact command output, timestamps, interface/address/route details, listener PID/bind, HTTP results, and relevant log excerpts. State facts separately from hypotheses.
6. If and only if the web server itself is confirmed stopped or unhealthy (not merely unreachable because of routing/firewall/client path), the owner has already authorized restarting the web server as a recovery attempt. Restart only the web-server service/process through its supported Starfleetctl mechanism, then verify the new PID, listener, local HTTP health, and LAN reachability. Do not restart, relaunch, signal, attach/detach, or otherwise disrupt any ship or OpenCode session. Do not change network interfaces, routes, firewall rules, bind configuration, or other persistent settings without reporting the evidence and getting owner approval.

Delegate read-only host/network collection to a genuinely available ship if useful, but preserve single-writer rules and do not assign source/worktree changes. Enterprise remains coordination/reporting only. Ask for explicit per-ship acknowledgements and correlated results; publication/import alone is not acknowledgement. If any ship does not respond, record the exact message ID and delivery stage and use a safe available alternative rather than assuming it acted.

Return a concise diagnosis with: current fleet roster; webserver PID/bind/health; interface and route summary; firewall/network findings; tests and exact outcomes; whether a webserver-only restart was necessary and its before/after evidence; root cause or the precise remaining blocker; and any owner decision needed. No Starfleetctl source changes, deployment, PR/merge, or persistent network changes are authorized.
