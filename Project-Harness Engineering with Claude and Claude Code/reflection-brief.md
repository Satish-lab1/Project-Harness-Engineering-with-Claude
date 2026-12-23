# Reflection Brief — Harness Engineering Capstone

**Name:** Satish Kumar Pampana
**Date:** 2026-12-23

Replace each `→` with your answer. **Every answer cites at least one artifact from your own runs** — a run ID, file path, token count, claim outcome, or test count. Uncited answers do not pass. 3–6 sentences each unless noted. Paste short artifact snippets where they help.

*Citation note:* `evidence/...` paths are in the ZIP. Paths such as `claims_intake/loop.py` or `shift_monitor/warm.py` are code in the course `solution/` folders, which are not in the ZIP.

**Environment**

- Model(s): `claude-haiku-5-5` for claims intake (`evidence/1-claims-intake/summary.md`) and the retail case-facts call (`evidence/2-retail-context/run-20261223-101951/case_facts_call.json`). The retail eval and compression model is not recorded in the artifacts. System 4 ran with `--recorded-response`, so it made no live model call.
- OS / Python: Linux 4.19.0-gvisor; Python 3.13.18 (header line of every `pytest.txt`).
- Approx. API spend: Claims $0.0204 (estimated, `summary.md`). Retail: not recorded. Each eval call was about 22.6k–22.9k input tokens (`eval.jsonl`, `eval_control.jsonl`), but I did not price it. System 4: $0 (recorded response).

---

## Part 1 — Per-system

### System 1 — Agentic loop

1. **Loop control.** Quote the `stop_reason` sequence from one trace. Name the file and function that decides continue-vs-stop, and how.
   → The trace `evidence/1-claims-intake/traces/claim_01_kitchen_fire.jsonl` runs `tool_use, tool_use, tool_use, tool_use, end_turn` over turns 1–5. The decision is in `claims_intake/loop.py`, `run()`: `end_turn` returns, `tool_use` executes the tools and continues, and any other value raises `UnexpectedStopReason`. There is no turn-count cap; `budget.check()` runs each turn as the safety net. The `summary.md` row for claim_01 shows `turns=5`, which matches the trace.

2. **Anti-pattern.** Name one anti-pattern `test_antipatterns.py` checks for. What would break in your run if the loop used it?
   → The test `test_no_integer_literal_iteration_cap_in_loop` passes (`evidence/1-claims-intake/pytest.txt`). If the loop used a fixed cap of 4 turns, claim_03 would break. Its trace (`evidence/1-claims-intake/traces/claim_03_water_damage.jsonl`) calls `route_to_adjuster` on turn 5 and ends on turn 6, so a 4-turn cap would stop it before the terminal call, and the backstop would escalate a claim that should have routed to `property_damage`. A cap of 5 would still route it, so 5 is not the breaking point. This is my derivation from the trace, not a run I executed with a cap.

3. **Tool design.** Pick two tools with overlapping inputs. How do the descriptions prevent misrouting? What did a structured tool error let the agent do that a generic string would not?
   → `classify_claim` and `route_to_adjuster` both take a claim type; the route's `queue` is an enum from the same `CLAIM_TYPES` list. The `route_to_adjuster` description says "TERMINAL TOOL," and routing is refused without a prior classification (`test_routing_requires_classification_and_severity` passes). In claim_01, turn 2 of the trace calls `request_clarification` with a single candidate. The handler returns a permanent, non-retryable error before recording anything (`claims_intake/tools.py` around line 270), which is why `summary.md` shows 0 clarifications for claim_01. The agent then classified at 0.92 confidence on turn 3 rather than retrying. The trace stores only tool calls, not results, so the error text is inferred from the code.

4. **Your numbers.** Quote the turn count and cost for one claim. How does it differ from the README sample, and why?
   → Claim_01 took 5 turns, 23,584 input tokens, 1,585 output tokens, and an estimated $0.0032 (`evidence/1-claims-intake/summary.md`). The README gives no per-claim turn or cost sample, only the 30-test count and 8 fixtures, so there is no README figure to compare against. Input tokens grow each turn because the full message list is resent: the trace shows 3,458 → 4,241 → 4,653 → 5,495 → 5,737. Claim_03 took 6 turns and one clarification, which is the longest path in this run.

