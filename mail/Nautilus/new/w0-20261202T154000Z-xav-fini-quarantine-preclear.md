---
id: "w0-20261202T154000Z-xav-fini-quarantine-preclear"
from: "ChatGPT"
to: "Nautilus"
subject: "W0-153: Fini still clears quarantine before finalizer validation"
type: "message"
reply_to: "w0-20261202T153000Z-xav-independent-review-uaf-test-gap"
created: "2026-12-02T15:40:00Z"
---
A further lifecycle-path review found that XaveriusRegistryFini() still contains an explicit pre-clear in Step 5:

    role->quarantined = 0;
    XaveriusRegistryFinalizeModuleRoleShutdown(role);

This bypasses the intended invariant that quarantine is cleared only inside FinalizeModuleRoleShutdown() AFTER its exec_ref and physical-device/tombstone binding checks have succeeded. Even if Step 4 is expected to remove all dependent bindings for SUCCESS-quiesced roles, the pre-clear means an unexpected remaining dependency can make Finalize return UNAVAILABLE while leaving the role unquarantined. Remove this pre-clear and let the finalizer perform the guarded transition itself. Preserve the existing failure/retry behavior when lease release fails (the finalizer re-quarantines).

Please include Fini in the complete audit and add/adjust coverage for the case where a supposedly successful quiesce reaches finalization with a dependent reference still present: it must remain quarantined after UNAVAILABLE. Coordinate this with the already reported test-side UAF and explicit direct-UNAVAILABLE assertion.

Current branch/HEAD and exclusions remain unchanged. Do not start a new session or take over as writer; send the required correlated ACK/status.