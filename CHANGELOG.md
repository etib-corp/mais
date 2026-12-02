# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

The renderer API described in earlier revisions of this file was never released
as part of this scripting library. 1.0.0 is the first release of this runtime.

### Added

- `mais::ScriptRuntime`, the host-facing entry point: interpreter lifecycle
  (`initialize()`/`shutdown()`), validated script search paths, module loading,
  and hook invocation through `call()` and `callOptional()`.
- `mais::FailurePolicy` (`Continue`, `Stop`, `ReportOnce`) and
  `mais::CallReport`: the policy-bearing `call()`/`callOptional()` overloads
  measure each call with a monotonic clock and report the duration, so a console
  can attribute cost to a hook. `ReportOnce` reports a repeated identical
  failure of the same hook once per run and returns `Ok` with `suppressed` for
  the repeats; `Stop` sets `stopRequested` without stopping the interpreter.
  Counters reset on `initialize()`/`shutdown()`, a successful call ends a
  streak, and the `Error`-returning overloads keep their previous behaviour:
  they measure and suppress nothing, add one emptiness check to the success
  path, and a failure pays for one map key and one signature string. There is
  deliberately no `call<T>(FailurePolicy, ...)`; the surface and its rationale
  are recorded in `docs/TECHNICAL_CHOICES.md`.
- `mais::Result<T>` and typed `call<T>()` / `callOptional<T>()` overloads: a
  script's `bool`, integer, float, or string return value can be read back
  without changing the 1.0.0 signatures. A `None` result is a successful call
  without a value, and a value of the wrong Python type reports `TypeMismatch`
  instead of converting silently.
- `mais::ScriptRuntime::hasFunction()` and `listFunctions()`: inspect a loaded
  module's callable surface without invoking it, importing anything, or running
  script code. `hasFunction()` reports `ModuleNotFound` for a module that was
  never loaded and `TypeMismatch` for a present non-callable; `listFunctions()`
  returns public callables sorted deterministically.
- `mais::BindingRegistry` and `mais::PythonModule`: hosts queue embedded Python
  modules before the interpreter starts, and their callbacks run once Python is
  live. This replaces `PYBIND11_EMBEDDED_MODULE` for embedded hosts, so no
  extension module has to be built, installed, or placed on an import path.
- `mais::ScriptRuntime::reloadModule()`, `unloadModule()` and
  `moduleGeneration()`: a source-backed module can be re-executed as a new
  generation or released without stopping the interpreter. A reload is
  transactional — the new body runs in a fresh module object while the previous
  one is retained, `sys.modules` is restored on every failure, and the previous
  generation stays current and callable. The new
  `mais::ReloadPhase`, `mais::ReloadOptions` and `mais::ReloadReport` carry the
  phase reached, the total/compile/execute/state durations, the generation that
  is live when the call returns, and a recoverable `mais::Error` with the Python
  traceback. `__mais_generation__` is set on every source-backed script module
  after its body succeeds and increments only on a successful reload; the
  previous generation is released at commit, so repeated reloads do not
  accumulate module objects.
  Host bindings are refused with `InvalidArgument`, and the owning thread is the
  only thread allowed to reload or unload.
- `mais::ScriptRuntime::pollModuleChanges()`: edge-triggered detection of
  edited, loaded, source-backed modules, so a host can decide when to call
  `reloadModule()` instead of restarting the session. Each module is reported
  once per observed change and its recorded signature advances as it is
  reported, so a deferred or failed apply is not retried on every poll; a
  reload attempt refreshes the signature too, while a later edit is still
  reported. The signature is `(captured absolute path, file size, last-write
  time)` and a missing or unreadable file is a change; an edit that preserves
  both the size and the timestamp within the filesystem's granularity is the
  documented blind spot. Only modules loaded through `loadModule()` are
  watched — the search paths are not scanned — nothing is reloaded
  automatically, and the changed names come back sorted. A poll reads only
  file metadata and never the file content, touches no Python, is refused with
  `WrongThread` from a thread other than the owner, and returns
  `NotInitialized` while stopped.
- `mais::ReloadOptions`: opt-in state migration for `reloadModule()`, carrying
  an opaque text payload between a host-named export hook on the previous
  generation and an import hook on the new one. Both names or neither; the
  script owns schema validation and raises to refuse, which rolls the reload
  back to the previous generation and its state.
