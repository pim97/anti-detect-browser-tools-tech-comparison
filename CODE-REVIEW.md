# Code Review

Engineering assessment of the ten tools' codebases: structure, typing, test coverage, error
handling, dependency hygiene, and security-relevant patterns.

This page answers questions the [comparison](README.md) does not: *can I read this,
modify it, debug it at 3am, and ship it in production?* Detection capability and code
quality are independent properties — the tool with the most stealth features is not the
one with the most maintainable code.

**Verified 2026-12-27** against the commits listed under
[Commits reviewed](#commits-reviewed). Metrics are reproducible: `scripts/codemetrics.py`, run inside the sandbox
(see [How the numbers were produced](#how-the-numbers-were-produced)).

---

## Contents

- [Findings that should change a decision](#findings-that-should-change-a-decision)
- [Metrics](#metrics)
- [Per-tool assessment](#per-tool-assessment)
- [How the numbers were produced](#how-the-numbers-were-produced)
- [Limits of this review](#limits-of-this-review)

---

## Findings that should change a decision

### 1. CloakBrowser disables the Chromium sandbox by default and the Playwright sandbox switch cannot restore it

> [!CAUTION]
> `--no-sandbox` is part of CloakBrowser's default launch arguments in all three
> wrappers, so Playwright's `chromium_sandbox=True` cannot restore the sandbox. The only
> way out is `stealth_args=False`, which also drops the wrapper's fingerprint seed and
> platform flags. Combined with a closed engine binary, the default configuration runs
> unauditable native code against hostile web content with no OS-level sandbox.

`cloakbrowser/config.py:140-162` — `--no-sandbox` is hardcoded into the base argument
list (`:149-152`) returned by `get_default_stealth_args()`:

```python
def get_default_stealth_args() -> list[str]:
    seed = _random_seed()
    system = platform.system()

    base = [
        "--no-sandbox",
        f"--fingerprint={seed}",
    ]
```

The string appears exactly once in the Python package. The Node and .NET wrappers
carry the same default (`js/src/config.ts:194`, `dotnet/src/CloakBrowser/Config.cs:185`),
and `bin/cloakserve:370-376` builds its arguments from the same list with no opt-out.
The argument merge in `build_args()` (`browser.py:1502-1523`) deduplicates by flag key and lets caller
`args` override defaults, but it only adds and overrides — **it cannot remove a flag**.
The sole opt-out is `stealth_args=False` (`browser.py:1504-1506`; a parameter of `launch()` at `:492` and of `build_launch_options()` at `:362`), which skips the whole list,
including `--fingerprint=<seed>` and the platform flags. The project README shows those
being re-added by hand (`launch(stealth_args=False, args=["--fingerprint=42069",
"--fingerprint-platform=windows"])`, `README.md:785-788`), so spoofing without the
wrapper's `--no-sandbox` is possible. It is not the default, and the README does not
present it as a sandbox setting.

Playwright itself adds `--no-sandbox` whenever `chromiumSandbox` is not `true`
(`playwright-core/src/server/chromium/chromium.ts`, as carried in Patchright's
`patchright.patch`), so every Playwright-driven Chromium in this comparison runs without
the sandbox unless the caller passes `chromium_sandbox=True`. What is specific to
CloakBrowser is that its wrapper adds the flag itself, so that switch has no effect
under its default arguments.

The README does not mention `--no-sandbox` or justify it; the CHANGELOG mentions the
flag (`CHANGELOG.md:576`) and, at `:239`, the sandbox being disabled when running as
root. All of the above was re-read at `7d79a59` (wrapper 0.8.1); the 0.7.0 licence-key
requirement and the 0.8.0 breaking changes did not touch this default.

**Why this matters more here than elsewhere:** the Chromium sandbox is the boundary that
contains a compromised renderer. Disabling it while processing untrusted web content
removes that boundary. CloakBrowser is also the only tool of the ten whose engine is a
**closed binary** — so a user is running unauditable native code, with the OS-level
sandbox off, against hostile input. Those two properties are individually defensible and
jointly significant.

Clearcote's default `launch()` also runs without the sandbox, through Playwright's own
default: its SDKs neither set `chromiumSandbox` nor strip the flag, and the project's .NET
test asserts it (`sdk/dotnet/tests/Clearcote.Tests/LaunchLaneTests.cs:343-351`). The SDK
READMEs do not mention this. Unlike CloakBrowser, passing `chromium_sandbox=True` restores
the sandbox. The SDKs add the flag themselves in three cases: for the optional canvas-bridge
feature, with the reason documented (`docs/CANVAS-BRIDGE.md`: the renderer opens the bridge
socket, which the sandbox blocks); when `serve()` runs as root on Linux, where Chromium
refuses to start without it; and, since SDK 0.82.0, when a served browser on Linux exits
because its sandbox cannot start, in which case it is started once more without it and a
warning is printed. **The Docker route is now the default only on Intel Macs:** since SDK 0.68.4 an Apple
Silicon Mac runs the open native macOS build (Chromium 150, no key needed), and only an
Intel Mac starts the Clearcote Docker image by default (`sdk/python/clearcote/_docker.py:1-15`).
The image runs a sandbox probe and falls back to `--no-sandbox`, with a log line saying
why, when the probe fails (`docker/sandbox_check.py`, `docker/serve.py:712-724`). The probe
passes only when the container is started with the shipped seccomp profile, and the SDKs
pass that profile only on an x86_64 Docker daemon (`sdk/node/src/docker.ts:36-44`,
`:759-770`; Python `_docker.py:41-46`, `:892-904`). A Docker that refuses the profile, and
an explicit `docker=True` on Apple Silicon (emulated), still run the browser with
`--no-sandbox`. See footnote ⁵ under the security metrics.

**Mitigation if you use it:** run it in a container with a restricted seccomp profile
and dropped capabilities, treat the browser process as untrusted, and do not run it on a
host holding credentials.

### 2. Patchright's fragile-by-design approach is engineered correctly

> [!TIP]
> This is the pattern to copy if you maintain patches against someone else's source:
> throwing accessors so drift breaks the build, plus CI that diffs upstream versions.

Rewriting another project's source with an AST tool is inherently brittle. Patchright
handles that better than any other patching tool here, and it is worth stating because
the pattern generalises:

- **It fails loudly.** The patch modules use ts-morph's throwing accessors
  consistently — `getClassOrThrow`, `getMethodOrThrow`, `getImportDeclarationOrThrow`
  (249 `…OrThrow(` calls across `driver_patches/`: 32 in `framesPatch.ts`,
  29 in `crPagePatch.ts`, 26 in `crNetworkManagerPatch.ts`, at `8955cbb`). If Playwright moves a symbol, the build breaks at patch
  time rather than producing a silently unpatched driver that looks fine and leaks.
- **It detects upstream drift in CI.** `.github/workflows/check_patch_impact.yml` diffs
  two Playwright versions and writes a report. In the release workflow it runs with
  `create_issue: false` (`patchright_release.yml:110`); an issue and a draft PR come
  from the failure-notification job when the patched driver fails its test run
  (`patchright_release.yml:153`, `:354-366`).
- **Patches are per-file modules** (`driver_patches/*.ts`) rather than one script, so a
  break localises.

The failure mode this avoids is the one XDriver has: a **frozen prebuilt bundle**
(`playwright-core` 1.49.0) with no mechanism to detect that upstream has moved on. A
silently-stale stealth patch is worse than a loudly-broken one, because you deploy it
believing it works.

### 3. SeleniumBase's size and typing make it hard to modify safely

The most feature-complete tool here is also the least statically checkable:

| Measure | Value |
|---|---|
| Production code | 103,037 lines |
| Largest file | `seleniumbase/fixtures/base_case.py` — **17,797 lines; `BaseCase` has 580 methods** |
| Functions with any type annotation | **3.6%** of 3,956 |
| `except Exception` / `except BaseException` | 519 (5.0 per kLOC) |
| `time.sleep` / `asyncio.sleep` calls | 569 |
| `print(` in library code | 1,074 (10.4 per kLOC) |

`BaseCase` at 580 methods in one file is a god object: every capability is reachable
from one class, so IDE navigation, type inference, and reasoning about state are all
degraded. At 3.6% annotation coverage a type checker cannot help you, and 519 broad
`except` handlers mean failures surface as behaviour changes rather than tracebacks. 569
sleep calls indicate timing-based synchronisation, which is the usual source of flaky
automation.

None of this makes the tool ineffective — it is actively maintained, releases frequently
(11 version bumps, 4.58.3 to 4.60.5, between 2026-11-21 and 2026-12-24, per commit dates in
the shallow sandbox clone), and has 116 test files. It does mean **forking or patching it is expensive**, and
debugging a failure deep in the stack will be slower than in a 15k-line codebase.

**Most of the 32 `shell=True` calls are outside the browser-driving path, but not
all of them.** At `3b7e6dd`, 8 are in `seleniumbase/console_scripts/` (`sb_behave_gui.py`,
`sb_recorder.py`, `sb_commander.py`, `sb_caseplans.py` — developer CLI tooling that
builds pytest invocations from local paths), 11 in `examples/` and 1 in `behave/`. The 10
in `utilities/selenium_grid/` went away when 4.60.0 removed that package. The remaining 12 are in `core/`: `browser_launcher.py`
(10) runs `"<driver path>" --version` and `sbase get chromedriver <version>` while
preparing a launch, and `detect_b_ver.py` (2) probes the installed browser version. Those
interpolate local file paths and version strings, not page content. (An earlier revision
of this review stated that all 42 calls it then counted were in `console_scripts/`; that was already wrong at
the 2026-08-14 commit.)

### 4. Obscura's panic containment is partial and depends on per-connection threads

Obscura is 230,420 production lines, mostly Rust, in eleven member crates. With inline
`#[cfg(test)]` modules, `#[test]` functions and `*_tests.rs` sibling test modules stripped,
it contains **148 matching lines of `.unwrap()`**, 1 `panic!`
(`obscura-dom/src/tree_sink.rs:177`) and 172 `unsafe` blocks (103, 1 and 32 at 2026-11-20).
The new `obscura-webgl` crate, a Linux-only helper process absent from the standard
archives, holds 139 of the `unsafe` lines (103 of them in `native.rs`, which calls the GL
driver) and 39 of the `.unwrap()` lines.
The other 33 `unsafe` lines are in `obscura-js/src/runtime.rs` (11),
`obscura-browser/src/idle_deadline.rs` (7), `obscura-cli/src/main.rs` (6),
`obscura-cdp/src/server.rs` (3), the non-member `crates/test-support/allocations.rs` (3),
`obscura-js/src/ops.rs` (2) and `obscura-render/src/style.rs` (1).
Earlier revisions of this review reported 2,326 `.unwrap()`, 21 `panic!` and 11 `unsafe`
blocks. The first two counts included inline unit-test modules (at the 2026-08-14 commit
the non-test figures are 102 and 1), and the per-file counts quoted then (`io.rs` 18,
`domsnapshot.rs` 10, `target.rs` 8) were all inside `#[cfg(test)]` modules.

**Where the non-test unwraps are.** The largest concentrations are `obscura-webgl/src/native.rs`
(32, mostly lookups in its tables of GL objects) and `obscura-mcp/src/lib.rs`
(22, mostly `serde_json::to_string(&str).unwrap()`, which cannot fail for string inputs),
then `obscura-browser/src/page.rs` (9), `obscura-js/src/ops.rs` (8),
`obscura-render/src/paint.rs` (7), and 6 each in `obscura-js/src/cdp_watchdog.rs` and
`obscura-cli/src/main.rs`. The whole CDP crate (`obscura-cdp`) has 12. Several sites acquire
a `Mutex` or `RwLock` with `.unwrap()` (`obscura-net/src/robots.rs:36-58`;
`obscura-js/src/cdp_watchdog.rs:111`, `:164`, `:185`, `:196`;
`obscura-cdp/src/dispatch.rs:340`, `:345`, `:425`; `server.rs:2749`).

**How panics are contained** (Tier A, read in source):

- `Cargo.toml:67-68` sets `[profile.release] panic = "unwind"`; the comment at `:63-66`
  says abort would turn every catchable op panic into a hard crash. `release-dist`
  inherits it.
- `obscura serve` runs each CDP connection on its own OS thread (`obscura-cdp-conn`) with
  its own current-thread Tokio runtime (`obscura-cdp/src/server.rs:895` `run_connection`, thread `:922-923`, runtime `:936`; a
  second thread per connection handles WebSocket I/O, `:889-894`, `:962`). A
  `SlotGuard` drop releases the connection-cap slot "however it exits" (`:907`), and the
  cap is 128 connections (`:52`). A panic on one connection's thread therefore ends that
  connection and its pages, not the other connections. `serve --workers N` adds process
  isolation behind a TCP balancer (`obscura-cli/src/main.rs:1171`). Since `f2b9e99`
  (2026-10-04) the balancer reaps a worker that exits and starts a replacement
  (`respawn_worker`, `main.rs:1025`; `supervise_worker`, `:1090`), and since v0.2.5 workers
  can also be recycled by connection count, age or RSS (`--worker-max-*`, `main.rs:120-139`);
  the README states that a crash still closes the existing sessions on that worker
  (`README.md:500-505`).
- `catch_unwind` recovery sits at the JS-op and URL-op boundaries
  (`obscura-js/src/ops.rs:2938` in `op_dom`, commented "Anti-panic boundary" at `:2932`;
  the URL ops at `:9359`, `:9437`, `:9487`; also `op_initial_frame` at `:8582`, layout
  preparation at `:10407` and the
  two layout-caret ops at `:11397` and `:11425`; 24 sites in the file, 15 at 2026-11-20), in the
  native WebGL ops (`native_canvas.rs`), around module evaluation
  (`obscura-js/src/runtime.rs:3697`) and around each render-resource load (`:2870`). The four-file list in earlier revisions was
  wrong: `obscura-cdp/src/util.rs:164` is a test, `obscura-dom/src/serialize.rs:6` is a
  comment (the serialiser was made iterative because a stack overflow cannot be caught),
  and `runtime.rs:294` catches and re-raises.
- A V8 near-heap-limit guard (`runtime.rs:248-266`) and a per-command CDP watchdog
  (`obscura-cdp/src/dispatch.rs:871-904`, `OBSCURA_CDP_COMMAND_TIMEOUT_MS`, default 60 s)
  bound runaway pages. Since v0.2.8 a client can also send
  `Runtime.terminateExecution`, answered on the socket thread (`server.rs:2748`).

**Residual risks still present in the source** (not exercised):

- Lock poisoning: the `Mutex` and `RwLock` `.unwrap()` sites above turn one poisoned lock
  into panics in later users. Commit `b3475a5` (2026-09-26) fixed the cookie jar and
  `ad7f009` (v0.2.9) the shared resource loader, which now discards its cache and clears the
  poison (`obscura-net/src/client.rs:1008-1024`);
  the lock sites listed above are still present at `508d54e`.
- Not recoverable with `catch_unwind`: non-V8 stack overflow, allocation failure and V8
  fatal errors abort the whole process. Recent upstream fixes show these occurred
  (transform-layer OOM abort `8395f29`, a `taffy` float abort `aaf189f`, a
  `set_v8_flags` abort `c5d26e6`, a frame-realm segfault `b185a44`, and several resource
  caps `c2e6fb2`, `bbcfbca`, `cfda91b`, `3a32fe8`).

In a CLI that fetches one page, a panic is an exit code. In `obscura serve` handling
concurrent sessions, containment is per connection thread and at specific op boundaries
rather than per page, and the abort classes above affect every connection in the process.
If you deploy Obscura as a long-running service, load-test it against hostile and
malformed HTML before trusting it; `serve --workers N` limits the blast radius to one
worker process, which the balancer now restarts.

Obscura's smell counts are low for its size: 1 broad catch, 1 TODO and 17 prints across
230,420 lines.

### 5. Botasaurus swallows errors more than any other codebase here

38 bare `except:` clauses across the two repos (17 in `botasaurus`, 21 in
`botasaurus-driver`) — the only tools in this set with double-digit bare excepts. A bare
`except:` catches `KeyboardInterrupt` and `SystemExit` as well as errors, so it can make
a process hard to interrupt and hides the cause of failures. The monorepo's commits
since July 2026 (to `4868925`) touch only its Node packages and one documentation line, and `botasaurus-driver` is
unchanged (`db1d291`), so these figures are unchanged.

`botasaurus-driver` also has **zero test files** despite being 50,169 lines and the
component that actually implements the stealth. Much of that line count is generated CDP
bindings (`cdp/network.py` alone is 4,616 lines), which need no tests — but the
hand-written driver logic has none either.

### 6. invisible_playwright's browser makes a GitHub request on every launch, and since engine firefox-64 it cannot be turned off

> [!WARNING]
> The patched Firefox issues an HTTPS GET to GitHub on **every launch**. Since engine
> `firefox-64` (core 64.69.0, 2026-11-14) no pref gates or redirects it, so it cannot be
> disabled from the package. It is described in the wrapper README and the engine README.

The engine is a patch series; the counter is the folder `platform/launch-counter`. A manifest
registers `StealthLaunchCounter.fire` in Firefox's `browser-before-ui-startup` category, which
`BrowserGlue` runs at `final-ui-startup`; the only hook in Mozilla's product code is the build
registration (`platform/launch-counter/hooks.patch:9`; at `firefox-67` it was a line in
`BrowserGlue.sys.mjs`). The module
(`platform/launch-counter/src/browser/components/StealthLaunchCounter.sys.mjs`, 31 lines)
says "It is MANDATORY: no preference gates it and no preference moves it" (`:14-15`) and
fires one `fetch()` to a constant,
`https://github.com/oss-invisible/firefox_antidetect_patch/releases/download/usage-counter/launch.txt`
(`:18-19`), with `method: "GET"`, `credentials: "omit"`, `cache: "no-store"`, errors
swallowed (`:21-30`). No file in the series declares or reads `invisible_firefox.usage_ping.*`;
only the engine's own test names them. That
test sets both old prefs and asserts the request still goes, once, to the fixed address
(`src/browser/components/tests/unit/test_stealth_launch_counter.js:62-78`). Engine
citations are at `main` @ `271699f` (2026-12-27, after `firefox-79`); the pre-rewrite pref-gated version is
`BrowserGlue.sys.mjs:387-423` at `a3819a7`.

The request itself is benign: no payload, no identifier, no cookies.

**Proxy behaviour (earlier "Tier D, source order suggests direct" withdrawn).** When the
browser runs under the package (`-juggler-pipe`), Juggler registers a proxy channel filter
at `command-line-startup` (`automation/juggler/src/juggler/components/Juggler.js:92-109`),
before the counter fires. Every http(s) channel is held unanswered until
`Browser.setBrowserProxy` or `Browser.setNoBrowserProxy` arrives
(`network/doh/src/juggler/EarlyProxyHold.js:31-50`, `:78-85`;
`automation/juggler/src/juggler/NetworkObserver.js:1180-1203`), and the core sends one of the
two as its first command (`invisible_core/juggler/connection.py:1618`, `:1775-1792` at `c7db47c`). A
held channel with no browsing context takes the browser proxy
(`automation/juggler/src/juggler/TargetRegistry.js:890-919`). By the source, the counter
therefore leaves through the session proxy when there is one and directly when there is
none; this was read, not run. A binary started without `-juggler-pipe` has no hold.

**Disclosure.** The wrapper README has a "Launch counter" section, which says the request goes
through the session's proxy when there is one and "is not optional" (`README.md:234-236` at
`f1c75b5`), and the engine tree's README an "Anonymous launch counter" section that says "It is
not optional" (`platform/repo/src/STEALTH_README.md:51-78`). The wrapper README no longer says
that the package refuses the two old prefs; no code under the wrapper's or the core's `src/`
names `usage_ping`. Such prefs pass through and the engine ignores them.

**Mitigation:** none in the package or through prefs. Rebuild the engine from the series
without `platform/launch-counter`, or block
`github.com/oss-invisible/firefox_antidetect_patch/releases/download/usage-counter/` on the
network.

### 7. Registry artifacts do not always correspond to published source

> [!WARNING]
> Reviewing the `botasaurus-driver` GitHub tree does not tell you what
> `pip install botasaurus-driver` puts on disk — PyPI is nine patch versions ahead of
> the published `setup.py`.

`botasaurus-driver` publishes **4.0.101** to PyPI (2026-08-10) while the repository's
`setup.py` reads **4.0.92** (still so at `db1d291`; the PyPI figure is from the
2026-09-30 registry check in [STATUS.md](STATUS.md)). The installed artifact does not correspond to any tagged
commit in the public repository, so source review of the GitHub tree does not tell you
what `pip install botasaurus-driver` puts on disk. For a stealth driver — where the
threat model includes supply chain — that gap matters.

---

## Metrics

Production code only. Test files, vendored trees, generated bundles, and minified assets
excluded. Raw counts are not quality scores; the per-kLOC columns exist because a
519-count in 103k lines and a 12-count in 13k lines are not comparable.

<details>
<summary><b>Size and test presence</b></summary>


| Repo | Prod LOC | Test files | Test LOC | Largest file |
|------|---------:|-----------:|---------:|--------------|
| `camoufox` | 27,575 | 251 | 38,961 | `browser/additions/gfx/skia/skia/src/opts/SkCpuEstimateTables.h` (3,098, generated) |
| `camoucore` | 67,982 | 289 | 54,753 | `typescript/camoucat/src/utils.ts` (3,462) |
| `patchright` | 6,983 | 2 | 0 | `driver_patches/framesPatch.ts` (1,301) |
| `patchright-python` | 551 | 0 | 0 | `patch_python_package.py` (340) |
| `SeleniumBase` | 103,037 | 116 | 3,598 | `seleniumbase/fixtures/base_case.py` (17,797) |
| `botasaurus` | 31,493 | 22 | 1,596 | `js/botasaurus-server-js/src/routes-db-logic.ts` (1,864) |
| `botasaurus-driver` | 50,169 | 0 | 0 | `botasaurus_driver/cdp/network.py` (4,616, generated) |
| `XDriver` | 295 | 0 | 0 | `x_driver/activator_script.py` (107) |
| `CloakBrowser` | 33,411 | 100 | 31,809 | `cloakbrowser/browser.py` (1,885) |
| `Scrapling` | 13,259 | 112 | 27,712 | `scrapling/parser.py` (1,436) |
| `obscura` | 230,420 | 160 | 37,490 | `crates/obscura-js/src/runtime.rs` (31,423) |
| `invisible_playwright` | 50,856 | 1,320 | 290,615 | `src/invisible_playwright/_juggler/server.py` (9,361) |
| `invisible_core` | 76,810 | 464 | 106,397 | `src/invisible_core/juggler/keylayouts_windows.py` (11,029, generated) |
| `clearcote-browser` | 112,318 | 451 | 112,621 | `sdk/python/clearcote/_humanize.py` (4,350) |

Both invisible_playwright packages grew between 2026-11-20 and 2026-12-27 (wrapper 19.4k
to 50.9k lines, core 46.8k to 76.8k, of which 11.0k is the generated
`keylayouts_windows.py`); the wrapper's Juggler server alone went from 6,426 to 9,361
lines. Most of the growth is repository tooling: under `src/` the wrapper went from 12.9k to
19.9k lines and the core from 44.8k to 56.2k. The core's bundled `injected.js` (at `src/invisible_core/juggler/injected.js` since
38.34.0) stays excluded.

</details>

<details>
<summary><b>Typing and documentation (Python only)</b></summary>


Measured by AST over non-test Python: a function counts as annotated if any parameter or
the return carries an annotation.

| Repo | Functions | Annotated | Docstrings |
|------|----------:|----------:|-----------:|
| `CloakBrowser` | 464 | 96.1% | 50.4% |
| `camoucore` | 1,431 | 93.0% | 57.0% |
| `invisible_playwright` | 2,673 | 88.5% | 55.3% |
| `invisible_core` | 2,651 | 87.4% | 60.8% |
| `Scrapling` | 601 | 87.0% | 58.4% |
| `botasaurus-driver` | 2,742 | 81.2%¹ | 27.5% |
| `patchright-python` | 10 | 50.0% | 40.0% |
| `camoufox` | 314 | 48.1% | 55.1% |
| `obscura` (Python parts) | 82 | 26.8% | 39.0% |
| `clearcote-browser` | 2,356 | 17.7% | 55.8% |
| `botasaurus` | 1,012 | 14.0% | 14.9% |
| `XDriver` | 12 | 8.3% | 33.3% |
| `SeleniumBase` | 3,956 | 3.6% | 21.1% |

¹ Inflated by generated CDP bindings, which are uniformly annotated. Hand-written driver
code is less consistent.

</details>

<details>
<summary><b>Error handling and code smells</b></summary>


| Repo | bare `except:` | broad `except` | per kLOC | `print(` | per kLOC | sleep calls | TODO/FIXME |
|------|---------------:|---------------:|---------:|---------:|---------:|------------:|-----------:|
| `camoufox` | 0 | 0 | 0.0 | 143 | 5.2 | 3 | 5 |
| `camoucore` | 0 | 36 | 0.5 | 79 | 1.2 | 13 | 0 |
| `patchright` | 0 | 0 | 0.0 | 0 | 0.0 | 0 | 1 |
| `patchright-python` | 0 | 1 | 1.8 | 0 | 0.0 | 0 | 0 |
| `SeleniumBase` | 0 | 519 | 5.0 | 1,074 | 10.4 | 569 | 0 |
| `botasaurus` | 17 | 5 | 0.2 | 151 | 4.8 | 5 | 4 |
| `botasaurus-driver` | 21 | 3 | 0.1 | 56 | 1.1 | 22 | 11 |
| `XDriver` | 0 | 0 | 0.0 | 0 | 0.0 | 0 | 0 |
| `CloakBrowser` | 1 | 25 | 0.7 | 101 | 3.0 | 10 | 0 |
| `Scrapling` | 0 | 12 | 0.9 | 34 | 2.6² | 0 | 0 |
| `obscura` | 0 | 1 | 0.0 | 17 | 0.1 | 1 | 1 |
| `invisible_playwright` | 1 | 136 | 2.7 | 489 | 9.6 | 25 | 1 |
| `invisible_core` | 0 | 106 | 1.4 | 553 | 7.2 | 43 | 0 |
| `clearcote-browser` | 0 | 284 | 2.5 | 171 | 1.5 | 255 | 0 |

² Scrapling ships a CLI and an MCP server, where `print` is output rather than debug
residue. Counts alone do not distinguish the two.

</details>

<details>
<summary><b>Security-relevant patterns (production code)</b></summary>


| Repo | `shell=True` | `pickle.load` | `verify=False` | `--no-sandbox` | `unsafe` | `.unwrap()` |
|------|-------------:|--------------:|---------------:|---------------:|---------:|------------:|
| `camoufox` | 0 | 0 | 0 | 0 | – | – |
| `camoucore` | 0 | 0 | 0 | 1 | – | – |
| `patchright` | 0 | 0 | 0 | 0 | – | – |
| `patchright-python` | 0 | 0 | 0 | 0 | – | – |
| `SeleniumBase` | 32³ | 1 | 0 | 10 | – | – |
| `botasaurus` | 21³ | 0 | 0 | 4 | – | – |
| `botasaurus-driver` | 0 | 0 | 0 | 2 | – | – |
| `XDriver` | 0 | 0 | 0 | 0 | – | – |
| `CloakBrowser` | 0 | 0 | 0 | 3⁴ | – | – |
| `Scrapling` | 0 | 1 | 0 | 0 | – | – |
| `obscura` | 0 | 0 | 0 | 1 | 172 | 148 |
| `invisible_playwright` | 1 | 0 | 0 | 0 | – | – |
| `invisible_core` | 0 | 0 | 0 | 0 | – | – |
| `clearcote-browser` | 0 | 0 | 0 | 76⁵ | – | – |

³ Botasaurus: all in CLI and server tooling (`bota/`, `botasaurus_server/`). SeleniumBase: 12
are in `core/` launch helpers (driver `--version` probes and driver installs), the rest in
CLI and example code; see [finding 3](#3-seleniumbases-size-and-typing-make-it-hard-to-modify-safely).
⁴ The same unconditional default in the Python, Node and .NET wrappers
(`cloakbrowser/config.py:150`, `js/src/config.ts:194`, `dotnet/src/CloakBrowser/Config.cs:185`). See [finding 1](#1-cloakbrowser-disables-the-chromium-sandbox-by-default-and-the-playwright-sandbox-switch-cannot-restore-it).
⁵ Conditional in the SDKs' own code; Playwright adds it to a default `launch()` as well. The
SDKs add it when `serve()` runs as root on Linux, or once more after the sandbox failed to
start there (`sdk/python/clearcote/_launchopts.py:1358-1388`, used at `_serve.py:311-321,370`;
`sdk/node/src/index.ts:1669-1692`, call sites `:1913-1927,1973-1981`;
`sdk/dotnet/src/Clearcote/LaunchOpts.cs:1333-1355`) or when the opt-in canvas bridge is
enabled (`sdk/python/clearcote/_fingerprint.py:658-659`, `sdk/node/src/fingerprint.ts:802`,
`sdk/dotnet/src/Clearcote/Fingerprint.cs:636`). The Docker image, which is the default
route on an Intel Mac, runs `--no-sandbox` unless the container gets the shipped seccomp profile,
which the SDKs pass only on an x86_64 Docker (`sdk/node/src/docker.ts:759-770`); see
[finding 1](#1-cloakbrowser-disables-the-chromium-sandbox-by-default-and-the-playwright-sandbox-switch-cannot-restore-it).
Of the 76 hits in source, 25 are in that Docker code (`docker/`, `_docker.py`,
`docker.ts`, `DockerLaunch.cs`), 45 in the SDKs' launch, fingerprint and download code,
and 6 in smoke scripts and tooling. (The 84 reported at 2026-10-13 also counted
documentation; see [How the numbers were produced](#how-the-numbers-were-produced).)

</details>

<details>
<summary><b>Project hygiene</b></summary>


| Repo | CI workflows | `py.typed` | pre-commit | Dependabot | CONTRIBUTING | SECURITY.md | CHANGELOG |
|------|-------------:|:----------:|:----------:|:----------:|:------------:|:-----------:|:---------:|
| `camoufox` | 3 | – | – | – | yes | – | – |
| `camoucore` | 2 | yes | – | – | – | – | – |
| `patchright` | 8 | – | – | yes | – | – | – |
| `patchright-python` | 3 | – | – | yes | – | – | – |
| `SeleniumBase` | 6 | – | – | – | yes | yes | yes |
| `botasaurus` | 14 | – | – | – | yes | yes | – |
| `botasaurus-driver` | 0 | yes | – | – | – | – | – |
| `XDriver` | 1 | – | – | – | – | – | – |
| `CloakBrowser` | 2 | – | – | yes | – | yes | yes |
| `Scrapling` | 5 | yes | yes | – | yes | – | yes |
| `obscura` | 4 | – | – | – | yes | yes | – |
| `invisible_playwright` | 28 | yes | – | – | yes | yes | yes |
| `invisible_core` | 11 | yes | – | – | yes | – | – |
| `clearcote-browser` | 10 | – | – | – | yes | yes | – |

Only Scrapling runs pre-commit; CloakBrowser and both Patchright repositories configure Dependabot. Notable CI:
Patchright's `check_patch_impact.yml` (upstream drift detection), Clearcote's
`patch-integrity.yml` and `stealth-coherence` gate, Scrapling's `code-quality.yml`,
SeleniumBase's nightly matrix across macOS/Ubuntu/Windows.

---

</details>

## Per-tool assessment

**Camoufox** — two repositories since the launchers left the browser repository on
2026-11-28 (`dfb6f58`). The browser repository, `daijro/camoucat` (formerly
`daijro/camoufox`), counts 27.6k production lines (56.5k at 2026-11-20, launchers
included): the C++ additions, Juggler, build scripts and the `ci/` release pipeline. The 89
top-level `.patch` files under `browser/patches/`, plus 4 in its subdirectories, are not in
that count. Its largest production file is the generated
`browser/additions/gfx/skia/skia/src/opts/SkCpuEstimateTables.h` (3,098 lines); it has 251
test files and 39.0k test lines, and 48.1% annotation and 55.1% docstring coverage on its
Python side. Playwright's own suite is not carried in-tree (`make tests` in
`browser/Makefile` runs it through `ci/run_playwright.py`, which applies
`ci/skiplist.yml`). The launcher repository, `CamouBrowser/camoucore`, counts 68.0k
production lines of Python and TypeScript, which also cover the launcher of a separate
Chromium browser (Camouwolf); 289 test files and 54.8k test lines, 93.0% annotation and
57.0% docstring coverage, 0 bare excepts and 36 broad ones. The C++ patch stack is the part
you would have to modify, and it requires a full Firefox build to validate;
`browser/Makefile` and `browser/upstream.sh` automate the fetch-and-patch cycle, and fonts
are a 1.13 GB pinned release asset (`docs/FONTS.md`) unpacked by `make fonts-extract`.

**Patchright** — 6,983 lines of TypeScript, mostly AST surgery (`driver_patches/` is
4,818 lines in 38 files: 36 patch modules plus `index.ts` and `utils.ts`), plus 551 lines of Python packaging code in
`patchright-python`. The metric tables count 2 test files; `utils/custom_tests/` holds 3
custom specs and `utils/` a detection smoke test, and each release is gated in CI on
Playwright's own `chromium-page` and `chromium-library` suites run against the patched
driver (`patchright_tests.yml:111`, `:118`), together with fail-loud accessors. The code
is per-file modular.

**SeleniumBase** — see [finding 3](#3-seleniumbases-size-and-typing-make-it-hard-to-modify-safely).
103k production lines, 3.6% annotation coverage and a single 17.8k-line class. Release
cadence: 11 version bumps (4.58.3 to 4.60.5) between 2026-11-21 and 2026-12-24, and a
nightly three-OS CI matrix (`python-nightly-{mac,ubuntu,windows}.yml`).

**Botasaurus** — split across a framework monorepo and a driver repo with different
standards. 38 bare excepts; the driver has no tests; PyPI is ahead of the published
source. The Bézier input implementation (`human_curve_generator.py`) is the most
readable part and is self-contained enough to lift out.

**XDriver** — 295 lines (262 in `x_driver/*.py` plus a 33-line `setup.py`), zero tests, zero smells (trivially — there is almost no code).
The engineering content is in a prebuilt bundle nobody in this repository built. Nothing
to review, and nothing to maintain.

**CloakBrowser** — 33.4k lines of wrapper across Python, TypeScript, and C#. 100 test
files and 31.8k test lines. 96.1% annotation coverage and 25 broad excepts (0.8/kLOC),
against 81.0% and 95 (2.7/kLOC) at 2026-09-30, after the v0.6.0 rewrite of the humanize
layer into one engine for every action (`d4924d9`, clean-up `15cb83e`). The engine is
closed, so half the system cannot be reviewed from source. Ships Dependabot; the manual
release-archive attestation workflow (`attest-release.yml`) was deleted in `91effe4`
(2026-11-07), although the README still documents `gh attestation verify` for binary
archives, and `publish.yml` still signs and attests the Docker image. Since 0.5.11 the
wrapper unpacks signature-verified archives without per-entry screening
(`download.py:896-912` at 0.8.1). Since 0.7.0 every launch needs a licence key (free by
email, or paid); a key that cannot be validated or a failed GeoIP lookup aborts the
launch. See
[finding 1](#1-cloakbrowser-disables-the-chromium-sandbox-by-default-and-the-playwright-sandbox-switch-cannot-restore-it).

**Scrapling** — 87.0% annotation coverage, 58.4% docstrings, 0 bare excepts, 12 broad
excepts (0.9/kLOC) across 13.3k lines, 112 test files (0.5 added suites for the MCP
browser tools, network recording, remote sessions, Shadow DOM and the Cloudflare
solver's readiness and polling), and the only pre-commit configuration. 0.5 removed the
plain-Playwright browser tier (`_controllers.py`, `fetchers/chrome.py`) and moved the MCP
server into the `scrapling/core/ai/` package.
CloakBrowser (96.1%) and `invisible_core` (87.4%) have higher annotation coverage, with
broad-except densities of 0.8 and 1.4 per kLOC.
Scrapling's largest file is now `scrapling/parser.py` (1,436 lines): the 3,537-line
`ad_domains.py` data table left the tree in 0.5.3, when ad blocking and request routing
moved to the separate `playwright-blocker` package, which accounts for most of the drop
from 16.7k lines.

**Obscura** — 230.4k production lines, mostly Rust, in eleven member crates (plus the
non-member `crates/test-support`), the largest codebase here by line count. The largest
file is `obscura-js/src/runtime.rs` (31,423 lines); `obscura-render/src/dom.rs` is 23,492,
and `obscura-js` also carries a 22,297-line `js/bootstrap.js` (plus a 790-line
`indexed_db.js` spliced into it at build time). Smell counts are low for
its size (1 broad catch, 1 TODO, 17 prints). The error strategy is in
[finding 4](#4-obscuras-panic-containment-is-partial-and-depends-on-per-connection-threads).

**Clearcote** — 112k lines of SDK, tooling and script code (Python, TypeScript, C#), up
from 103k at 2026-11-20, across SDKs 0.70.1 to 0.82.0; the largest file is
`sdk/python/clearcote/_humanize.py` (4,350). Alongside are 63
readable patch files that are not in that count (62 at 2026-11-20), 451 test files and 10
CI workflows including a patch-integrity check and a stealth-coherence regression gate.
284 broad excepts (2.5/kLOC) is the third-highest density in the metrics table, after
SeleniumBase (5.0) and `invisible_playwright` (2.7). The stray backup-file diffs noted at
2026-10-13 are gone from `patches/`. One contributor, so review depth and continuity
depend on one person.

**invisible_playwright** — two packages. The wrapper is 50.9k first-party lines (19.9k under `src/`), counted
without the vendored Playwright-Python fork (`_pw/`, about 62,000 lines); its largest file is
the in-process Juggler server (`_juggler/server.py`, 9,361 lines), which since 0.48.0 can
also serve stock Playwright clients over a WebSocket (`_juggler/remote.py`). The core is
76.8k first-party lines (56.2k under `src/`) without `injected.js`, 11.0k of them the generated Windows keyboard
tables. Together: 1,320 and 464 test files, 88.5% and 87.4% annotation coverage, 55.3% and
60.8% docstrings, 136 and 106 broad excepts (2.7 and 1.4 per kLOC), 489 and 553 `print(`
calls, 25 and 43 sleep calls, 28 and 11 CI workflows. Neither package contains C/C++
sources; the engine is a separate patch series (`firefox_antidetect_patch`, 89 feature
folders against Firefox 159.0, read at `main` @ `271699f`; the files of one directory,
`gfx/idwr`, are in a private repository). `playwright` is
not a runtime dependency. The `eval`/`exec` and `shell=True` searches find nothing in
either installed package's source; the wrapper's three hits are in repository tooling (one real
`shell=True` in `ci/linux-images/probe.py:497`, two false `eval`/`exec` matches in `scripts/`).
The excluded `injected.js` bundle has 5 lines matching `eval(`. See
[finding 6](#6-invisible_playwrights-browser-makes-a-github-request-on-every-launch-and-since-engine-firefox-64-it-cannot-be-turned-off).

---

## How the numbers were produced

```bash
./scripts/sandbox.sh up
ssh <box> 'docker exec -i antidetect-box python3 -' < scripts/codemetrics.py > metrics.json
```

Every table in the metrics section is that script's output; none of it is hand-counted.
The script reads files as text, and Python through `ast.parse`; no project code is
imported or executed. Counting rules:

- **Vendored and generated trees excluded**: `node_modules`, `bundles`, `dist`, `build`,
  `target`, `vendor`, `third_party`, `__pycache__`, minified JS, lockfiles, `.patch`
  files, the vendored `json.hpp`, and invisible_playwright's vendored Playwright-Python
  fork (`_pw/`) and the bundled Juggler `injected.js` (at `_juggler/injected.js` in the
  wrapper until 2026-10-09, now at `juggler/injected.js` in `invisible_core`). The
  2026-10-13 run first missed the new path, which added 8,121 lines and an `eval` hit to
  `invisible_core`; the script was corrected and re-run before these tables were filled.
- **Test files excluded from production counts** and reported separately. For the
  Rust-only counts (`unsafe`, `.unwrap()`, `panic!`), items gated by `#[cfg(test)]`
  or `#[cfg(all(test, ...))]` and `#[test]` functions are also stripped, because Rust
  keeps unit tests inline in production files.
- **Lines** are counted the way `wc -l` counts them, over source extensions only (`py`,
  `js`, `ts`, `rs`, `cc`, `cpp`, `h`, `hpp`, `cs`). Pattern searches (smells, security)
  run over the same source extensions plus shell scripts (`sh`) and `Dockerfile*`. Until
  2026-11-20 they ran over every non-excluded file, Markdown included; Scrapling's
  translated documentation then pushed its `print(` count from 192 to 891 without a
  line of code changing, and CHANGELOG lines counted as `--no-sandbox` hits.
- **Annotated** means at least one parameter (including `*args`, `**kwargs` and
  positional-only parameters) or the return carries an annotation.

The exclusion rules are load-bearing. An earlier revision of this review applied the
exclusions to the line counts but not to the pattern searches, and reported 116 `eval`
calls in a 295-line project because it was scanning a vendored Playwright bundle. Any
metric here that looks implausible for a codebase's size should be checked against that
class of error first.

The 2026-09-30 revision found and fixed five defects in how the earlier tables were
produced, so some old numbers do not compare directly with the new ones. Details are in
the [changelog](CHANGELOG.md):

- ripgrep gives the **last** matching glob precedence, and the extension includes came
  after the excludes, so `*.hpp` re-included `json.hpp`. Camoufox's production count
  included the vendored 24,765-line `json.hpp`; at the 2026-08-14 commit the corrected
  figure is 25,351 lines, not 50,116.
- The `eval`/`exec` search used a lookbehind that ripgrep rejects without `-P`, so it
  returned 0 for every repository. It now runs, but its hits are mostly comments,
  method names and test helpers, so it is not shown as a security column.
- The typing figures ignored annotations on `*args`, `**kwargs` and positional-only
  parameters, which the stated rule includes.
- Largest-file and test-line figures counted one extra line per file.
- Obscura `.unwrap()` and `panic!` counts included inline Rust test modules. At the
  2026-08-14 commit the non-test figures are 102 matching lines and 1 `panic!`, not
  2,326 and 21; at 2026-09-30 they are 91 and 1, at 2026-10-13 95 and 1, at 2026-11-20
  103 and 1, and at 2026-12-27 148 and 1. On 2026-11-20 the script also began treating `*_tests.rs` files as tests: Obscura
  declares five sibling test modules that way (`#[cfg(test)] mod partial_document_tests;`),
  and counting them as production would have added 50 `.unwrap()` lines and 4 `panic!`.

---

### Commits reviewed

Source trees as of 2026-12-27 (`git log -1` in the sandbox):

| Tool | Repo | Commit | Date |
|------|------|--------|------|
| Camoufox | `camoufox` | `6950448` | 2026-12-27 |
| Camoufox | `camoucore` | `9e0589e` | 2026-12-27 |
| Patchright | `patchright` | `8955cbb` | 2026-12-17 |
| Patchright | `patchright-python` | `5ff6a45` | 2026-12-10 |
| SeleniumBase | `SeleniumBase` | `3b7e6dd` | 2026-12-24 |
| Botasaurus | `botasaurus` | `4868925` | 2026-12-21 |
| Botasaurus | `botasaurus-driver` | `db1d291` | 2026-07-30 |
| XDriver | `XDriver` | `b610852` | 2025-09-10 |
| CloakBrowser | `CloakBrowser` | `7d79a59` | 2026-12-27 |
| Scrapling | `Scrapling` | `5ada7ab` | 2026-12-23 |
| Obscura | `obscura` | `508d54e` | 2026-12-23 |
| invisible_playwright | `invisible_playwright` | `f1c75b5e` | 2026-12-27 |
| invisible_playwright | `invisible_core` | `c7db47c` | 2026-12-27 |
| invisible_playwright | `firefox_antidetect_patch` | `271699f` | 2026-12-27 |
| Clearcote | `clearcote-browser` | `7164142` | 2026-12-27 |

---

## Limits of this review

- **Static only.** Nothing was built, installed, or executed. Runtime behaviour, actual
  test pass rates, and performance are out of scope.
- **Counts are proxies, not verdicts.** `except Exception` is sometimes correct; `print`
  is output in a CLI and residue in a library. Every count in this document should be
  read with its location, which is why the findings section quotes file and line.
- **Closed components are unreviewable.** CloakBrowser's binary, XDriver's bundle and
  Clearcote's licensed builds cannot be assessed from source at all; their rows measure
  the public code only.
- **Generated code inflates some measures.** `botasaurus-driver`'s annotation coverage
  and Obscura's line count both include machine-generated files.
- **No dependency-vulnerability scan** was run, and no review of transitive dependencies.
  That is a worthwhile addition and is not present here.
- **Single reviewer, single pass.** No second opinion, and shallow clones (depth 50)
  limit history-based analysis.
