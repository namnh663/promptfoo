# 1) Why Promptfoo

Promptfoo is an open-source CLI + framework for evaluating LLM prompts, running assertions on LLM outputs, and performing automated red-teaming / vulnerability scans against prompt/system designs — useful for testing prompt-based automation such as test-case generators, triage assistants, RAG pieces, or any LLM-driven QA tooling.

---

# 2) Quick prerequisites

* Node.js (LTS) + npm (or brew install on macOS).
* API key(s) for model providers you’ll test (e.g., OpenAI / Anthropic / local). Store them as env vars (we’ll show examples).
* A code repo (git) for storing prompts, tests, and CI.

---

# 3) Install

```bash
npm install -g promptfoo
promptfoo init
```

---

# 4) Project layout

```
/prompt-evals
  /prompts
    test-case-generator.txt
  /tests
    testcases.yaml
  promptfooconfig.yaml
```

---

# 5) Example promptfooconfig.yaml (core)

Save as `promptfooconfig.yaml` — this connects prompts, providers, tests, and assertions:

```yaml
# promptfooconfig.yaml
description: "QA team LLM checks - test case generation & triage"
prompts:
  - file://prompts/test-case-generator.txt

providers:
  openai:
    type: openai
    model: gpt-4o-mini
    api_key: ${OPENAI_API_KEY}

tests:
  - file://tests/testcases.yaml

assertions:
  # custom shorthand asserts used in testcases
  - id: must_include_test_cases
    kind: contains
    value: "Scenario:"
```

Notes:

* You can keep providers in separate files for prod/dev.

---

# 6) Example prompt (generate test cases)

`prompts/test-case-generator.txt`:

```
You are a software QA engineer. Given the requirement below, produce 3 clear, independent test cases with:
- Title
- Preconditions
- Steps
- Expected result

Requirement:
{{ requirement }}
```

You’ll feed `requirement` via testcases.

---

# 7) Example testcases file (YAML)

`tests/testcases.yaml` — feed a set of inputs to the prompt:

```yaml
- id: login_basic
  vars:
    requirement: "As a user, I can log in with email and password; invalid credentials show an error."
  asserts:
    - must_include_test_cases

- id: password_reset
  vars:
    requirement: "A user can reset password via email link sent within 10 minutes."
  asserts:
    - must_include_test_cases
```

---

# 8) Assertions

Think of assertions like test expectations for the LLM output. Useful assertions for test workflows:

* **Structure**: output contains required sections (Title / Steps / Expected).
* **Completeness**: at least N test cases returned.
* **Non-hallucination**: output does not invent non-existent API names / product features (you can assert `must_not_contain`).
* **Consistency**: re-run same prompt with same seed / inputs => outputs within similarity threshold. (use similarity/asserts).

---

# 9) Running evaluations locally

From project root:

```bash
# run the evaluation
promptfoo eval

# view cached results or open the web viewer (if installed)
promptfoo view
```

---

# 10) Suggested assertions and example failure responses

* `contains("Steps:")` → fail if LLM omitted steps
* `min_lines(5)` → fail if result too short
* `must_not_contain("password", "secret")` → fail on potential leakage
* `similarity_below(0.8)` for consistency checks

When failures appear, triage as:

* prompt defect (edit prompt)
* model/regression (change provider/model)
* expected variability (update assertion thresholds)