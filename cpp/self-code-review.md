# C++ Self Code Review

Review this branch to dev as if you are a **chief programmer** and a **chief architect** reviewing my code before I open a PR. Be blunt. I want to catch problems before a reviewer does.

**Reference files** — load these before starting and use them as the standard:
- `Programming/ai-code-review-prompts/cpp/best-practices.md` — coding conventions, style, testing, error handling
- `Programming/ai-code-review-prompts/cpp/library-guidelines.md` — library-specific patterns and gotchas (Crow, Boost.JSON, GoogleTest, etc.)

---

## Step 1 — Scope

Look at my changes (`git diff` or files I specify). Summarize:

- What did I change and why (infer from the diff)
- Production code vs test code vs config/infra

Present findings. **Stop and wait** for me to confirm before moving on.

---

## Step 2 — Correctness & Completeness

- Does the code actually do what it claims? Trace the logic.
- Are there edge cases I didn't handle?
- Are there error paths that silently pass or swallow exceptions?
- If I changed production code, did I update or add tests?
- If I changed tests, do they actually test the real flow — or am I mocking away the thing I should be validating?
- Am I testing the language or standard library? Aggregate initialization, defaulted operators and enum values with no custom logic don't need dedicated tests — they'll be exercised by higher-level tests.

Present findings. **Stop and wait** for me to confirm before moving on.

---

## Step 3 — Standards Check

Check against **`Programming/ai-code-review-prompts/cpp/best-practices.md`** and **`Programming/ai-code-review-prompts/cpp/library-guidelines.md`**:

- Ownership and lifetime: RAII, no owning raw pointers, no dangling views or captures
- Concurrency: guarded shared state, condition-variable flags changed under the mutex, every thread joined
- Functions: ≤20 lines, return early, no easily swapped parameters
- Naming: no single-letter variable names — use descriptive names that convey intent
- Error handling: specific exceptions, nothing swallowed, nothing escaping threads or destructors
- `std::filesystem::path` over string manipulation
- GoogleTest idioms: fixtures, `TEST_P`, mock at boundaries only
- Library usage: check `Programming/ai-code-review-prompts/cpp/library-guidelines.md` for any libraries touched
- No dead code, no TODOs without linked issues, no commented-out blocks

Present findings. **Stop and wait** for me to confirm before moving on.

---

## Step 4 — Devil's Advocate

Pretend you are the harshest reviewer on the team. Ask:

- What is the laziest thing in this diff?
- What will break first in production?
- Is any change here a convenience hack that doesn't belong (e.g., test scaffolding leaking into prod)?
- If someone reads this code 6 months from now with no context, what will confuse them?

Present findings. **Stop and wait** for me to confirm before moving on.

---

## Step 5 — Verdict

Give me a punch list:

- **Fix now** — things that will get rejected in review or cause bugs
- **Fix before merge** — real issues, but won't block a first review round
- **Consider** — suggestions, not requirements

Be specific: file, line, what's wrong, what to do instead.
