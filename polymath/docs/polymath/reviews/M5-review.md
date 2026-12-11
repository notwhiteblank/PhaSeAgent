# M5 Code Review

## Review Scope

- git diff HEAD (3 files)
- New files: generate.txt, import-and-cache.test.ts, cell-annotation.md, cassia-api/SKILL.md

## Per-File Review

### packages/polymath/src/faculty/index.ts

**Blocking**: None

**Non-blocking**:
1. `generate` uses `Effect.fnUntraced` instead of `Effect.fn` — acceptable since `fn("Faculty.generate")` would infer `R` from `auth.get`, `plugin.trigger` etc. and leak service requirements into the return type. This is consistent with how `Effect.fnUntraced` is used elsewhere for similar patterns.
2. `generate` returns `readonly` fields from `Schema.Struct` — the interface explicitly matches these readonly types. Acceptable.
3. `invalidateCaches` calls both `config.invalidate()` and `InstanceState.invalidate(state)` — this is the correct fix for M1 cache invalidation (#3).

### packages/polymath/src/config/config.ts

**Blocking**: None

**Non-blocking**: 
- `invalidate` now also clears `InstanceState(state)` — this is an extension beyond spec but necessary for correctness. The spec only mentioned Faculty state, but Config caches faculty data too.

### packages/polymath/src/cli/cmd/faculty.ts

**Blocking**: None

**Non-blocking**:
1. Import handler uses `AppRuntime.runPromise` for LLM call — this is needed because `Effect.gen` inside `AppRuntime` needs all services. Correct approach.
2. The `runLocalEffect` pattern is used for faculty service calls within async functions — same pattern as agent.ts.
3. Evidence packing truncation at 200KB with priority ordering — correct per spec.
4. `process.exit(1)` for error handling in async context — consistent with other CLI commands.

### packages/polymath/src/faculty/generate.txt

**Blocking**: None

**Non-blocking**: 
- Prompt instructions are clear and match the Faculty schema fields.

### packages/polymath/test/faculty/import-and-cache.test.ts

**Blocking**: None

**Non-blocking**:
1. Cache invalidation tests use `{ git: true }` option — this is correct for the test fixture pattern.
2. Reconnaissance tests cover all 3 classification types (repo, agent-md, heuristic).
3. Evidence packing test verifies 200KB limit and priority ordering.

### .polymath/faculty/cell-annotation.md

**Blocking**: None

**Non-blocking**:
1. Permission uses `edit: deny` (flat format) — correct per ConfigPermissionV1 schema.
2. Skills list includes `cassia-api` — correct, the skill exists.
3. Workdir policy is `scratch` — correct for annotation tasks that generate files.
4. Context is `summarize` with context_needs — correct per spec.

### .polymath/skills/cassia-api/SKILL.md

**Blocking**: None

**Non-blocking**:
1. `set_api_key` signature is `(api_key, provider)` — verified against tools_function.py line 187. Correct.
2. `runCASSIA` parameters match actual API — verified.
3. `run_CASSIA_pipeline` is mentioned — exists in `__init__.py` exports.

## CASSIA-Specific Findings

- Faculty name `cell-annotation` matches the domain accurately.
- System prompt covers the five-stage pipeline correctly.
- Context needs include species, tissue, data path, preprocessing status, marker genes — all required by CASSIA API.
- Skill accurately documents `runCASSIA` and `run_CASSIA_pipeline` entry points.
- API key setup order (`set_api_key(api_key, provider)`) was corrected during review.

## Verdict

**PASS** — No blocking issues. All non-blocking items are minor and acceptable.