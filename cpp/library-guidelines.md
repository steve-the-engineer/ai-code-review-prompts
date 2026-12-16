# Library Guidelines

Reference guide for library-specific patterns and gotchas. Not loaded automatically — consult when working with these libraries.

---

## Standard threading

The #1 gotcha: changing a condition-variable flag without its mutex. The waiter can test the flag, see the old value, and go to sleep just after the notify. `join()` then hangs forever. Making the flag atomic does not help.

```cpp
// Wrong: the wakeup can be lost
void Stop() {
    running_ = false;
    cv_.notify_all();
}

// Right
void Stop() {
    {
        std::lock_guard<std::mutex> lock(mutex_);
        running_ = false;
    }
    cv_.notify_all();
}
```

---

## Crow

- Binds to `0.0.0.0` by default. Call `.bindaddr("127.0.0.1")` for local-only servers.
- Installs its own SIGINT/SIGTERM handlers. Call `.signal_clear()` if the application has its own.
- With `.multithreaded()`, route handlers run concurrently. Everything they touch must be thread-safe.
- `rvalue` accessors throw on a wrong type or missing key. Check `has()` and `t()` first for client input.
- File names in multipart headers come from the client. Never use them as paths unchecked.

---

## Boost.JSON

- `as_double()` throws if the value was written as an integer (`1` rather than `1.0`). Use `to_number<double>()`.
- Non-const `object::operator[]` inserts a null for a missing key. Use `at()` or `if_contains()` to read.
- Prefer the `parse` overload taking an `error_code` for untrusted input.

---

## yaml-cpp

- `node["key"]` on a missing key returns an undefined node; the exception comes later, from `as<T>()`. Check the node first.
- `YAML::Node` copies share the underlying data. Use `YAML::Clone` for an independent copy.

---

## `std::filesystem`

- Functions without a `std::error_code` argument throw. Use the overload where a missing file is a normal case.
- `directory_iterator` order is unspecified. Sort before relying on it.
- Modification times are not a stable way to choose between files: a fresh `git clone` resets them.

---

## GoogleTest / CTest

- `ASSERT_*` returns only from the current function. In a helper, follow it with `HasFatalFailure()` in the caller.
- `gtest_discover_tests` runs each test in its own process, so static state is not shared between tests.
- `DISCOVERY_TIMEOUT` only covers test discovery. Use `PROPERTIES TIMEOUT <seconds>` to limit each test's run.
