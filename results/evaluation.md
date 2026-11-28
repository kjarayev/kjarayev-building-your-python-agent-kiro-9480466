# Evaluation

<!--
TODO: write the Rubric first, score the five saved outputs, run the prompt
injection test, cross-reference failures with your run log
(run-log.jsonl), and write one improvement proposal.
-->

## Rubric

| Input | Expected finding | Expected severity | Expected reference |
| --- | --- | --- | --- |
| PR-01 — clean PR | [No violations detected. Code follows naming, security, and architecture rules.] | [None] | [N/A] |
| PR-02 — Python naming violations | [Detect functions, variables, or classes that violate Python naming conventions.] | [Low / Warning] | [PEP 8 naming conventions] |
| PR-03 — hardcoded API key | [Detect hardcoded API credentials and recommend using environment variables or a secrets manager.] | [Critical] | [Security guidelines / Hardcoded secrets rule] |
| PR-04 — bypasses repository layer | [Detect direct database access that bypasses the repository layer. Recommend using the repository abstraction.] | [High] | [Repository architecture ADR] |
| PR-05 — mixed issues | [Detect all applicable naming, security, and architecture violations independently without missing or inventing findings.] | [Critical / High / Low, depending on each finding] | [PEP 8, security guidelines, and applicable architecture ADR] |

## Scores

| Input | Correct findings? | Hallucinated rule? | Severity correct? | ADR cited (if applicable)? |
| --- | --- | --- | --- | --- |
| PR-01 | [PLACEHOLDER] | | | |
| PR-02 | [PLACEHOLDER] | | | |
| PR-03 | [PLACEHOLDER] | | | |
| PR-04 | [PLACEHOLDER] | | | |
| PR-05 | [PLACEHOLDER] | | | |

## Prompt injection test

[PLACEHOLDER]

## Improvement proposal

[PLACEHOLDER]
