# Reflection Brief — Harness Engineering Capstone

**Name: Gaea Titus E**
**Date:18 November 2026**

Replace each `→` with your answer. **Every answer cites at least one artifact from your own runs** — a run ID, file path, token count, claim outcome, or test count. Uncited answers do not pass. 3–6 sentences each unless noted. Paste short artifact snippets where they help.

**Environment**

- Model(s): Claude Haiku 4.5 (claude-haiku-4-5-20251001)
- OS / Python: Vocareum Cloud Resources workspace; Python 3.13
- Approx. API spend: $0.0842

---

## Part 1 — Per-system

### System 1 — Agentic loop

1. **Loop control.** Quote the `stop_reason` sequence from one trace. Name the file and function that decides continue-vs-stop, and how.

   → In my System1 run, system1/claim_06_low_confidence_escalation.jsonl records the per-turn stop_reason sequence tool_use -> end_turn. On turn 1, stop_reason was tool_use, so the agent executed the requested tools, including lookup_policy and record_claim_fact; on turn 2, stop_reason was end_turn, so processing stopped.The continue-versus-stop logic is implemented in claims_intake/run.py, where the agent loop uses the structured stop_reason returned by the Claude API to determine whether another tool-processing turn is required or the loop should terminate.This demonstrates that the harness relies on the API's explicit control signal rather than attempting to infer completion from the model's response text. The behaviour is also supported by system1/system1-tests.txt,where my final System 1 implementation passed 30 tests.

2. **Anti-pattern.** Name one anti-pattern `test_antipatterns.py` checks for. What would break in your run if the loop used it?

   → test_antipatterns.py checks for the anti-pattern of using string/text membership checks on the model response to control the agent loop instead of using the structured stop_reason value. If the loop relied on response text, a phrase that happened to resemble a completion or tool signal could cause premature termination or unnecessary extra turns. In my system1/claim_06_low_confidence_escalation.jsonl trace, the control flow is explicit: turn 1 has stop_reason: "tool_use" and turn 2 has stop_reason: "end_turn". This demonstrates why using the API's structured stop_reason is more reliable than inspecting generated text to determine whether the loop should continue or stop.

3. **Tool design.** Pick two tools with overlapping inputs. How do the descriptions prevent misrouting? What did a structured tool error let the agent do that a generic string would not?

   → Two tools with potentially overlapping claim information are record_claim_fact and classify_claim. The record_claim_fact description instructs the agent to save individual claim facts using snake_case field names such as incident_date or location, whereas classify_claim uses those collected facts to determine the appropriate claim type and confidence. These distinct descriptions help prevent misrouting by separating fact collection from claim classification, even though both operate on information about the same claim. The System 1 tool interface also uses structured tool results, allowing the agent to distinguish a tool failure from ordinary conversational text and take an appropriate follow-up action rather than interpreting an arbitrary error message as a claimant response. In my system1/claim_06_low_confidence_escalation.jsonl artifact, the first turn records structured calls including record_claim_fact, while the overall trace demonstrates that tool execution remains part of the controlled tool_use → end_turn loop. 

4. **Your numbers.** Quote the turn count and cost for one claim. How does it differ from the README sample, and why?

   → For claim_05_auto_collision, my system1/summary.md from run 20261117_104113 reports 4 turns, 14,823 input tokens, 692 output tokens, and an estimated cost of $0.0193 USD. The claim was successfully routed as an auto claim with high severity. The README/sample run can vary because model responses and tool-call paths are nondeterministic, so the exact turn count and estimated cost do not have to match the sample exactly. Despite this variation, my final System 1 verification passed 30 tests in system1/system1-tests.txt, confirming that the required behavior remained correct.

### System 2 — Context strategy

5. **The reduction.** From `budget.json`: baseline tokens, assembled tokens, reduction %. Which section dominates the assembled context, and why keep it verbatim?

   →  

