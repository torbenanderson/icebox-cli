# E3-08 Execution Spec

## Objective

- Deliver E3-08 (`mlock` pinning).
- Backlog contract: Secret buffers are `mlock`'d to prevent paging to swap/disk

## Problem

The runtime unseal path needs plaintext key bytes for a short period after Secure Enclave unwrap. During that period the operating system must keep the key buffer out of swap.

## Scope

- In scope:
  - Secret buffers are `mlock`'d to prevent paging to swap/disk
- Out of scope:
  - Unrelated backlog items outside E3-08
  - Cross-epic behavior changes not requested by E3-08

## Acceptance Criteria

- AC1: E3-08 behavior matches backlog description: Secret buffers are `mlock`'d to prevent paging to swap/disk
- AC2: CLI output/errors are deterministic and user-safe.
- AC3: Changes are validated with mapped tests.

## Rust Implementation Plan

Start at the [E3-06 unseal boundary](PKT-E3-06-work-item.md) with the fixed-size, 32-byte Ed25519 seed. Keep the protected allocation in the unseal code and borrow the seed only for the operation that needs it. Release it when the operation returns or fails.

One implementation to evaluate is [`memsafe::Secret<32>`](https://github.com/po0uyan/memsafe/blob/v1.0.5/src/secret.rs#L60-L84). It owns a dedicated page, locks it before initialization, and wipes it before release. Use in-place initialization where the unwrap API permits it. If the platform returns an ordinary buffer, account separately for that buffer and any key copies made during conversion. The protected seed allocation covers only the bytes it owns. Variable-length plaintext buffers still need their own locking and cleanup plan under E3-07 and E3-08.

## Security/Runtime Notes

- Keep secret-handling boundaries unchanged unless explicitly in scope.
- Preserve direct-exec/no-shell guarantees where relevant.
- Preserve user-safe default errors (no sensitive internals in normal mode).

## Test Mapping

- [T-E3-08](../TESTING.md), happy path: on macOS, unseal a fixture through the production allocator and check that unseal receives the key only after the allocation reports success. A Linux test can also inspect the key mapping's `Locked:` field in `/proc/self/smaps` during unseal. Calling `mlock` from an assertion would lock the mapping itself.
- T-E3-08, failure path: on macOS, run the same path in an isolated process with a zero soft `RLIMIT_MEMLOCK`. Check for a deterministic error with no secret material and confirm the key is never used and no subprocess is started.

## ADR Triage

- ADR required? (no):
- Rationale: keep in spec unless long-lived cross-feature decision exists.

## Docs Impact

- [x] docs/plan/spec/PKT-E3-08-work-item.md
- [x] docs/plan/TESTING.md (T-E3-08 success and failure cases)
- [ ] docs/architecture/decisions/ADR-*.md (if ADR required)
- [ ] docs/README.md (if user-facing behavior changed)

## Validation Commands

- `cargo fmt --check`
- `cargo clippy -- -D warnings`
- `cargo test`

## Execution Notes

- Commit split plan will be finalized in the issue `Execution Plan` comment during `execute`.

---
*Last updated: 2026-12-12*
