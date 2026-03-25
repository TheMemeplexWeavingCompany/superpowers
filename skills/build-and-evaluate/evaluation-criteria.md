# Evaluation Criteria Reference

## Mode Detection

Determine evaluation mode from the checkpoint's `**Evaluate:**` line content,
with project structure as fallback.

**Priority order:**
1. `**Evaluate:**` mentions UI/clicking/visual/screenshot/navigation → Playwright
2. `**Evaluate:**` mentions API/endpoint/CLI/command/curl → Functional
3. `**Evaluate:**` mentions LLM/AI/prompt/eval/assertion → Promptfoo
4. Fallback: scan project for frontend files → Playwright;
   scan for `promptfooconfig.yaml` → Promptfoo; otherwise → Functional

**Multiple modes can apply at a single checkpoint.** When combined, all must pass.

### Frontend Detection (Playwright fallback)

Look for any of: `index.html`, `src/App.tsx`, `src/App.vue`, `src/App.jsx`,
`src/main.tsx`, `src/main.ts`, `package.json` with `react`/`vue`/`svelte`/`preact` dependency.

### Promptfoo Detection (fallback)

Look for: `promptfooconfig.yaml`, `promptfooconfig.yml`, `promptfooconfig.json`

## Playwright Mode — Scored Rubric

| Criterion | Weight | What to Check |
|---|---|---|
| Functionality | 40% | Can the user complete core tasks? Buttons work, forms submit, data persists, navigation works |
| Design Quality | 25% | Coherent visual identity — colors, typography, layout consistency across views |
| Craft | 20% | Technical polish — loading states, error handling, responsive behavior, contrast, spacing |
| Originality | 15% | Evidence of custom decisions vs generic template output |

**Scoring:** Each criterion scored 1-10.
**Per-criterion fail:** Score < 6/10 flags the criterion as needing work.
**Overall pass threshold:** Weighted average >= 7/10.

### Scoring Guidance

**10:** Exceptional — delightful, no issues
**8-9:** Strong — minor issues only
**6-7:** Acceptable — works but has noticeable gaps
**4-5:** Below standard — significant issues affect usability
**1-3:** Broken — core functionality missing or unusable

## Functional Mode — Pass/Fail

Each acceptance criterion from the `**Evaluate:**` line is tested individually.

**Per-criterion result:** PASS or FAIL with evidence (command run, output received, expected vs actual).
**Overall:** Any FAIL = overall FAIL.

## Promptfoo Mode — Threshold

**Command:** `npx promptfoo eval --output json > /tmp/promptfoo-results.json`
**Default pass threshold:** 80% of assertions pass.
**Configurable:** Plan can specify a different threshold (e.g., `promptfoo eval passes (90% threshold)`).

## Evaluation Report Format

All evaluator subagents MUST produce reports in this structure:

~~~markdown
## Evaluation Report

**Checkpoint:** [checkpoint name from plan]
**Round:** [N/3]
**Mode(s):** playwright | functional | promptfoo
**Overall:** PASS | FAIL

### Criteria Results

| Criterion | Result | Score | Evidence |
|---|---|---|---|
| [name] | PASS/FAIL | [N/10 or N/A] | [what was observed] |

### Failures (if any)

1. **[failure title]**
   - **What:** [description of what's broken]
   - **Steps to reproduce:** [how the evaluator found it]
   - **Expected:** [what should happen]
   - **Actual:** [what happened instead]
   - **Screenshot:** [path, if UI] or N/A

### Promptfoo Results (if applicable)

- **Pass rate:** [X/Y assertions passed] ([Z%])
- **Failed assertions:**
  - [assertion name]: expected [X], got [Y]

### Summary

[2-3 sentence summary of overall quality and what needs fixing]
~~~

## Dev Server Lifecycle

### Plan Header Field

Plans using `build-and-evaluate` should include:

```
**Dev server:** `npm run dev` (port 5173, ready when "Local: http://localhost:5173" appears)
```

### Auto-Detection (when plan omits Dev server field)

1. Check `package.json` for `dev` or `start` script → `npm run dev`
2. Check for `manage.py` → `python manage.py runserver`
3. Check for `main.py` or `app.py` → `uvicorn main:app` / `python app.py`
4. Check for `Makefile` with `dev` or `run` target → `make dev`
5. If nothing found → ask the human

### Server Readiness

Start dev server via Bash with `run_in_background`. Poll URL with
`curl --max-time 2` every 2 seconds, up to 30 seconds.
If not ready after 30s, report to human.

### Server Already Running

If the URL responds before startup attempt, skip startup.

### Server Crash During Evaluation

If evaluator reports connection failures, orchestrator restarts the dev server
and re-runs the current evaluation round (does not count toward 3-round cap).
