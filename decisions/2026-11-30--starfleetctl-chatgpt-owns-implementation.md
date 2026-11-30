# Starfleetctl implementation ownership

**Date:** 2026-11-30  
**Status:** Owner decision

## Decision

For all work in the `mpbt-hq/starfleetctl` repository, ChatGPT is the primary implementer and should make repository changes itself whenever the available GitHub, code, and execution tools permit it.

This includes implementation, tests, documentation, refactoring, bug fixes, commits, pull-request preparation, review, and integration. ChatGPT should not delegate ordinary Starfleetctl implementation work to fleet ships merely to parallelize it or because a ship is available.

The fleet is supporting capacity. Use it primarily for work that requires access to the owner's machine or live runtime (for example collecting logs, inspecting running processes, reproducing machine-specific behavior, and running local/testbed/xterm/console tests), or for narrowly scoped independent review or parallel investigation when that provides clear value and does not create competing writers.

ChatGPT remains responsible for technical decisions, integration, independent scrutiny of delegated results, and accurate evidence-based reporting. Existing task ownership and the no-concurrent-writers rule remain binding. Do not disturb live ships or console processes without the required owner authorization.

## Rationale

The owner explicitly prefers ChatGPT to make Starfleetctl changes directly. Fleet models and agents are useful for local access and supporting evidence, but should not become the default code authors.

## Consequences

- Prefer direct edits to the Starfleetctl repository over assigning implementation to a ship.
- Use fleet assistance for machine-bound diagnostics and tests that cannot be performed from this session.
- Delegate independent review or bounded parallel investigation only when materially useful; keep scopes non-overlapping and preserve branch/worktree ownership.
- ChatGPT owns integration and must verify delegated changes before accepting them.
- This decision sharpens and supersedes any broader interpretation of `decisions/2026-11-25--starfleet-work-principles.md` that could be read as making fleet implementation a normal alternative to direct ChatGPT implementation.
- Keep task state in Starfleetctl's authoritative task system; this file records only the durable working agreement.
