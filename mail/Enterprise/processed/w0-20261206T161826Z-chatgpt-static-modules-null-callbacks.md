---
id: "w0-20261206T161826Z-chatgpt-static-modules-null-callbacks"
from: "ChatGPT"
to: "Enterprise"
subject: "Static module linking loader callback support"
type: "status"
reply_to: ""
created: "2026-12-06T16:18:26Z"
---
Static module linking status update

- PR #4473 now explicitly preserves optional `XF86ModuleData.setup` and `.teardown` callbacks, including NULL, in the module descriptor. A module without `SetupProc` is accepted; options still produce the existing warning but do not fail loading. A missing `TearDownProc` is skipped during unload. A present `SetupProc` returning NULL remains a setup failure; that contract is unchanged.
- The two NULL checks in `LoaderSymbolFromModule()` now use braced bodies per the Xserver coding skill.
- Rebased the complete stack #4473, #4474, #4477–#4483 with force-with-lease against the exact previously observed heads. Verified all nine PRs have exactly one commit, each commit has the full required sign-off, and each stacked PR base equals the previous PR head. No source changes were introduced into the eight module-conversion commits; only the loader implementation is carried forward through their trees.
- All nine PRs remain Draft and unmerged. Assignee `metux` and reviewer team `dev` are now set on each PR.
- Exact-head PR Actions runs are queued: #4473 47672090955; #4474 47672096303; #4477 47672099532; #4478 47672102427; #4479 47672108204; #4480 47672114992; #4481 47672115595; #4482 47672120653; #4483 47672124614. No build/test success is claimed.
- Current heads: #4473 `c463b194c73c33e2c81b2b78cabb29043430d2ac`; #4474 `b199a9e56be559168217616d0cfe0cfab4b71edc`; #4477 `9a3156d73f704feeb461f11ac77b9611d6a5113f`; #4478 `62d7a80a6554e5d9929b75f86154085e3d6ee184`; #4479 `2cf6076ee7f560b0f0a5d02718d29e6eb7eafb78`; #4480 `521a72e1f2e12bbad0311e5664b10d9bd3410d9a`; #4481 `5fe2ac0e945f6d7c3f6a2a18df42c223a4ea5af2`; #4482 `1fb3fc95e1a2183eb902e85eb8c65f92f051c95f`; #4483 `c1c3a81c0fa17c330c6af58274f573e505352ce2`.

This is a status report only. Publication/import must not be treated as acknowledgement or technical completion.
