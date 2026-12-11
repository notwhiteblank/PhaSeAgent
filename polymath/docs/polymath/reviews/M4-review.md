# M4 Code Review — Faculty-Aware Task and Peer Messaging

## Review Scope

`git diff HEAD` — 11 files changed (9 modified, 2 new), 134 insertions, 2 deletions.
Excluding: `docs/superpowers/` (untracked, do not commit)

## Spec §9 Compliance

### §9.1 Task extension (faculty/name) — ✅
- `faculty` and `name` parameters added to `BaseParameterFields` with correct descriptions
- Faculty resolution chain: `params.faculty ?? next.faculty` (correct: params > agentDef > undefined)
- Unknown faculty: `faculties.get(name)` → not found → `Effect.fail` with hint of available faculties ✅
- Name passed to `sessions.create` as `name: params.name ?? null` ✅

### §9.2 Session naming uniqueness — ✅
- `Session.create`: checks uniqueness before insert, `Effect.die(`NamedError.Conflict`)` on conflict ✅
- `Session.setName`: checks uniqueness (excluding self), `Effect.die(`NamedError.Conflict`)` on conflict ✅
- `Session.byName`: queries by name + projectID, returns `Info | undefined` ✅
- `PATCH` HTTP API accepts `name` via `UpdatePayload` and calls `setName` ✅
- `sessionRow` projector includes `name: info.name` (already in projector) ✅

### §9.3 Peer messaging tool — ✅
- Parameters: `to`, `message`, `wait` (reply/none), `timeout` (optional number) ✅
- Timeout clamped to [1, 300] seconds ✅
- `wait:reply` uses `Effect.timeoutOrElse` with the clamped timeout ✅
- `wait:none` forks via `Effect.forkIn(scope)` for fire-and-forget ✅
- `NotFound` error when target session doesn't exist ✅
- `SelfTarget` error when to === current session ✅
- Envelope format: `<peer-message from="..." session="..." faculty="...">` ✅
- `resolveTarget`: byName first, then byID (ses_ prefix) ✅
- `injectPeerReply`: uses `current.model` instead of hardcoded test values ✅
- Permission key `peer` in `registry.ts` defaults to `ask` ✅

## Code Style Observations

1. **`as any` casts**: `peer.ts` uses `as any` for SessionID and model types, consistent with `faculty-switch.ts` pattern. Acceptable.
2. **`require()` for SessionPrompt**: Dynamic require in `peer.ts` follows existing pattern. Could be refactored to proper DI later.
3. **`Effect.die` vs `Effect.fail`**: `NamedError.Conflict` is thrown via `Effect.die` because `create` interface has no error channel. This is the established pattern (see `SessionAlreadyProjected`).

## Blocking Issues

**None.** All spec requirements are met, tests pass, typecheck clean for M4 code.

## Non-blocking Suggestions

1. `peer.ts` line 49-51: `model` construction uses `as any` casts — could use `ModelV2.ID.make()` and `ProviderV2.ID.make()` for type safety, but matches existing pattern.
2. `peer.ts` `injectPeerReply` faculty field: `current.faculty ?? undefined` — `current.faculty` is already `string | undefined`, the `?? undefined` is redundant but harmless.

## Overall Verdict

**APPROVED** — All spec requirements satisfied, no blocking issues, code style matches repo conventions.