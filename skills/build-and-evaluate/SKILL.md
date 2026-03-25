---
name: build-and-evaluate
description: Use when executing implementation plans that need adversarial evaluation — wraps subagent-driven-development with a Playwright/functional/promptfoo evaluator loop at plan-defined checkpoints
---

# Build and Evaluate

Wrap `subagent-driven-development` with an outer evaluation loop. A separate
evaluator subagent — with fresh context — tests the running application at
plan-defined checkpoints. The human reviews findings after each round.

**Core principle:** The agent that builds should never evaluate its own work.
Separate generator and evaluator contexts to prevent self-evaluation bias.

**Announce at start:** "I'm using the build-and-evaluate skill to implement
this plan with adversarial evaluation at checkpoints."

## When to Use

```dot
digraph when_to_use {
    "Have implementation plan?" [shape=diamond];
    "Plan has [checkpoint] annotations?" [shape=diamond];
    "Need end-user testing (UI/API/LLM)?" [shape=diamond];
    "build-and-evaluate" [shape=box];
    "subagent-driven-development" [shape=box];

    "Have implementation plan?" -> "Plan has [checkpoint] annotations?" [label="yes"];
    "Have implementation plan?" -> "subagent-driven-development" [label="no"];
    "Plan has [checkpoint] annotations?" -> "build-and-evaluate" [label="yes"];
    "Plan has [checkpoint] annotations?" -> "Need end-user testing (UI/API/LLM)?" [label="no"];
    "Need end-user testing (UI/API/LLM)?" -> "build-and-evaluate" [label="yes, add checkpoints"];
    "Need end-user testing (UI/API/LLM)?" -> "subagent-driven-development" [label="no"];
}
```

**Use when:**
- Plan references `superpowers:build-and-evaluate` as its sub-skill
- Plan has `[checkpoint]` annotations on tasks
- Building UI, API, or LLM-powered features that need end-user validation

**Don't use when:**
- Pure refactoring, library code, or config changes (no running app to test)
- Plan has no testable checkpoints

## The Process

```dot
digraph process {
    rankdir=TB;

    subgraph cluster_task_loop {
        label="Per Task (delegated to subagent-driven-development)";
        "Dispatch implementer" [shape=box];
        "Spec review + code quality review" [shape=box];
        "Mark task complete" [shape=box];
        "Is this a [checkpoint] task?" [shape=diamond];

        "Dispatch implementer" -> "Spec review + code quality review";
        "Spec review + code quality review" -> "Mark task complete";
        "Mark task complete" -> "Is this a [checkpoint] task?";
    }

    subgraph cluster_eval_loop {
        label="Evaluation Loop (max 3 rounds)";
        "Start/verify dev server" [shape=box];
        "Detect evaluation mode" [shape=box];
        "Spawn evaluator subagent (fresh context)" [shape=box];
        "Present findings to human" [shape=box];
        "Human decision" [shape=diamond];
        "Spawn fix subagent (fresh context)" [shape=box];
        "Fix subagent through spec+quality review" [shape=box];
        "Round < 3?" [shape=diamond];
        "Escalate to human with all reports" [shape=box];

        "Start/verify dev server" -> "Detect evaluation mode";
        "Detect evaluation mode" -> "Spawn evaluator subagent (fresh context)";
        "Spawn evaluator subagent (fresh context)" -> "Present findings to human";
        "Present findings to human" -> "Human decision";
        "Human decision" -> "Spawn fix subagent (fresh context)" [label="fix it"];
        "Spawn fix subagent (fresh context)" -> "Fix subagent through spec+quality review";
        "Fix subagent through spec+quality review" -> "Round < 3?" ;
        "Round < 3?" -> "Spawn evaluator subagent (fresh context)" [label="yes"];
        "Round < 3?" -> "Escalate to human with all reports" [label="no"];
    }

    "More tasks?" [shape=diamond];
    "Final evaluation (all criteria)" [shape=box];
    "superpowers:finishing-a-development-branch" [shape=box style=filled fillcolor=lightgreen];

    "Read plan, identify checkpoints" -> "Detect dev server config";
    "Detect dev server config" -> "Dispatch implementer";
    "Is this a [checkpoint] task?" -> "Start/verify dev server" [label="yes"];
    "Is this a [checkpoint] task?" -> "More tasks?" [label="no"];
    "Human decision" -> "More tasks?" [label="looks good"];
    "Escalate to human with all reports" -> "More tasks?" [label="human resolves"];
    "More tasks?" -> "Dispatch implementer" [label="yes"];
    "More tasks?" -> "Final evaluation (all criteria)" [label="no"];
    "Final evaluation (all criteria)" -> "superpowers:finishing-a-development-branch";
}
```

## Setup

1. **Read the plan file** — extract all tasks, identify `[checkpoint]` annotations,
   note the `**Dev server:**` field from the plan header