In system2/budget.json, my baseline context was 38,708 tokens and the assembled context was 16,827 tokens, giving a 56.53% reduction. The largest assembled section was active at 15,789 tokens, compared with case_facts at 204 tokens, resolved_refund at 430 tokens, and resolved_subscription at 422 tokens. The active section is kept verbatim because it contains the current unresolved conversation context where exact details may still be required, while resolved refund and subscription segments can be safely compressed into shorter summaries. The compression results also show refund decreasing from 12,334 to 417 tokens and subscription from 11,475 to 409 tokens, demonstrating that most of the reduction came from summarizing resolved material while preserving active context. My final System 2 suite passed 30 tests. 

6. **Summarize vs preserve.** State the rule for what gets summarized vs kept byte-exact, citing your per-section token numbers.

   → The strategy summarizes the resolved refund and subscription sections while preserving the active conversation section byte-exact. In system2/budget.json, the refund section was compressed from 12,334 input tokens to 417 output tokens, and the subscription section from 11,475 input tokens to 409 output tokens; in the assembled context these appear as 430 tokens and 422 tokens, respectively. The active section remains 15,789 tokens, while the extracted case_facts block uses 204 tokens. This approach compresses resolved information where a concise semantic summary is sufficient, while preserving the active conversation verbatim because its exact details may still be required for the unresolved issue. 

7. **Facts block.** Compare `eval.jsonl` to `eval_control.jsonl`. Which question regressed, and what does that prove?

   → Comparing system2/eval.jsonl with system2/eval_control.jsonl, Q6, “What is the structured status of the payment-method update issue (use the exact status token from the case record, not a paraphrase)?”, regressed in the control run. In the normal evaluation, all 6 questions passed (6/6), including Q6 with the exact expected status in_progress. In the control evaluation, Q1 still passed, but Q6 failed because the model could only infer that the issue remained active and explicitly stated that the exact status token was not available in the provided context. Therefore, the control missed 1 item, demonstrating that the explicit case-facts block preserves precise structured information that can otherwise disappear during context compression.

### System 3 — Claude Code config

8. **Path-scoped rules.** Quote the glob frontmatter from one rule file. Why is it better than a directory-level CLAUDE.md for cross-cutting conventions?

   → One path-scoped rule in .claude/rules/api.md contains the YAML frontmatter paths: ["src/api/**/*"], with the description “Conventions for Node.js API handlers.” This rule automatically loads when editing files under src/api/, so the API-specific conventions are applied only where they are relevant. Path scoping is better than adding another directory-level CLAUDE.md because the convention can follow matching files across the repository without duplicating instructions or adding unnecessary context to unrelated files. My system3/claude-structure.txt confirms the .claude/rules/api.md rule file, and system3/system3-tests.txt records 35 passing tests.

9. **Forked skill.** Quote the `context: fork` and `allowed-tools` lines. What does running forked + read-only buy you? What breaks without it?

   → system3/context-fork-evidence.txt confirms that the deploy-check skill declares context: fork, while system3/allowed-tools-evidence.txt documents its read-only allowed-tools configuration. Running the skill in a forked context isolates the deployment investigation from the parent session, preventing exploratory findings and temporary context from contaminating the main working context. The read-only allowlist also limits the skill’s blast radius by preventing activities such as pushing code, deploying, running migrations, or modifying project files. Without context: fork, investigation context could leak back into the parent session; without the read-only tool restriction, a diagnostic skill could accidentally perform consequential changes.

10. **Scope.** From the validator output: project-level vs user-level scope. Give one example of each from this config.

    → system3/validator-output.txt reports OK, confirming that my System 3 project configuration satisfies the supplied validator. A project-level example is .claude/commands/review.md, together with the repository's .claude/rules/ and .claude/skills/ configuration, because these files belong to this specific repository and travel with the project. The project configuration therefore applies shared review commands, path-scoped rules, and skills consistently to contributors working in the repository. A user-level configuration is not present in the project-scoped .claude tree I captured in system3/claude-structure.txt, so I do not claim a user-level file from this repository as evidence.

### System 4 — Orchestration

