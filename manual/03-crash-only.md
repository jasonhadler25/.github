# Crash-only fault handling

When an internal self-check fails — a corrupted cache, a failed pre-release signature self-check, a glitch-hardening mismatch, or a broken invariant — either the hardware is malfunctioning or the code has a bug. We build [crash-only software](https://www.usenix.org/conference/hotos-ix/crash-only-software): a clean, immediate stop is easier to reason about, audit, and diagnose than a recovery path nobody has practiced.

## Terminate immediately on detected faults

Once an unrecoverable fault triggers crash-only termination, the sole contract is *do not continue*:

- **Abort directly via the platform's un-catchable stop.** Use `std::process::abort()` on Unix/host OSes, immediate process termination (`TerminateProcess`) with a hardware-trap backstop on Windows, and a hardware trap or `panic = "abort"` on bare-metal `#![no_std]`.
- **Keep the fail-stop path completely free of I/O, threads, timers, and OS handle inspection.** Terminate immediately and uniformly across every operating system and platform. Rely on the crash signal, core dump, and stack trace to identify the stop site cleanly, rather than writing diagnostics to `stderr`, probing pipe readiness, arming `alarm`/`poll` watchdogs, spawning threads, or querying raw OS handles inside a dying library.
- **State the post-fault contract plainly.** Tell callers directly what to expect: build production binaries with `panic = "abort"`, let fault-sensitive cryptographic calls abort the process instead of catching unwinds, and treat caller-owned output buffers as unspecified after abnormal termination.

## Clear state for continuing callers; leave memory forensics to the OS

Cryptographic codebases often accumulate `wipe_bytes`, `Drop`-time secret zeroing, `black_box` scrubbing loops, and pre-panic buffer wipes. We separate functional resets from memory-forensics theater:

- **Clear state whenever normal execution continues and the functional contract requires it.** Resetting a reusable hasher, or clearing an output buffer on a normal `Result::Err` that the caller legitimately reuses, is part of the functional contract.
- **Rely on OS and hardware process isolation for secret containment.** Source-level scrubbing loops cannot erase CPU or SIMD registers, compiler stack spills, or caller frames, and scrubbing derived scratch while long-lived root keys remain in memory adds hot-loop barriers, `Drop` glue, unwind metadata, and verification boilerplate without closing the real boundary.

---

*Next: [Chapter 4: Causal testing](04-causal-testing.md)*