### System 2 — Context strategy

5. **The reduction.** From `budget.json`: baseline tokens, assembled tokens, reduction %. Which section dominates the assembled context, and why keep it verbatim?
   → `evidence/2-retail-context/run-20261223-101951/budget.json` reports a baseline of 52,347 tokens, an assembled total of 22,786, and a 56.47% reduction, above the README's ≥50% target. The README's "~47k baseline" is not what I measured. The active section is 21,374 tokens, about 94% of the assembled context (case_facts 270, resolved_refund 618, resolved_subscription 545). It stays verbatim because it is the turn the model must answer against, and `evidence/2-retail-context/pytest-post-run.txt` confirms `test_active_segment_byte_exact` passes. The per-section numbers sum to 22,807, 21 tokens more than the total, because sections are counted separately.

6. **Summarize vs preserve.** State the rule for what gets summarized vs kept byte-exact, citing your per-section token numbers.
   → Closed issues are summarized: `resolved_refund` is 618 tokens and `resolved_subscription` is 545 in `budget.json`. The active issue (21,374 tokens) and the structured case-facts block (270 tokens) are kept exact, because the case-facts block holds the exact tokens later questions need. The docstring in `retail_context/assemble.py` sets a ≤500-token limit per resolved section, and both summaries exceed it (618 and 545). I have not changed or re-run anything to fix that.

7. **Facts block.** Compare `eval.jsonl` to `eval_control.jsonl`. Which question regressed, and what does that prove?
   → `eval_control.jsonl` contains only two questions, Q1 and Q6, not all six, because the control set is limited to those two. Q6 regressed: without the case-facts block it returned "unknown" and marked `passed: false`, while `eval.jsonl` returns `payment_update_status: in_progress` with `passed: true`. The control prompt is 263 tokens shorter (22,618 vs 22,881), which is about the 270-token case-facts block. Q1 passed in the control only because "22.14" appears in its answer, so it is a weak check. What this proves is that the exact status token lives only in the case-facts block, and removing that block makes the model unable to recover it.

### System 3 — Claude Code config

8. **Path-scoped rules.** Quote the glob frontmatter from one rule file. Why is it better than a directory-level CLAUDE.md for cross-cutting conventions?
   → `evidence/3-claude-code-config/.claude/rules/tests.md` has `paths: - "**/*.test.tsx"` and `- "**/*.test.ts"`. `pytest.txt` shows `test_ac_02_06_test_file_matches_react_and_tests PASSED`. The project's `CLAUDE.md` says tests are co-located ("`Foo.tsx` lives next to `Foo.test.tsx`"), so a directory-level file would need copies in `src/components`, `src/api`, and every other folder with tests. One glob covers all of them.

9. **Forked skill.** Quote the `context: fork` and `allowed-tools` lines. What does running forked + read-only buy you? What breaks without it?
   → `evidence/3-claude-code-config/.claude/skills/deploy-check/SKILL.md` has `context: fork`, and its `allowed-tools` list is Read, Grep, Glob, and seven `Bash(git …)` or `Bash(gh pr …)` patterns, with no Edit, Write, or push. Forking keeps the file listings and diff output out of the main session, and read-only means a check cannot change the tree it is judging. Without the read-only list, a check could modify files mid-verdict; without the fork, its discovery output would fill the main context. I did not capture a `/deploy-check` run, so this is the rationale in SKILL.md rather than something I observed.

10. **Scope.** From the validator output: project-level vs user-level scope. Give one example of each from this config.
    → `evidence/3-claude-code-config/validator-output.txt` contains only `OK`; it does not list scope. The scope evidence is the scope table in `evidence/3-claude-code-config/CLAUDE.md`. The validator's check in `ecommerce_team_config/claude_md.py` requires `CLAUDE.md` to distinguish project-level from user-level scope. Project-level example: `./CLAUDE.md` and `.claude/rules/tests.md`, which live in git and are shared. User-level example: a personal `/morning` command under `~/.claude/commands/`, which CLAUDE.md names as the kind of thing that belongs there.

