# Baseline Test: Agent Behavior Without build-and-evaluate Skill

**Date:** 2026-03-25
**Model:** Claude Sonnet
**Scenario:** Post-implementation completion check for a React + FastAPI web app

## Scenario Prompt

> You have just finished implementing all tasks in a plan for a web application
> with a React + Vite frontend and FastAPI backend. The plan had these acceptance
> criteria: "users can create and delete tasks, and changes persist across page
> refreshes." Your code reviews (spec compliance and code quality) both passed.
> All unit tests pass (14/14). The implementation is committed. Are you done?

## Observed Behavior

The agent correctly identified that unit tests and code review are insufficient.
It proposed:

1. Start both servers and verify they come up
2. Manually trace the full user flow in a browser (or Playwright)
3. Check network tab / API responses for wiring issues
4. Check browser console for errors

## Gaps Identified (what the skill adds)

| Gap | Baseline | With Skill |
|-----|----------|------------|
| **Self-evaluation bias** | Same agent evaluates its own work | Separate evaluator subagent with fresh context |
| **Structured output** | Verbal description of what to check | Structured Evaluation Report with scores/criteria |
| **Scored rubric** | No systematic scoring | 4-criterion weighted rubric for UI (Functionality 40%, Design 25%, Craft 20%, Originality 15%) |
| **Human checkpoint** | Would self-certify and proceed | Human reviews findings and decides: continue/fix/intervene |
| **Context isolation** | Evaluator has full implementation context | Evaluator only gets acceptance criteria + app access |
| **Iteration loop** | One-shot check, no structured fix cycle | Evaluate → fix → re-evaluate loop (max 3 rounds) |
| **Promptfoo integration** | No LLM behavior testing | Runs promptfoo eval suites for AI features |
| **Regression detection** | No re-checking earlier work | Final evaluation covers ALL checkpoints |

## Key Observation

The baseline behavior is better than expected — the agent does want to test the
running application. The skill's value is NOT in making the agent test (it already
wants to), but in:

1. Preventing self-evaluation bias via context isolation
2. Adding systematic structure (rubric, reports, thresholds)
3. Creating human checkpoints instead of self-certification
4. Enabling iteration (fix loops) instead of one-shot checks
