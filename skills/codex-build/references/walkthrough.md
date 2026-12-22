# Walkthrough — one task, start to finish

A concrete trace of the per-task loop from `SKILL.md`, using task **T1** of
[`plan-example.md`](plan-example.md). This is illustrative — command output is
elided.

---

**Preflight (once).** Model pinned, auth confirmed, branch created:

```
$ codex exec "Reply with the single word READY" --ignore-user-config \
    -m gpt-6.3-astra -c model_reasoning_effort="high" -s read-only --ephemeral < /dev/null
READY
$ git checkout -b feat/api-rate-limit
```

Orchestrator announces: `MODEL=gpt-6.3-astra EFFORT=high TRACKER=markdown`, shows
the ordered task list (T1 → T2 → T3), and creates durable state under the
worktree's private Git directory:

```text
$GIT_DIR/codex-build/runs/20260720T180000Z/
  run.md
  tasks.md
  interfaces.md
  allowlists/T1.txt
  allowlists/T2.txt
  allowlists/T3.txt
  briefs/T1.md
```

`current` points to this run. `T1.txt` contains exactly:

```text
src/ratelimit/bucket.ts
src/ratelimit/bucket.test.ts
```

**T1 — claim.** Durable `tasks.md` gets `- [ ] T1 token-bucket core` marked
in-flight.

**T1 — brief Codex.** The orchestrator fills the brief skeleton: goal (pure
token-bucket), interfaces (greenfield — none yet), the verbatim T1 excerpt, files
allowed (`src/ratelimit/bucket.ts` + its test), a sibling file to match for style,
out-of-scope (T2/T3), and done-criteria including the gate command.

```
$ cd "$REPO_ROOT"
$ worktree_changes="$(git -C "$REPO_ROOT" status --porcelain --untracked-files=all)" && [ -z "$worktree_changes" ] || exit 1
$ codex exec - -C "$REPO_ROOT" -s workspace-write --ignore-user-config \
    -m gpt-6.3-astra -c model_reasoning_effort="high" \
    < "$STATE_DIR/briefs/T1.md" > "$STATE_DIR/T1.log" 2>&1
```

The log header gives the session id, which goes into `tasks.md`.

**T1 — enforce scope, then review.** The executable check runs first:

```
$ python3 "$SKILL_DIR/scripts/check_scope.py" \
    --repo "$REPO_ROOT" \
    --allowlist "$STATE_DIR/allowlists/T1.txt"
scope check passed: 2 changed paths within the allowlist
```

The orchestrator then reviews the stat and source:

```
$ git add -N src/ratelimit/bucket.ts src/ratelimit/bucket.test.ts   # show new files
$ git diff --stat
 src/ratelimit/bucket.ts      | 41 +++++++++
 src/ratelimit/bucket.test.ts | 38 ++++++++
```

Both files are in scope — good. The orchestrator reads `bucket.ts` in full,
opens `bucket.test.ts`, and confirms the tests actually assert refill/burst/
exhaustion (not just that the constructor runs). One gap: no test for a zero
refill rate. The correction goes in `briefs/T1-fix-1.md`: "Add a test: a bucket with
refillRate=0 never refills after exhaustion. Keep everything else."

```
$ cd "$REPO_ROOT" && codex exec resume "<T1 session id>" - --ignore-user-config \
    -c sandbox_mode='"workspace-write"' -m gpt-6.3-astra -c model_reasoning_effort="high" \
    < "$STATE_DIR/briefs/T1-fix-1.md" > "$STATE_DIR/T1-fix-1.log" 2>&1
```

The log header reads `sandbox: workspace-write`. The scope check runs again and
passes, and the orchestrator reads the new test.

**T1 — gate.** The orchestrator runs it (not Codex):

```
$ npm test -- src/ratelimit src/middleware   # per the plan
$ npm run build
```

Green.

The scope checker runs once more after the tests and before staging, catching
any non-ignored file a test/build tool created outside `T1.txt`.

**T1 — commit.** Stage only T1's files, no attribution:

```
$ git add src/ratelimit/bucket.ts src/ratelimit/bucket.test.ts
$ git commit -m "feat: token-bucket rate-limit core

Pure capacity/refill/tryConsume implementation with unit tests covering
refill-over-time, burst, exhaustion, and zero-refill. No Redis/HTTP yet (T2/T3).
Tests: npm test -- src/ratelimit src/middleware (green)."
```

**T1 — ledger.** The orchestrator verifies the committed source and appends the
interface to durable `interfaces.md` for the next task's brief:

```
## T1 — a1b2c3d
class Bucket { constructor(capacity: number, refillRate: number); tryConsume(n=1): boolean }
// src/ratelimit/bucket.ts
```

**T1 — close.** Durable `tasks.md` → `- [x] T1 (commit a1b2c3d; unit + build
green)`. Progress line to user. On to T2 — whose brief now pastes the `Bucket`
interface above under CONTEXT.

If context compacts here, the orchestrator reloads `current`, `run.md`,
`tasks.md`, `interfaces.md`, and the active allowlist before continuing. The
chat transcript is not the only copy of task state.

---

After T3, the finish step runs the full suite once more, pushes, and opens **one**
PR for `feat/api-rate-limit` → `main`.