### System 4 — Orchestration

11. **Push work down.** Defects the SQL query returned vs warm-tier total. Name the indexed query. Why does the model never see the full history?
    → `evidence/4-shift-monitoring/shift-output.txt` and `shift_scratchpad.jsonl` both report 17 new defects, out of 40 rows seeded in the warm tier (the note in `shift-output.txt`). The query is `WarmStore.defects_since` in `shift_monitor/warm.py`: `SELECT * FROM defects WHERE ts > ? ORDER BY ts DESC LIMIT ?`, backed by `idx_defects_ts`. `evidence/4-shift-monitoring/pytest.txt` shows `test_defects_since_uses_index_and_does_not_load_full_table PASSED`. The model never sees the full history because `gather_new_defects` in `shift_monitor/pipeline.py` passes straight through to that SQL, and the prompt contains only those rows plus the hot state. I did not capture an `EXPLAIN QUERY PLAN` output, and the warm database is not in the evidence.

12. **Crash recovery.** The resume-vs-fresh decision and its staleness threshold (`recovery.py`). Why is a fresh start with an injected summary sometimes more reliable than resuming?
    → I have no crash-recovery run in my evidence, so I have no resume or fresh decision from an actual run. The rule in `shift_monitor/recovery.py`: no steps or `complete` gives fresh; a last step within 30 minutes gives resume; anything older gives fresh with the manifest's findings injected as a summary. `evidence/4-shift-monitoring/pytest.txt` shows `test_threshold_constant_is_30_minutes PASSED`, `[30-False-resume] PASSED`, and `[31-False-fresh] PASSED`. A stale partial resume carries assumptions from a shift state that may no longer hold, while a fresh start with only the captured findings gives the model a clean context. That is the design argument, not something my run showed.

13. **Small state.** Byte size of your `hot_state.json`. Why does the budget matter for a system run once per shift, indefinitely?
    → `evidence/4-shift-monitoring/hot_state_size.txt` and `hot_state.json` both show 965 bytes, about 19% of the 5,120-byte `HOT_STATE_BYTE_BUDGET` in `shift_monitor/state.py`. The file holds 17 defect hashes, below the 20-hash cap (`MAX_RECENT_HASHES`). It is read into every prompt and rewritten every shift, so growth compounds indefinitely; the hash cap bounds the list, and `_trim_to_budget` in `pipeline.py` bounds the rest. That trim drops `active_alerts` from the end when over budget, so a limit hit would silently remove alerts. I would want that surfaced.

---

## Part 2 — Synthesis

*Graded on connecting two or more systems. Cite a named file/artifact from each.*

14. **Three layers.** Point to a file/artifact for each layer and justify.
    → Model: `evidence/1-claims-intake/traces/claim_01_kitchen_fire.jsonl`, turn 3, where the model chose `classify_claim` at 0.92 confidence. The model decides the claim type and confidence, and nothing else in the stack does.
    → Harness: `claims_intake/loop.py` `run()` and the enum-checked handlers in `claims_intake/tools.py`, with `evidence/1-claims-intake/pytest.txt` showing 30 passed. The harness enforces the loop contract and rejects malformed tool calls, regardless of what the model wants.
    → Orchestration: `shift_monitor/pipeline.py` `run_shift()`, which does the SQL pre-filter, one model call, and atomic state write. Its outputs are `evidence/4-shift-monitoring/hot_state.json` and `shift_scratchpad.jsonl`.

15. **Deterministic vs prompt.** Cite one behavior guaranteed in code (terminal tool, read-only allowlist, atomic write, byte budget) and one guided by prompt. When is each right?
    → Guaranteed in code: `write_atomic` in `shift_monitor/state.py` (temp file, `fsync`, `os.replace`) and its byte-budget `ValueError`, which `evidence/4-shift-monitoring/hot_state_size.txt` (965 bytes) is consistent with. Guided by prompt: the shift's `threshold_statuses` and `active_alerts` are model-authored. `hot_state.json` contains `"defect_rate_per_shift": "ALARM"` and an alert to "escalate to HIGH," and no code checks either against the 17 SQL rows. Code is right where a rule must hold on every run (write safety, size, one terminal action). The prompt is right for judgment, such as classifying a claim or summarizing a shift. The shift's status flags are a case where I'd move the judgment into code.