- `mais::Error`, `mais::ErrorCode`, `isOk`/`isRecoverable`/`isFatal`, and
  `mais::ScriptArgument`: every fallible operation reports a message plus a
  Python traceback instead of throwing or returning a bare Boolean.
- `mais::Error::exceptionType()` and `mais::Error::frames()`: a Python
  exception now exposes its type name and up to `Error::maxFrames` structured
  frames (`file`, `line`, `function`) for console navigation. The formatted
  `message()`, `traceback()`, and `toString()` output is unchanged.
- `mais::ScriptArgument::native()`: a host passes a native facade to a hook
  (`configure(settings)`, `on_update(context, dt)`) through a host-written
  converter, so pybind11 stays out of the public headers. An unconvertible
  object reports `InvalidArgument` or `TypeMismatch` instead of crashing, and
  the object's lifetime rule is documented on the header.
- `mais::ErrorCode::WrongThread`: a Python-touching call made from a thread that
  did not call `initialize()` is refused with this code instead of blocking
  forever on the GIL. The runtime is unchanged by the refusal.
- `docs/THREADING.md`, the decision record for interpreter thread affinity:
  which thread owns the GIL, what the host must guarantee, what a violation
  returns, the rejected "release the GIL between calls" option, and the
  dispatch-queue design MAIS-4.1 starts from.
- `docs/HOT_RELOAD.md`, the design record for M3 before any implementation:
  whole-module generation replacement on the owning thread, a transactional
  commit with rollback to the previous generation, what happens to old Python
  objects and native wrappers, the failure state after every error, opt-in state
  migration over an opaque text payload, an explicit change poll, the XR frame
  budget and overrun behaviour, the test plan for MAIS-3.2 to MAIS-3.4, and the
  API additions proposed for maintainer approval.
- `docs/HOST_INTEGRATION.md`, the concrete recipe behind the ownership rules in
  `docs/ARCHITECTURE.md`: which parts belong to the adapter and which to the
  host, the narrow facade a consumer exposes to scripts and what must never
  cross that boundary, the validate-then-apply flow for script-proposed engine
  configuration, and the per-frame hook schedule of a frame-driven XR host,
  with the ordering and the frame-pacing constraints that make it matter.
- A compile-only target proving every public header builds without pybind11 or
  `Python.h`.
- A standalone fake-host acceptance test: the host injects a C++ service,
  invokes a script that mutates it, and asserts on the reported traceback.
- Lifecycle tests covering API misuse, single-owner-per-process enforcement,
  three sequential restarts, and destruction without an explicit `shutdown()`.
- Thread-affinity tests: a second thread is refused with `WrongThread` for
  `call()`, `callOptional()`, `call<T>()`, `hasFunction()`, `listFunctions()`,
  `loadModule()`, `reloadModule()`, `unloadModule()`, `addSearchPath()` and
  `shutdown()`, the owning thread keeps working afterwards, and ownership
  follows each `initialize()`.
- Module-reload tests: code replacement and generation tracking, `sys.modules`
  identity, reset versus migrated state, rollback after a syntax error, a body
  exception, a missing source and a failed export/import hook, unload and
  unload-then-load, retirement proven with weakrefs, bindings and old native
  wrappers surviving reloads, package identity, and a 500-reload soak that runs
  in the ASan job.
- `examples/standalone_host`, a complete host with no engine, no UI, and no
  dependency on `guillaume` or `evan`. CTest runs it as an integration test.
- `examples/frame_loop_host`, the worked M2 integration pattern: a settings
  facade the script writes to and the host validates before starting its engine
  stub, a native per-frame context, a bounded fixed timestep, per-hook
  `FailurePolicy` choices, and a shutdown summary. CTest runs both its normal
  scenario and one whose settings proposal is rejected.
- A benchmark harness (`BUILD_BENCHMARKS`) measuring per-call overhead,
  including a full round trip where Python calls back into a host binding.
- Install/export rules so an external project can `find_package(mais)` and link
  `mais::mais`, verified against a separate consumer.