2. **Create task list** — create todos for all tasks plus evaluation checkpoints
3. **Verify worktree** — must be in an isolated worktree
   (**REQUIRED:** superpowers:using-git-worktrees)

## Implementing Tasks

Delegate task implementation to `subagent-driven-development`:
- Dispatch implementer subagent per task
- Each goes through spec-review + code-quality-review
- Follow all `subagent-driven-development` conventions (see that skill)

**Do NOT** re-implement the inner loop. Use the existing skill as-is.

## At Each Checkpoint

When a `[checkpoint]` task completes (or after the final task):

### 1. Start/Verify Dev Server

- Check if the app is already running at the expected URL/port
- If not, start it using the plan's `**Dev server:**` field or auto-detect:
  1. `package.json` with `dev`/`start` script → `npm run dev`
  2. `manage.py` → `python manage.py runserver`
  3. `main.py`/`app.py` → `uvicorn main:app`
  4. `Makefile` with `dev`/`run` → `make dev`
  5. Nothing found → ask the human
- Start via Bash with `run_in_background`
- Poll with `curl --max-time 2` every 2s, up to 30s
- If not ready after 30s, report to human

### 2. Detect Evaluation Mode

See `evaluation-criteria.md` for detection rules. Check the `**Evaluate:**` line
content first, fall back to project structure scanning.

### 3. Dispatch Evaluator Subagent

Use the template in `evaluator-prompt.md`. Fill in:
- `{ACCEPTANCE_CRITERIA}` — from the checkpoint's `**Evaluate:**` line
- `{APP_ACCESS}` — URL/command from dev server config
- `{MODE}` — detected evaluation mode
- `{THRESHOLD}` — promptfoo threshold (default 80%)
- `{PREVIOUS_REPORT}` — previous evaluation report or "First evaluation"

**CRITICAL: Context isolation.**
- Spawn a NEW subagent (do not continue an existing one)
- Do NOT include implementation code or generator history
- The evaluator gets acceptance criteria and app access only

### 4. Present Findings to Human

Show the evaluation report and prompt:

```
## Checkpoint Evaluation: [name]

[paste evaluator's report]

**Round [N/3]. Options:**
1. **Continue** — evaluation passed or issues are acceptable, move to next tasks
2. **Fix** — dispatch a fix subagent to address the failures
3. **Intervene** — I'll take over manually
```

### 5. Handle Human Decision

**"Continue":** Proceed to next tasks in the plan.

**"Fix":** Dispatch a fix subagent:
- Reuse the `implementer-prompt.md` template
- Prepend an **Evaluation Feedback** section with the evaluator's `### Failures`
  (not the full report — just the actionable failures list)
- The fix subagent goes through the same spec-review + code-quality-review cycle
- After fixing, re-dispatch a NEW evaluator subagent (fresh context, receives
  previous report for regression checking)
- Fresh subagents each round — never continue previous evaluator/fix sessions

**"Intervene":** Pause the loop. Human works in the session directly.
Resume when human says to continue.

### 6. Escalation (3-Round Cap)

After 3 failed evaluate → fix rounds at a single checkpoint, escalate:
- Present all 3 evaluation reports (show progression or lack thereof)
- Show diff across fix rounds: `git diff <pre-checkpoint-sha>..HEAD`
- Show the original acceptance criteria
- Ask human how to proceed

## Final Evaluation

After all plan tasks complete, run a comprehensive evaluation:
- Acceptance criteria = ALL `**Evaluate:**` lines from ALL checkpoints in the plan
- This catches regressions from later tasks breaking earlier work
- Same evaluation loop applies (human-in-the-loop, 3-round cap)

## Server Crash Recovery

If the evaluator reports connection failures mid-evaluation:
1. Restart the dev server
2. Re-run the current evaluation round
3. This does NOT count toward the 3-round cap

## Red Flags

**Never:**
- Let the evaluator see implementation code or generator history
- Continue the same evaluator subagent across rounds (always fresh)
- Skip evaluation at a checkpoint (the whole point of this skill)
- Auto-fix without human approval (human-in-the-loop is mandatory)
- Count server crash recovery toward the 3-round cap
- Run evaluation without verifying the app is accessible first
- Skip the final comprehensive evaluation

**If evaluation consistently fails:**
- Don't keep spawning fix subagents past the 3-round cap
- Escalate to human with full context
- The problem may be in the plan, not the implementation

## Integration

**Required workflow skills:**
- **superpowers:using-git-worktrees** — isolated workspace before starting
- **superpowers:subagent-driven-development** — inner implementation loop (per-task)
- **superpowers:finishing-a-development-branch** — merge/PR after all evaluations pass

**Evaluator uses:**
- Playwright MCP tools (for UI evaluation)
- Bash (for functional and promptfoo evaluation)

**Fix subagent uses:**
- **superpowers:test-driven-development** — TDD for fixes

**Plans created by:**
- **superpowers:writing-plans** — generates plans with `[checkpoint]` annotations
