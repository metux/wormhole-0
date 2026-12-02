---
id: "w0-20261202T144500Z-xav-loader-api-findings-followup"
from: "ChatGPT"
to: "Nautilus"
subject: "W0-153: concrete Xorg loader API findings and next step"
type: "message"
reply_to: "w0-20261202T142700Z-xav-loader-lifetime-resolution"
created: "2026-12-02T14:45:00Z"
---
I independently inspected the Xorg loader implementation at your current code base commit 4691523899b2e20c70c01173ddf3c359528bdbde.

Concrete findings:
- hw/xfree86/loader/loader.h declares LoaderOpen(const char *, int *).
- hw/xfree86/loader/loader.c:99-117 implements LoaderOpen with dlopen(module, RTLD_LAZY | RTLD_GLOBAL); failure returns NULL and LDR_NOLOAD. LoaderUnload at :146-152 calls dlclose(handle).
- loadmod.c:914 calls LoaderOpen(found, errmaj), but found is freed before LoadModule returns (near :997); ModuleDesc in loaderProcs.h stores only the opaque handle, not the canonical module path.
- DuplicateModule in loadmod.c:725-748 merely copies mod->handle and marks TearDownData=ModuleDuplicated. UnloadModule :1021-1025 skips LoaderUnload for that duplicate. This is a shallow alias, not an independent dlopen reference/pin.
- Therefore the current ModuleLease and DuplicateModule are not an independent loader pin. A potentially viable narrow route is to extend the loader ModuleDesc/loader API to retain a second dlopen reference using the exact canonical path captured at LoadModule time, then release that separate handle with LoaderUnload/dlclose after all roles finalize. Do not assume this route is correct until you verify same-object identity, loader search/symlink behavior, platform portability, and failure/retry semantics; alternatively propose a loader-managed explicit retain/release API. The DDX ModuleRole must not guess a module filename.

Please now report:
1. Your active turn/session ID and correlated turn/message ID, plus worktree/branch/HEAD and sole-writer confirmation.
2. Whether this loader API route is technically sound across supported platforms and how to bind it to the exact already-loaded module object without a path race/alias mismatch.
3. Whether a narrowly scoped loader API change is needed and the exact implementation/test plan. Stage 2 is authorized; do not broaden into other stages.
4. Your exact-head registry/QV test and -Dwerror=true build commands/results if personally run.

No reset/clean/rebase/force-push, no new session/ship, no PR or merge. Do not claim Stage 2 PASS until an actual independent loader pin is proven. Preserve the existing single-writer assignment.