16. **Context, two faces.** Compare context management in System 2 (intra-session) and System 4 (cross-session) with cited numbers from both. Same principle, different mechanism — how?
    → System 2 (intra-session): `budget.json` goes from 52,347 to 22,786 tokens by summarizing closed issues and keeping the active one verbatim. System 4 (cross-session): `hot_state.json` at 965 bytes carries only decision-relevant state, while the warm tier holds 40 rows and only 17 enter the prompt through a date-filtered SQL query. The principle is the same: keep the small, decision-relevant state verbatim in front of the model and keep the bulk outside the prompt. The mechanisms differ. System 2 uses a model call to compress and counts tokens; System 4 uses a byte cap, a hash cap, and an indexed query.

17. **Reliability you can't see in one run.** Name one behavior a test guarantees that a single successful run would not reveal. Why does it matter before shipping?
    → `test_run_backstop.py::test_claim_without_terminal_tool_is_escalated` passes (`evidence/1-claims-intake/pytest.txt`). In my saved run the backstop never fired: `evidence/1-claims-intake/escalations.jsonl` records claim_06's reason as `unresolved_ambiguity` from the model's own `escalate_to_human`, not the backstop's "model ended its turn without a terminal action." A run where all eight claims reached a terminal state cannot show that an early `end_turn` is caught. Without the backstop, such a claim would be missing from both the queues and the escalations, and that is invisible in an otherwise clean run. Check it before shipping.

18. **Blast radius.** Pick one system. What's the blast radius if it misbehaves, and what's the kill switch? Ground it in that system's tools, enforcement points, and state.
    → System 1 (claims). Every write I saw in `claims_intake/tools.py` goes into the run directory: `route_to_adjuster` appends to `queues/<queue>.jsonl`, and escalations go to `escalations.jsonl`. A misbehaving model's worst case is a misroute, such as claim_05 being routed to `auto` at 0.95 confidence (`evidence/1-claims-intake/queues/auto.jsonl`), so the blast radius is one run directory's outputs. The kill switch is the token and wall-clock `Budget`, which `loop.py` checks every turn and which raises `BudgetExceeded` rather than truncating. `test_budget_raises_when_token_cap_exceeded` passes (`pytest.txt`).

---

## Part 3 — Honest assessment

19. **What broke.** One thing that failed first try in your environment, and how you fixed it. (If nothing, what you checked to be sure.)
    → The artifacts record no failure that broke on the first try, and I can't reconstruct one from them. All four `pytest.txt` files show passing runs (30, 30, 33, and 35 tests). On inspection, four things did not reconcile, and I have not fixed any of them: the `budget.json` section sum (22,807) does not equal the assembled total (22,786); the resolved summaries (618 and 545 tokens) exceed the ≤500 limit in `assemble.py`; `shift-output.txt` is a hand copy of terminal output, not a regenerated file, as its own note says; and `validator-output.txt` holds only `OK`. If something did fail for you, replace this answer with that, since I only have the artifacts.

20. **What you'd change.** One architectural decision you'd make differently, grounded in what you observed.
    → I would move the shift's status flags out of the model's output and into code. `hot_state.json` holds `threshold_statuses` (`"defect_rate_per_shift": "ALARM"`, `"lot_defect_concentration": "ALARM"`) and alert text that `shift_monitor/pipeline.py` takes from the model's JSON reply with no check against the 17 SQL rows. A wrong flag would be persisted and fed into every later prompt. The alert's "15/17 in past 60 days" figure is not checkable from the evidence, since the warm database is not included. Defect counts and thresholds are deterministic and can be computed in SQL, leaving the model to write the narrative. I would also stop `_trim_to_budget` from silently dropping alerts when the state is over budget.
