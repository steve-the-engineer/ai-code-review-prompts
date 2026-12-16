# C++17 Project Conventions

## Principles

- Write code that is obvious to read, not clever to write.
- Every function does one thing. If you need the word "and" to describe it, split it.
- Fail fast, fail loud. No silent swallowing of errors.
- Design for testability: inject dependencies, keep I/O at the edges.

---

## Style & Structure

- Formatting is enforced by the repo's `.clang-format`. Code builds without warnings under `-Wall -Wextra`.
- Naming: No single-letter variable names. Use descriptive names that convey intent (e.g., `result` not `r`, `directory` not `d`).
- Include what you use. No `using namespace` or short global aliases in headers.
- Remove dead code — no commented-out blocks, no unused functions or members, no `TODO` without a linked issue.
- Headers hold declarations and small inline functions. Put real logic in `.cc` files.
- Keep mechanical changes (renames, reformatting) in their own commit or PR.

---

## Types & Interfaces

- Prefer types that make misuse a compile error: `enum class`, small structs, `std::optional`, `std::variant`.
- Avoid `std::any` when the set of types is known. If it is needed, document the stored type and test a mismatch.
- `const` by default. Mark single-argument constructors `explicit` unless the conversion is intended.
- `[[nodiscard]]` on results that callers must check.
- `override` on every overriding function. Virtual destructor on every polymorphic base.

---

## Ownership & Lifetime

- RAII for every resource. No owning raw pointers, no bare `new`/`delete`.
- `std::unique_ptr` by default; `std::shared_ptr` only for genuinely shared ownership.
- Views (`std::string_view`, spans) must not outlive their data. Check every stored view and every lambda that captures by reference or `this`.
- Declare members in dependency order: they are destroyed in reverse.

---

## Functions & Design

- ≤20 lines per function. Return early to reduce nesting. Exceptions require a comment explaining why.
- Avoid adjacent parameters of the same type. Group 4+ parameters into a struct.
- Pass cheap types by value, others by `const&`; take by value and `std::move` when storing.
- Prefer composition over inheritance.
- Anything that is common and repetitive across functions should be extracted.

---

## Error Handling & Logging

- Catch specific exceptions by `const&`. No empty `catch` blocks, and no `catch (...)` unless it rethrows or sits at a thread or process boundary.
- Handle errors at one layer, not multiple. Error messages name the file, key or value involved.
- Check `std::optional`, pointers and `find()` results before dereferencing.
- No exceptions out of destructors or thread entry functions: both call `std::terminate`.
- Use the project's logger, not `std::cout`. Never log secrets.

---

## Concurrency

- Name the mutex that guards each shared member. Document which thread owns unguarded state.
- Change any flag a condition variable waits on **while holding its mutex**, even if the flag is atomic. Otherwise the wakeup can be lost and the waiter blocks forever.
- Join every thread. No `detach()` on threads that use object state.
- Never call callbacks or do I/O while holding a lock.
- Signal handlers may only call async-signal-safe functions. Set a flag and do the work elsewhere.

---

## Security & Input

- Treat uploads, CLI arguments and config files as untrusted: validate size, type and file name before use.
- Never build shell commands from paths or input for `std::system`. Use the filesystem API or `exec` with an argument list.
- Bind servers to localhost unless remote access is required, and only start them when asked to.
- Don't use `assert` for runtime validation — it is removed when `NDEBUG` is defined.

---

## Testing

- **Arrange → Act → Assert**, separated by blank lines.
- Mock at boundaries (network, disk, external services), never internal implementation.
- `EXPECT_THROW` / `EXPECT_THAT` with a specific exception type or matcher.
- `TEST_P` or `TYPED_TEST` for multiple cases.
- Test error paths, edge cases, and empty inputs — not just the happy path.
- Don't test the language or standard library: no tests for plain aggregates, defaulted operators or enum values.
- Never use `==` for computed floating-point values — use `EXPECT_NEAR` or `EXPECT_DOUBLE_EQ`.
- No sleeps as synchronization. Wait on a condition, with a timeout.
- Give every CTest test a `TIMEOUT` so a deadlock fails quickly and by name.
- Run threaded code under ThreadSanitizer, and everything else under AddressSanitizer and UBSan.

---

## Reference

Library-specific patterns and gotchas: see `Programming/ai-code-review-prompts/cpp/library-guidelines.md`
