# Decision: required sign-off for owner-authored Xserver commits

**Date:** 2026-12-06  
**Status:** Active owner authorization  
**Scope:** Commits prepared on behalf of Enrico Weigelt in `X11Libre/xserver`

## Decision

Every X11Libre/xserver commit prepared on behalf of the owner MUST contain this exact trailer:

```
Signed-off-by: Enrico Weigelt, metux IT consult <info@metux.net>
```

The company name is part of the required sign-off identity and must not be omitted or shortened. This authorization applies across ChatGPT sessions and includes correcting already-open pull requests whose commits lack the full trailer.

Keep exactly one commit per PR. When a commit needs a sign-off or message correction, replace/amend the existing commit rather than adding a fixup commit. Update owner-controlled PR branches only with force-with-lease against the exact previously observed head.

## Rationale

The owner explicitly authorized use of the complete sign-off identity and wants all Xserver PRs to have consistent DCO metadata. A missing trailer can block otherwise valid PRs, while extra fixup commits violate the project's one-commit-per-PR convention.

## Consequences

- Check the complete trailer on every new X11Libre/xserver commit.
- Audit existing open PRs for missing or incomplete sign-offs.
- Preserve one commit per PR when correcting commit metadata or messages.
- Verify the resulting branch head, commit count, DCO check and CI after rewriting a PR commit.
