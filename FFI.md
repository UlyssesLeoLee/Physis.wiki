# FFI / C ABI

**Language:** English | [中文](FFI-zh)

`gvpe-ffi` is the **only** outward-facing interface of the engine. Every host binding — Unity, Unreal, Godot, a proprietary C++ engine — goes through one C ABI surface. There is deliberately no per-engine FFI layer, and no bypass path that links straight into a Rust crate.

## Principle: C ABI first

The boundary is type-level, not convention-level. Across it, only **opaque handles** and **POD structs** may travel. Rust generics, trait objects, enums with payloads, `Result`, `String` and `Vec` must never leak out.

## Current surface

Verified against `crates/gvpe-ffi/src/lib.rs` (9 `#[no_mangle]` symbols total).

**5 production entries** (v0.9 skeleton, `catch_unwind`-wrapped):

```rust
#[no_mangle]
pub extern "C" fn gvpe_ffi_runtime_create() -> *mut GvpeRuntime;

#[no_mangle]
pub extern "C" fn gvpe_ffi_runtime_destroy(handle: *mut GvpeRuntime);

#[no_mangle]
pub extern "C" fn gvpe_ffi_step(handle: *mut GvpeRuntime, dt: f32) -> i32;

#[no_mangle]
pub extern "C" fn gvpe_ffi_body_count(handle: *mut GvpeRuntime) -> i32;

#[no_mangle]
pub extern "C" fn gvpe_ffi_body_get_transform(
    handle: *mut GvpeRuntime,
    body_idx: u32,
    out: *mut GvpeTransform,
) -> i32;
```

**4 mock hooks**, compiled only under `#[cfg(feature = "mock")]` and marked `#[doc(hidden)]`:

```rust
pub unsafe extern "C" fn gvpe_ffi_mock_mark_destroyed(handle: *mut GvpeRuntime);
pub unsafe extern "C" fn gvpe_ffi_mock_inject_core_error(handle: *mut GvpeRuntime, _code: i32);
pub unsafe extern "C" fn gvpe_ffi_mock_panic_on_next(handle: *mut GvpeRuntime);
pub unsafe extern "C" fn gvpe_ffi_mock_strict_empty_once(handle: *mut GvpeRuntime);
```

These exist to make the error-code matrix reachable from tests. **Never enable the `mock` feature in a production build** — it also exposes the `GvpeRuntime::with_descriptor` constructor.

### Gaps between design and implementation

The FFI design document sketches a target surface that is not fully built yet. Stating this plainly so integrators do not code against it:

| Design target | Status |
|---|---|
| `gvpe_abi_version()` startup version check | **Not implemented.** No ABI version symbol exists yet. |
| Batch state read (`gvpe_get_body_states`, one call for N bodies) | **Not implemented.** State is currently read per body via `gvpe_ffi_body_get_transform`. |
| `GvpeBodyState` POD with linear / angular velocity | **Not implemented.** `GvpeTransform` carries translation and rotation only. |
| `GvpeRuntimeDescriptor` as a POD passed to create | **Not implemented.** `gvpe_ffi_runtime_create()` takes no arguments; the descriptor arrives through the `mock`-gated `with_descriptor`. |

`GvpeTransform` is 28 bytes (3 × `f32` translation + 4 × `f32` rotation), asserted by the layout tests.

## Error codes

Every entry returns `0` on success and a small integer error code otherwise.

| Code | Variant | Meaning |
|---|---|---|
| `0` | `Ok` | Success |
| `1` | `NullHandle` | Handle or output pointer is null |
| `2` | `DanglingHandle` | Handle was already destroyed (reachable via the `mock` hooks) |
| `3` | `EmptyRuntime` | Runtime holds no bodies |
| `4` | `BodyOutOfBounds` | `body_idx >= body_count()` |
| `5` | `Core` | Error surfaced from the core crate |
| `6` | `Panic` | Internal panic was caught by `catch_unwind` |
| `7` | `Unknown` | Fallback |

The full catalog and the regression matrix live in [[Error-Codes]].

## Binding rules

These are hard constraints, not style guidance:

1. **Opaque handle and POD only.** `GvpeRuntime` is `#[repr(transparent)]` over a `*mut RuntimeInner`. The C side may hold the pointer and pass it back, but can never dereference it.
2. **`catch_unwind` on every `extern "C"`.** A panic unwinding across the FFI boundary is undefined behaviour. Every entry is wrapped, and a caught panic surfaces as code `6`.
3. **Batch, never per-body, for bulk data.** Calling into the ABI once per body in a host loop defeats the entire point of a low-overhead boundary. (Not yet realised — see the gaps table above.)
4. **Check the ABI version at binding startup.** (Pending, see the gaps table.)

## Engine bindings

| Engine | Binding language | Path |
|---|---|---|
| Unity | C# (P/Invoke) | via the C ABI |
| Unreal | C++ (direct link) | via the C ABI |
| Godot | GDExtension (Rust-native) | may link `gvpe-core` directly if the Rust binding allows it; that path does not cross the C boundary, so the POD-only rule does not apply to it |
| Proprietary C++ | C++ | via the C ABI |

The host drives the frame loop. It is not a callback-driven or push-based engine: the host calls `gvpe_ffi_step` once per frame with its own `dt`, then reads state back.

## Next

- [[Architecture]] — why the ABI is the only boundary
- [[Error-Codes]] — the full code catalog and its regression matrix
- [[Testing-Strategy]] — how the ABI is verified

## Source documents

- [`crates/gvpe-ffi/src/lib.rs`](https://github.com/UlyssesLeoLee/Physis/blob/main/crates/gvpe-ffi/src/lib.rs) — authoritative for the implemented surface, error codes and POD layout
- [`docs/02_modules/10_ffi_design.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/02_modules/10_ffi_design.md) (GVPE-DOC-10) — the target C ABI design
- [`docs/04_detailed_design/55_error_code_catalog.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/04_detailed_design/55_error_code_catalog.md) — error code catalog and the mock matrix
- [`docs/MOCK_TEST_DESIGN.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/MOCK_TEST_DESIGN.md) — FFI mock feature design
