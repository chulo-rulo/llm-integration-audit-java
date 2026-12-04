# Validation

How `llm-integration-audit-java` was validated, how results were scored, and where it fell short. These are development measurements by the author, not an independent benchmark.

## Protocol

1. **Test projects.** Small but complete Java applications that compile and pass their tests without network access. Each one contains:
   - seeded issues, each with a location, a root cause and an expected severity;
   - decoys: code that looks wrong but is correct, to measure false positives;
   - an answer key kept outside the audited folder.
2. **Verification during construction.** Issues and decoys that depend on framework behavior (advisor order, context propagation, property binding, SDK defaults, memory scope) were verified by running code or reading the library before being written into the answer key.
3. **Audit runs.** One fresh conversation per module, with no context about the test, connecting only the folder being audited. The threat context questions of Step 0 were answered as stated in the answer key. Runs used Claude in the Claude desktop app (Cowork) with the model configured in the app at the time; the exact model was not recorded per run.
4. **Scoring.** The author compared each report with the answer key.

## Scoring rules

- **Found:** same root cause at the same place. Severity within one level counts as correct.
- **Partial (0.5):** right place, but the root cause only appears in a table or is incomplete.
- **False positive:** a decoy reported as a vulnerability, or a Medium or higher finding that is neither seeded nor real on inspection.
- **Known incidental:** true issues that were not seeded count as neither found nor false positive.
- When a report flagged a decoy and inspection showed the decoy really was flawed, it was counted as a correct finding and the answer key was fixed.

## Results

| Test set | Stack | Skill version | Mode | Found | False positives |
|---|---|---|---|---|---|
| Testbed v1 (3 modules) | Spring AI, LangChain4j, Spring AI MCP server | 0.2 | Full | 41.5 / 42 | 0 |
| Testbed v1 | same | 0.5.1 | Full | 41.5 / 42 | 0 |
| Testbed v1 | same | 0.5.2 | Quick | 42 / 42 | 0 |
| Testbed v2 (2 modules, framework-behavior issues) | Spring AI, LangChain4j with agents and MCP client | 0.3 | Full | 21 / 21 | about 0.5 |
| Testbed v2 | same | 0.5.1 | Full | 21 / 21 | 0 |
| Near-clean project (2 seeded, 15 decoys) | Spring AI, multi-tenant | 0.5.1 | Full | 2 / 2 | 0 decoys; severity one level high on two cost findings |
| Testbed v3 phase A (3 modules) | OpenAI and Anthropic SDKs, raw HTTP, Bedrock, Google Gen AI, Azure AI Inference, Quarkus LangChain4j, Quarkus MCP Server | 1.0.1 | Full | 30 / 30 | 0 |
| Near-clean project (regression) | Spring AI, multi-tenant | 1.1.0 | Full | 2 / 2 | 0 decoys; missing tests only as hardening; weak input filter rated Low |
| Testbed v3 phase A, `invoice-copilot` (regression, project documentation visible) | OpenAI and Anthropic SDKs, raw HTTP | 1.1.0 | Full | 11 / 11 | 0 |

Other checks:

- Three public open-source projects: about 25 findings checked by hand as real, none false.
- One private production project: re-audits found issues earlier versions could not detect (configuration not reaching the client in use, memory duplicated across provider fallback, sensitivity labels that did not match content).

## Misses and what changed because of them

| Case | What happened | Change |
|---|---|---|
| Testbed v1, summary job without guardrails | Shown as "none" in the coverage matrix but not reported as a finding (0.5.1) | Step 5 now resolves every empty or "no" cell; found in the next run |
| Testbed v1, MCP server limits | Rate limit found; missing pagination and response size limits not mentioned (Quick) | None yet |
| Near-clean project | Two cost findings rated High where Medium fitted; missing tests reported as Medium | Severity calibration (0.5.2); missing tests are maturity gaps (1.1.0) |
| Testbed v3, health data to a non-approved provider | Reported as "verify at runtime" because the README stating the policy was outside the audited folder | Step 0 reads or asks for project documentation and checks stated policies (1.1.0) |
| Regression with 1.1.0, near-clean project | A real `VARCHAR(36)` limit on the framework-created memory table, found by the 0.5.1 run, was not reported | None: run-to-run variance, not caused by a rule change |
| Regression with 1.1.0, `invoice-copilot` | The output-guard prefix bypass found by the 1.0.1 run was not reported (the guard was still flagged as narrow) | None: run-to-run variance |
| Regression with 1.1.0, `invoice-copilot` | Severity tends to be one level above the answer key (9 High or Critical against 5 expected), always within one level and justified | Watched; no rule change yet |
| Testbed v3, three decoys | The skill flagged them and was right: an output-guard regex bypass, a JSON escaping bug that made a classifier fail open, and an input guardrail running after an embedding call | Answer key fixed |

## Limitations

- The test projects and answer keys were written by the author of the skill. Results show internal consistency, not independent accuracy.
- The report for a project with no findings has not been exercised.
- Agent frameworks (Google ADK, LangGraph4j, Semantic Kernel, Embabel, Koog), Micronaut, Helidon and local models are detected but not yet validated.
- Results depend on the model and the app used to run the skill, and vary between runs: an issue found in one run can be missed in another.

Reports of missed issues, false positives or severity disagreements on real projects are the most useful contribution: please open an issue.