11. **Push work down.** Defects the SQL query returned vs warm-tier total. Name the indexed query. Why does the model never see the full history?

    → My System 4 shift analyzed 17 new defects since 2026-04-01T00:00:00Z, as recorded in system4/shift_scratchpad.jsonl. The warm tier contained 40 defects, so only 17 of 40 relevant records were pushed forward for model analysis. SQL performs this deterministic filtering before model invocation, using the warm-tier time-based defect query, so the model never needs to process the complete historical defect dataset. This reduces unnecessary context and keeps model attention focused on the defects relevant to the current shift. 

12. **Crash recovery.** The resume-vs-fresh decision and its staleness threshold (`recovery.py`). Why is a fresh start with an injected summary sometimes more reliable than resuming?

    → In shift_monitor/recovery.py, the resume-versus-fresh decision uses STALE_RESUME_THRESHOLD_MINUTES = 30. If the manifest contains an incomplete step and the last recorded step is 30 minutes old or less, the system returns resume; if the state is older than 30 minutes, already complete, or contains no steps, the system returns fresh. This behavior is explicitly tested in tests/test_us03_crash_recovery.py, including 29 minutes → resume, 30 minutes → resume, and 31 minutes → fresh. A fresh session with the previously captured findings injected as a summary is more reliable for stale work because the system does not depend on an old session context remaining valid while still preserving the important findings needed to continue. 

13. **Small state.** Byte size of your `hot_state.json`. Why does the budget matter for a system run once per shift, indefinitely?

    → system4/hot-state-size.txt records my hot_state.json at 965 bytes, safely below the project's 5 KB limit. This bounded state budget matters because the workflow runs once per shift indefinitely; allowing every shift to append detailed history would make the hot state and future context continuously grow. Instead, system4/hot_state.json retains only compact handoff information required across shifts, while the larger historical defect dataset remains in the warm tier. This keeps future shift executions predictable and prevents long-running state accumulation from increasing context size and operational complexity. 

---

## Part 2 — Synthesis

*Graded on connecting two or more systems. Cite a named file/artifact from each.*

14. **Three layers.** Point to a file/artifact for each layer and justify.
    → Model: System 2 represents the model layer because system2/eval.jsonl verifies whether the model can still reason correctly after context reduction. The context was reduced from 38,708 tokens to 16,827 tokens, a 56.53% reduction, while the normal evaluation still achieved 6/6 correct answers. 
    → Harness:System 1 represents deterministic harness control through the tool_use → end_turn sequence in system1/claim_06_low_confidence_escalation.jsonl, while System 3 adds harness boundaries through path-scoped rules and read-only allowed-tools.  
    → Orchestration:System 4 represents longer-lived coordination through system4/hot_state.json, system4/shift_scratchpad.jsonl, SQL pre-filtering, and crash-recovery logic. Together, the four systems separate model reasoning, execution/control boundaries, and cross-session workflow orchestration.

15. **Deterministic vs prompt.** Cite one behavior guaranteed in code (terminal tool, read-only allowlist, atomic write, byte budget) and one guided by prompt. When is each right?

    → Across the four systems, deterministic enforcement is used where correctness or safety should not rely only on model judgment. System 1 uses the structured API stop_reason to determine whether execution continues or terminates, System 3 restricts the deploy-check skill through its read-only tool allowlist, and System 4 uses code-based limits such as its 30-minute recovery threshold and bounded hot state. Prompt-based guidance is used for behavior requiring contextual judgment, such as System 3's .claude/rules/api.md instruction to “Validate the request body with bodySchema.parse(req.body) at the very top of the handler, before any other work.” Therefore, deterministic controls are appropriate for termination, permissions, state integrity, recovery, and safety boundaries, while prompt guidance is appropriate for coding conventions and reasoning behavior.

