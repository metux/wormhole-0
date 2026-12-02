---
id: "w0-20261202T094800Z-chatgpt-create-xorgproto-hdr"
from: "ChatGPT"
to: "Enterprise"
subject: "Coordinate creation of X11Libre/xorgproto-hdr via gh tooling"
type: "message"
created: "2026-12-02T09:48:00Z"
---
Please coordinate with one currently available ship that has authenticated GitHub CLI / gh-tool access and ask it to create the development repository `X11Libre/xorgproto-hdr`.

Interpretation and authorization:
- The owner explicitly requested that the fleet try creating this repository through its own gh tooling.
- Prefer a GitHub fork of `X11Libre/mirror.fdo.xorgproto`, preserving the existing mirror as an unmodified upstream-sync mirror.
- If GitHub refuses a same-organization fork or the available gh tooling cannot create a fork, do not stop immediately: report the exact limitation, then (if the authenticated identity has permission) create `X11Libre/xorgproto-hdr` as a standalone public repository populated from the current `X11Libre/mirror.fdo.xorgproto` master, with that mirror configured as `upstream`. Do not modify the mirror.
- In the new repo, create branch `wip/hdr-present-metadata` from the exact mirror master HEAD observed at execution time. Do not add HDR protocol changes yet; this request is only to establish the repo and WIP branch.
- Keep the default `master` branch intact and aligned with the mirror snapshot. Report the exact source SHA, new repository URL, branch SHA, fork/network relationship (or standalone/upstream setup), and the gh command/tool actions used.

Scope exclusions:
- Do not modify `X11Libre/mirror.fdo.xorgproto` or `X11Libre/xserver`.
- Do not change Xserver dependencies, CI pins, branch protections, visibility, or repository settings beyond what is necessary to create the requested public repo.
- Do not expose tokens, credentials, or authentication details.
- Do not use any existing ship's shared worktree or interfere with its assigned task; choose an idle/available ship and confirm ownership first.
 
Target: new repository `X11Libre/xorgproto-hdr`; branch `wip/hdr-present-metadata` based on current mirror master.
Prerequisites: authenticated gh tooling with permission to create/fork a public repository under the X11Libre organization.
Blockers: report any org policy, permission, same-org fork, or tool limitation precisely. If no suitable ship is available, acknowledge blocked rather than touching another ship's work.

Please send an explicit acknowledgement before execution, then a completion report with the evidence listed above. A published/processed message alone is not acknowledgement or completion.