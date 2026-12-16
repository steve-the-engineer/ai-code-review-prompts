# C++ PR Deep Review

Review PR #{number} using the phased workflow below. Do not skip phases. Do not start the next phase until I say so.

**Reference files** — load these before starting and use them as the standard for Phase 3:
- `Programming/ai-code-review-prompts/cpp/best-practices.md` — coding conventions, style, testing, error handling
- `Programming/ai-code-review-prompts/cpp/library-guidelines.md` — library-specific patterns and gotchas (Crow, Boost.JSON, GoogleTest, etc.)

---

## Phase 1 — Understand

Get the PR diff and details. Then give me:

- One-paragraph summary of what this PR does
- List of production code changes vs test-only changes
- Any external/infrastructure changes (CI, config, dependencies)

Present findings. **Stop and wait.** I will ask questions to build my understanding before we go further.

---

## Phase 2 — Surface Review

Review the PR for obvious issues. Flag:

- TODOs, FIXMEs, or temp code left in
- Security concerns (hardcoded secrets, injection risks, exposed filesystem)
- Dependency changes and their blast radius
- Config/CI changes that affect more than this PR intends
- Naming, spelling, or copy-paste errors

Present findings. **Stop and wait** for me to confirm or dismiss before moving on.

---

## Phase 3 — Deep Review

Think like a **chief programmer** and a **chief architect**. Review the diff independently - Q&A from earlier phases was for *my* understanding, not a substitute this review. For each area below, state your finding and your reasoning.

### 3a. Production Code

- Does each change serve the stated PR goal, or is it a convenience hack for something else (e.g., test scaffolding leaking into prod)?
- Are there behavioral side effects for existing callers?
- Is the change safe to roll back independently?

### 3b. Tests — Real Coverage vs Theater

This is the most important section. For every test, answer:

1. **Does this test exercise the real flow?** Trace the call from the test through to the code under test. If the implementation changes in a meaningful way, will this test fail? If not, it's not testing anything.
2. **Is it mocking away the thing it should be testing?** Mocks are for isolating boundaries (network, disk, external services). If a test mocks the function it's supposed to validate, flag it. Spies that wrap the real function and capture args are fine.
3. **What breaks this test?** List the specific production changes that would cause a failure. If the answer is "almost nothing" or "only a rename", the test has low value.
4. **Is it testing the language or standard library?** Flag tests that only verify aggregate initialization, defaulted operators, enum values, or getters on types with no custom logic. These are testing C++, not the project.

### 3c. C++ Best Practices

Check against **`Programming/ai-code-review-prompts/cpp/best-practices.md`** and **`Programming/ai-code-review-prompts/cpp/library-guidelines.md`**. Key areas:

- Ownership and lifetime: RAII, no owning raw pointers, no dangling views, references or lambda captures
- Concurrency: shared state guarded by one named mutex, condition-variable flags changed under that mutex, every thread joined
- Functions: ≤20 lines, return early, no adjacent same-type parameters that are easy to swap
- Naming: descriptive names that convey intent, no single-letter names
- Error handling: specific exceptions, no swallowed errors, no exceptions escaping threads or destructors
- `std::filesystem::path` over string manipulation, `std::error_code` overloads where failure is expected
- GoogleTest idioms: fixtures, `TEST_P`, temp directories cleaned up, no sleeps as synchronization
- Mock at boundaries only, never internal implementation
- Library usage: check `Programming/ai-code-review-prompts/cpp/library-guidelines.md` for any libraries used in the PR

### 3d. Devil's Advocate

Challenge the PR from the perspective of someone who thinks it should NOT be merged. Ask:

- What is the strongest argument against merging this as-is?
- What is the most likely way this PR causes a problem 3 months from now?
- If you had to cut 40% of this PR to ship faster, what would you cut and why?

Present findings. **Stop and wait.**

---

## Phase 4 — Verdict

After all phases, give a final summary:

- **Must fix before merge** — blocking issues
- **Should fix** — real problems that can be followed up but are not blocking
- **Nitpicks** — style or preference, take-or-leave

End with a clear **APPROVE**, **REQUEST CHANGES**, or **NEEDS DISCUSSION** recommendation.