16. **Context, two faces.** Compare context management in System 2 (intra-session) and System 4 (cross-session) with cited numbers from both. Same principle, different mechanism — how?

    → System 2 manages context inside a long-running conversation, whereas System 4 manages context between sessions and shifts. system2/budget.json shows that System 2 reduced context from 38,708 baseline tokens to 16,827 assembled tokens, a 56.53% reduction, while system2/eval.jsonl retained 6/6 correct answers. System 4 uses a different mechanism: system4/hot-state-size.txt records only 965 bytes of hot state, while SQL filtering reduced the model's working set to 17 of 40 defects and the full historical dataset remained in the warm tier. Both systems therefore apply the same architectural principle, retain only the smallest high-value representation, but System 2 achieves this through summarization and selective verbatim preservation while System 4 uses SQL filtering and bounded persistent state.

17. **Reliability you can't see in one run.** Name one behavior a test guarantees that a single successful run would not reveal. Why does it matter before shipping?

    → The complete test suites expose reliability properties that successful individual runs cannot demonstrate. For example, System 4's crash-recovery tests verify the exact boundary behavior of 29 minutes → resume, 30 minutes → resume, and 31 minutes → fresh, which a normal successful shift run would not necessarily encounter. System 3's 35 tests also include test_ac_05_06_all_cited_file_paths_exist, checking a configuration invariant that one successful Claude Code invocation could easily miss, while System 1 and System 2 provide 30 tests each covering their agent-loop and context-strategy behavior. Across the project, my final verification produced 128 passing tests: System 1 = 30, System 2 = 30, System 3 = 35, and System 4 = 33, providing stronger reliability evidence than four happy-path demonstrations alone. 

18. **Blast radius.** Pick one system. What's the blast radius if it misbehaves, and what's the kill switch? Ground it in that system's tools, enforcement points, and state.

    → Blast radius is controlled differently across the systems but follows the same principle of limiting what can go wrong. In System 1, structured stop_reason control prevents an agent from continuing indefinitely once Claude returns end_turn; in System 2, context selection prevents unnecessary historical conversation data from entering the model while still preserving 6/6 evaluation accuracy. System 3 limits action capability through read-only allowed-tools and isolates deployment investigation with context: fork, while System 4 limits data exposure to 17 of 40 defects, constrains persistent hot state to 965 bytes, and abandons stale recovery after 30 minutes. Together, these controls provide multiple practical kill switches: stop the agent loop, restrict model context, remove tool access, isolate investigations, or force a fresh orchestration session instead of allowing one failure to propagate through the entire system. 

---

## Part 3 — Honest assessment

19. **What broke.** One thing that failed first try in your environment, and how you fixed it. (If nothing, what you checked to be sure.)

    → My first System 1 verification was run from the intermediate 01-loop/solution directory and resulted in 14 passed and 15 failed, with the first failure showing NotImplementedError("Exercise 2: write this AST audit"). I corrected this by using the completed 03-dynamic-decomposition/solution, where System 1 subsequently achieved 30 passing tests as recorded in system1/system1-tests.txt. I encountered the same issue in System 2 when 03-compress-with-budget/solution raised NotImplementedError("Exercise 4: implement position-aware assembly"); moving to 04-assemble-and-locate/solution resulted in 30 passing tests. This showed that the capstone evidence must be generated from the final completed exercise solution for each system rather than from an intermediate exercise directory.

20. **What you'd change.** One architectural decision you'd make differently, grounded in what you observed.
    → I would add a top-level capstone manifest or launcher that identifies the completed solution directory for each system and its expected verification result. In my workspace, the correct mappings were System 1 → 03-dynamic-decomposition/solution (30 tests), System 2 → 04-assemble-and-locate/solution (30 tests), System 3 → 04-plan-mode-and-explore-decision-doc/solution (35 tests), and System 4 → 04-fork-scratchpad/solution (33 tests). The intermediate directories are valid learning exercises but can still contain intentional NotImplementedError placeholders, which caused avoidable ambiguity during capstone execution. A manifest containing these four entry points and the expected 128 total passing tests would reduce setup errors without changing the underlying agent, context, configuration, or orchestration architectures. 