- `./scripts/check-boundaries.sh`, one command that fails when the library
  crosses its dependency boundary: `headers/` and `sources/` may include only
  the standard library, CPython, pybind11, and maïs's own headers, and the
  `mais` target may link only `pybind11::embed` and the Python runtime. The link
  half also runs during every configure (`MAIS_CHECK_BOUNDARIES`, on by
  default), so a consumer that adds a dependency to the target fails its own
  build. `--verify` proves the gate still rejects both kinds of violation, and
  a `Boundaries` workflow runs it in CI.
- `docs/SCRIPT_PACKAGING.md`: the search-path contract (insertion order, how the
  paths reach `sys.path`, duplicate and spelling rules, which directory wins),
  the recommended layout for a source tree and for a packaged build with a
  cross-platform way to locate it, and the `ErrorCode` each failure reports —
  `ScriptNotFound` for a path that is not a directory, `ModuleNotFound` for a
  module no path provides. Linked from `docs/GETTING_STARTED.md` and
  `README.md`, and asserted by the tests below.

### Changed

- Python 3.15 joins the supported range, now 3.9 – 3.15 on Linux, macOS, and
  Windows. The pybind11 release fetched when none is installed moves from
  2.13.6 to 3.1.0, the first one that supports Python 3.15. This is a pybind11
  major change: an installed maïs package records the major it was built
  against, so a consumer that provides its own pybind11 has to provide 3.x.
- Search-path precedence is now the insertion order the documentation promises:
  the first directory added to `addSearchPath()` is the one Python searches
  first. The configured paths form one leading `sys.path` block in insertion
  order, so a path added while the runtime is running no longer jumps ahead of
  the paths already configured; previously the most recently added path won a
  name collision.
- The project is now the generic scripting runtime described in
  `docs/ARCHITECTURE.md`. The earlier Vulkan/OpenXR rendering layer and its
  platform/backend build matrix (`BUILD_FOR_GLFW`, `BUILD_FOR_OPENXR`,
  `BUILD_FOR_LINUX|MACOS|WINDOWS|ANDROID`, `Vulkan::Vulkan`, GLM, stb) are gone
  from the build, along with the `utility` dependency.
- Python discovery is delegated to pybind11 so the interpreter and the linked
  library always come from the same installation. Select one explicitly with
  `-DPython_EXECUTABLE=<path>`.
- `initialize()` is atomic: a failing host binding or search path leaves Python
  stopped rather than handing the host a half-configured runtime.
- Documentation rewritten around the scripting lifecycle: host-owned objects,
  binding ordering, GIL and thread affinity, and shutdown ordering.
- Python support is an explicit, tested range: 3.9 – 3.14 on Linux, macOS, and
  Windows, declared once in `cmake/PythonSupport.cmake`. Configuration now
  rejects an interpreter outside that range with a message naming the range and
  the interpreter that was selected, instead of failing deeper inside pybind11.
  The CI build matrix is generated from the same file, so the versions CI tests
  and the versions `configure` accepts cannot drift apart. Windows and Linux are
  now built and tested as well, each on every supported Python version.
- Python is installed from `actions/setup-python` on all three CI platforms,
  and the Linux job no longer installs the distro `python3-dev` alongside it.
  Mixing the two left discovery able to resolve the interpreter and the linked
  library to different Python installations.
- The threading contract is now stated once and linked from everywhere: the
  thread that calls `initialize()` owns the interpreter, and `ScriptRuntime`,
  `ARCHITECTURE.md`, `TECHNICAL_CHOICES.md`, `GETTING_STARTED.md`,
  `ERROR_HANDLING.md`, and `README.md` all point at `docs/THREADING.md`.

### Removed

- The renderer-specific API (`Engine`, `Renderer`, `Scene`, `GPUMesh`,
  `GPUTexture`, `Platform`, `ADeviceBackend`), its examples, and its tests. UI
  components belong to a consumer, not to maïs.
- The Vulkan/NDK/Java prerequisites and the Vulkan SDK setup step in CI. The
  build needs only CMake, a C++20 compiler, and Python development files.

### Fixed

- `loadModule()` drops the cached directory listings of the path entry finders
  before importing, so a script written after the runtime last scanned a search
  path is found even when the filesystem does not report a changed directory
  timestamp. This is the failure CI saw on Windows with Python 3.9 and 3.10,
  where a module created between two imports raised `ModuleNotFoundError`; the
  import now resolves against the filesystem as it is, exactly as the body
  `reloadModule()` executes already did.
