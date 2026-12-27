# Camoufox (renamed Camoucat) - Deep Technical Analysis

> **Tool Type:** Custom Firefox Build (Anti-Detect Browser)
> **Repository:** [github.com/daijro/camoucat](https://github.com/daijro/camoucat) (browser; formerly `daijro/camoufox`, which redirects) and [github.com/CamouBrowser/camoucore](https://github.com/CamouBrowser/camoucore) (Python and TypeScript launchers, since 2026-11-28)
> **Approach:** C++ level fingerprint injection + Juggler protocol isolation
> **Name:** the project renamed itself from Camoufox to **Camoucat** in December 2026 ([details](#rename-to-camoucat-december-2026)). This page keeps the name Camoufox, and its file name, for continuity with earlier revisions.
> **Verified in source (Tier A):** 89 patch files in `browser/patches/` plus 2 in `browser/patches/playwright/` (71 of the 89 diff C/C++ sources; the other 18 diff JS, WebIDL, manifest or build files), including `fingerprint-injection`, `navigator-spoofing`, `screen-spoofing`, `locale-spoofing`, `webrtc-ip-spoofing`, `webrtc-socks5-udp`, `zz-http3-socks5-udp`, `headless-gpu-webrender`, `cpu-vendor-estimates`. Humanized input is not in the browser: `humanize=True` runs the external `myuri` package (pinned at 5.1.5) in the launcher process. **The launcher reports anti-bot outcome counts to `api.camoubrowser.com` by default** (since camoucore 0.6.3; see [Launcher telemetry](#launcher-telemetry-on-by-default)). `Runtime.enable` is not applicable: automation runs over Juggler, not CDP.
> **Anti-bot service claims:** **none** — the project makes no claims about Cloudflare, DataDome, Kasada or similar, and its README instead **documents limitations**: some WAFs test SpiderMonkey engine behaviour, which no spoofing turns into Chromium (`README.md:520-521`), and "Camoucat can still be detected" because anti-bot vendors look for the one value that does not agree with the rest (`README.md:540-541`) (**Tier D** for coverage; the limitations are **Tier B**)
> **Maintenance:** Actively developed — browser `v159.0-beta.53` (2026-12-27, pre-release, Firefox 159.0); the latest non-pre-release is `v159.0-beta.48` (2026-12-14). Library: stable tag `v0.5.12` (2026-12-14) and pre-release tag `v0.5.13b6` (2026-12-27, same commit as `beta.53`), published as `camoucat`; the old PyPI name `camoufox` is at **0.5.11** (2026-12-13), a package that installs `camoucat`. Repository activity figures are in [STATUS.md](STATUS.md). MPL-2.0 (browser), MIT (launchers).
> **Verified:** 2026-12-27 against `daijro/camoucat` @ `6950448` (previous pass: `4c909d6`, 2026-11-20) and `CamouBrowser/camoucore` @ `9e0589e`.
>
> **Path convention:** paths starting with `camoucore/` are in `CamouBrowser/camoucore` at `9e0589e`; all other paths are in `daijro/camoucat` at `6950448`. `9e0589e` is newer than camoucore 0.9.4 (`2e3499c`), the release the newest library pre-release pins.

---

## Table of Contents

- [What is Camoufox?](#what-is-camoufox)
- [Version & Status (2026-12)](#version--status-2026-12)
- [Rename to Camoucat (December 2026)](#rename-to-camoucat-december-2026)
- [Launcher telemetry (on by default)](#launcher-telemetry-on-by-default)
- [How It Works](#how-it-works)
- [Properties of C++-Level Spoofing](#properties-of-c-level-spoofing)
- [Fingerprint Capabilities](#fingerprint-capabilities)
- [What Changed Since the 2026-11-20 Analysis](#what-changed-since-the-2026-11-20-analysis)
- [What Changed Since the 2026-10-13 Analysis](#what-changed-since-the-2026-10-13-analysis)
- [Pros and Cons](#pros-and-cons)
- [Installation & Usage](#installation--usage)
- [When to Use](#when-to-use)
- [Key Files](#key-files)

---

## What is Camoufox?

Camoufox is a **custom-built Firefox browser** designed specifically for web scraping and automation stealth. Unlike tools that patch or inject into existing browsers, Camoufox compiles Firefox from source with modifications at the C++ implementation level.

**Mechanism:** fingerprint values are substituted inside Firefox's C++ getters, before any value reaches JavaScript. Consequently the substitution is not observable through the techniques that detect JS-level patching — property-descriptor inspection, prototype-chain checks, or `Function.prototype.toString` comparison — because no JS-level wrapper exists. This constrains one detection method; it does not make the browser undetectable, and the project's own README documents a residual signal (SpiderMonkey engine behaviour identifies the browser as Firefox-based).

The project is authored by **daijro** (also the author of [BrowserForge](https://github.com/daijro/browserforge)); most commits since the previous pass are by Jake Writer (JWriter20). The C++ browser fork tracks upstream Firefox — the current base is **Firefox 159.0** (`browser/upstream.sh`). The browser repository holds the patches, additions, settings, build and tests (`browser/`), the CI and release pipeline (`ci/`) and thin release packages (`packages/`). The launchers, which wrap Playwright's Firefox driver, draw the fingerprint and start the binary, moved to the separate repository `CamouBrowser/camoucore` in `dfb6f58` (#1149, 2026-11-28). camoucore is one package per registry (PyPI and npm) holding a shared core, the Camoucat launcher, a launcher for a separate Chromium browser (Camouwolf, not covered here) and, on npm, an MCP server (`camoucore/README.md`).

---

## Version & Status (2026-12)

| Item | Value | Evidence |
|------|-------|----------|
| Latest release | `v159.0-beta.53`, 2026-12-27 (pre-release) | GitHub Releases API; tag at `6950448`, the same commit as library tag `v0.5.13b6` |
| Latest non-pre-release | `v159.0-beta.48` (2026-12-14); its notes call it "the stable browser for `camoucat` 0.5.12" | GitHub Releases API; tag at `612fe90` |
| Upstream Firefox base | **159.0** (unchanged) | `browser/upstream.sh` → `version=159.0` (`release=beta.35`; a browser release's number is taken from its tag at build time, `ci/release.py:35-37`) |
| Python package (current name) | `camoucat`; tags `v0.5.12` (stable) and `v0.5.13b1` to `v0.5.13b6`. The tree says 0.5.10; the release pipeline stamps the published version | `packages/camoucat/pypi/pyproject.toml`; git tags. The PyPI listing itself was not queried |
| Python package (old name) | `camoufox` **0.5.11** (2026-12-13): no code of its own, depends on `camoucat>=0.5.10`, classified "Inactive" | PyPI (`STATUS.md`); `packages/camoufox/pypi/pyproject.toml` |
| Launcher version pinned | `v0.5.12` pins camoucore **0.8.3**; `v0.5.13b6` and `main` pin **0.9.4** | `packages/camoucat/pypi/pyproject.toml` at each tag |
| Python requirement | `>=3.11` (wrapper); camoucore `>=3.11,<3.16` | `packages/camoucat/pypi/pyproject.toml`; `camoucore/python/pyproject.toml` |
| npm package | `camoucat` (Node 20 or newer, `playwright-core` below 1.63), and `camoufox` as the old name | `packages/camoucat/npm/package.json`, `packages/camoufox/npm/package.json`; npm publication not checked |
| Browser license | **MPL-2.0** (Firefox fork) | root `LICENSE`; `README.md:830` |
| Launcher license | **MIT** (wrappers and camoucore) | `README.md:831-833`; `camoucore/LICENSE` |
| Humanize engine | external `myuri` **5.1.5** (Python) / `@jwriter20/myuri` 5.1.5 (npm), pinned; its licence is not in the sandbox (**Tier D**) | `camoucore/python/pyproject.toml:72`; `camoucore/typescript/package.json:73` |
| Fingerprint generator | **BrowserForge** 2.0.1 (Apache-2.0), pinned, since camoucore 0.9.0; the stable `v0.5.12` still uses fpgen | `camoucore/python/pyproject.toml:58`, commit `3116779` (2026-12-17) |
| Primary language | **C++** patches over Firefox, Juggler in JavaScript, launchers in Python and TypeScript (camoucore) | tree layout |
| Last commit read | 2026-12-27 (`6950448`; camoucore `9e0589e`) | `git log` |
| Source patches | **89** top-level patches + **2** Playwright/Juggler patches (plus 2 vendored debloat patches, one LibreWolf and one Ghostery); 73 at the non-pre-release `v159.0-beta.48` | `browser/patches/*.patch`, `browser/patches/playwright/`, `browser/patches/librewolf/`, `browser/patches/ghostery/` |

> Note the licence split: the browser is a Firefox fork and is therefore **MPL-2.0**, while the launchers are **MIT** (`README.md:826-833`). No Cursory code is vendored in the tree since `v159.0-beta.43` (`browser/additions/juggler/input/` holds only `HumanDelay.js` and `MouseDispatch.js`); the README credits Cursory's recordings as what `myuri` replays (`README.md:842`). Builds up to `v159.0-beta.42` ship the vendored LGPLv3-or-later cursory-js inside Juggler.

> Build matrix (`.github/workflows/release.yml:236-248`): Linux, Windows and macOS for x86_64, arm64 and i686, minus Windows arm64 (commented "Fails (.mozbuild does not include clang++-cl)"), macOS i686 and Linux i686. `v159.0-beta.53` publishes six archives: Linux x86_64 and arm64, macOS x86_64 and arm64, Windows x86_64 and i686 (release assets). A new `sign-windows` job signs unsigned `.exe` and `.dll` files with Azure Artifact Signing and is skipped, with the packages published unsigned, when the signing account is not configured (`.github/workflows/release.yml:313-319`, `:401`); whether the `beta.53` archives are signed was not checked (**Tier D**).

> Release flow (`ci/release.py:4-26`, `.github/workflows/release.yml:58-59`, rule `releases-ride-a-twice-monthly-train`, `ci/tribal-rules.yml:1082`): scheduled releases ride a train on the 1st and 15th of each month, which promotes the newest pre-release to stable (refused while an issue labelled `regression` is open) and cuts the next one from `main`; a cut can also be dispatched by hand. Eleven browser releases (`beta.43` to `beta.53`) were tagged between 2026-11-22 and 2026-12-27. A published library carries `camoucat_pin/browser-pin.json` naming the browser build it was released with (`{}` in the repository). A downloaded browser archive is checked against the sha256 digest GitHub publishes for the asset (`camoucore/python/core/src/launcher/multiversion.py:415`, `verify_sha256`). Each browser release declares an interface number and the launchers refuse a browser outside `MIN_INTERFACE` to `INTERFACE` (`browser/INTERFACE`; `camoucore/python/camoucat/src/__version__.py:20-27`, all still 1).

---

## Rename to Camoucat (December 2026)

The README introduces the project as "Camoucat (formerly Camoufox)". What the tree shows was renamed, and when:

| What | From | To | Since |
|------|------|----|-------|
| PyPI/npm package | `camoufox` | `camoucat`, first published beside `camoufox`, then as the main package | `bc2a20f` (#1194) and `f163869` (#1196), 2026-12-12 |
| Browser application, binary, macOS bundle, release archives | `camoufox-bin`, `Camoufox.app`, `camoufox-<version>-…zip` | `camoucat-bin`, `Camoucat.app`, `camoucat-<version>-…zip` | `f163869`; first in `v159.0-beta.45` (2026-12-13); `beta.44` and earlier use the old names |
| Python and TypeScript API | `from camoufox.sync_api import Camoufox` | `from camoucat.sync_api import Camoucat` | camoucore 0.8.0 (`93530af`, 2026-12-12) |
| Command, environment variables, cache folder | `camoufox`, `CAMOUFOX_*`, `~/.cache/camoufox` | `camoucat`, `CAMOUCAT_*`, `~/.cache/camoucat` | camoucore 0.8.0 |
| Files, identifiers and docs (e.g. `camoucat.cfg`, `CamoucatWindow.sys.mjs`) | `camoufox.*` | `camoucat.*` | `b86ab03` (#1239), 2026-12-14 |
| Documentation site and service hosts | `camoufox.com` | `camoubrowser.com` | `b86ab03`; camoucore `bf788a0` (2026-12-20) |

The old names still work: `import camoufox`, `Camoufox`, `AsyncCamoufox` and the `camoufox` command are aliases of the same modules and warn that the name changed (`README.md:272-275`; `packages/camoufox/`; `camoucore/python/camoucat/src/product.py`; `camoucore/python/camoucat/src/async_api.py:53`). The `camoufox` package is no longer released with each browser; it depends on `camoucat>=0.5.10`, so `pip install -U camoufox` installs the current launcher (`0bef5a9`, #1231). The page-facing identity is unaffected: pages still load Firefox's own branding files (rule `pages-see-firefox-not-camoucat`, `ci/tribal-rules.yml:1036`; `branding-ui.patch`). The `CAMOU_CONFIG` variable and the `MaskConfig` helper keep their names. The reason for the rename is not stated in the commits read.

---

## Launcher telemetry (on by default)

New since the previous pass: the launcher counts anti-bot outcomes and sends the counts to the project. It is on unless turned off (`telemetry`, default `true`, `camoucore/python/camoucat/src/camoucat.defaults.json:3-7`).

| Aspect | What the source does (Tier A unless marked) |
|--------|---------------------------------------------|
| Since | camoucore 0.6.3 (tag 2026-11-29); in the `camoufox`/`camoucat` packages from `v0.5.10b3` (2026-12-04), first stable `v0.5.10` (2026-12-13). Not present at the previous pin |
| Mechanism | listens to each context's responses in the user's process, matches them against `antibot-rules.json` (15 providers, e.g. Cloudflare, DataDome, Akamai, Kasada, reCAPTCHA) and counts success, challenge, block or unknown per provider (`camoucore/python/core/src/telemetry.py:171-323`) |
| Destination | HTTP POST to `https://api.camoubrowser.com/v1/telemetry/antibot`, every 10 minutes and when the browser closes, only when there are counts (`telemetry.py:49-53`, `:350-359`, `:407-435`). It is sent with `urllib` from the launcher process, not through the launch's `proxy` option, so it leaves from the host's own address unless the environment sets a proxy |
| Payload | launcher name and version, browser version, cross-OS yes/no, passthrough yes/no, the proxy provider's registrable domain (`none`, `ip-address` or `self-hosted` otherwise), and the counts (`telemetry.py:106-125`, `:381-405`). No URL, site, cookie, proxy credential or identifier is in the payload |
| Server side | the project states that the reporting address is used only as an in-memory rate-limit key, never stored or logged, and that the data is for publishing proxy success rates (**Tier B**, `camoucat.defaults.json:5`) |
| Opt-out | `telemetry=False`, `CAMOUCAT_TELEMETRY=0` (or `CAMOUFOX_TELEMETRY=0`), or `DO_NOT_TRACK=1` (`telemetry.py:61-68`) |
| Not covered | `launch_server()` reports nothing (`camoucore/python/camoucat/docs/README.md`, "Telemetry"; `server.py:24` drops the option) |

The launcher's documentation describes it in a "Telemetry" section. The browser repository's README does not mention it; its "Telemetry and data reporting removed at compile time" row (`README.md:513`) is about Firefox's own telemetry.

---

## How It Works

### Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                    CAMOUFOX ARCHITECTURE                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌─────────────────┐    ┌─────────────────┐                     │
│  │  Python Library │───▶│  BrowserForge   │                     │
│  │  (camoucore)    │    │  Fingerprints   │                     │
│  │                 │    │  OR real presets│                     │
│  └────────┬────────┘    └────────┬────────┘                     │
│           │                      │                               │
│           ▼                      ▼                               │
│  ┌─────────────────────────────────────────┐                    │
│  │      JSON Config Generation (MaskConfig) │                    │
│  │   (Statistically accurate profiles OR    │                    │
│  │    real in-the-wild fingerprint presets) │                    │
│  └────────────────────┬────────────────────┘                    │
│                       │  (passed via CAMOU_CONFIG env / config)  │
│                       ▼                                          │
│  ┌─────────────────────────────────────────┐                    │
│  │      CUSTOM FIREFOX 159 BUILD            │                    │
│  │  ┌───────────────────────────────────┐  │                    │
│  │  │  C++ Fingerprint Injection        │  │                    │
│  │  │  (MaskConfig::Get* lookups)       │  │                    │
│  │  │  - Navigator properties           │  │                    │
│  │  │  - Screen dims (window is resized)│  │                    │
│  │  │  - WebGL params + shader precision│  │                    │
│  │  │  - CPU-vendor arithmetic, no noise│  │                    │
│  │  │  - Fonts / voices / media devices │  │                    │
│  │  │  - HTTP UA + Accept-Language      │  │                    │
│  │  └───────────────────────────────────┘  │                    │
│  │  ┌───────────────────────────────────┐  │                    │
│  │  │  Patched Juggler Protocol         │  │                    │
│  │  │  - Isolated execution scope       │  │                    │
│  │  │  - No page-visible artifacts      │  │                    │
│  │  │  - webdriver = false (C++ level)  │  │                    │
│  │  │  - Optional main-world eval (mw:) │  │                    │
│  │  └───────────────────────────────────┘  │                    │
│  └─────────────────────────────────────────┘                    │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

The config is read by a single C++ helper, `browser/additions/camoucfg/MaskConfig.hpp`, which every patch calls into. It parses the JSON that the launcher passes in the `CAMOU_CONFIG` environment variable (split across `CAMOU_CONFIG_1..N` when long). Patches ask it for a value (`MaskConfig::GetUint32("screen.colorDepth")`, `MaskConfig::GetString("headers.User-Agent")`, etc.); if the user or the fingerprint draw set one, the spoofed value is returned, otherwise the code falls through to the real Firefox implementation. Per-context values (one identity per Playwright context) bypass `CAMOU_CONFIG`: they are set through `window.setXxx()` helpers and stored per `userContextId` by `RoverfoxStorageManager` (`browser/patches/cross-process-storage.patch`, `docs/per-context-patches.md`). Since `0c98d2b` (2026-10-09) every per-context lookup takes the user context from the document's own principal, node or window (`RoverfoxStorageManager::UserContextId()`); before, a document without a browsing context (from `createHTMLDocument()` or `DOMParser`) read context 0, which could expose another context's GPU or font list (#839, per the commit message).

### C++ Level Fingerprint Injection

The core innovation is modifying Firefox's C++ source code to intercept property getters. From `browser/patches/fingerprint-injection.patch` (current source):

```cpp
// dom/base/nsScreen.cpp
int32_t nsScreen::PixelDepth() {
  if (auto value = MaskConfig::GetUint32("screen.colorDepth"))
    return value.value();
  if (auto value = MaskConfig::GetUint32("screen.pixelDepth"))
    return value.value();
  // Return 24 to prevent fingerprinting.
  ...
}

CSSIntRect nsScreen::GetAvailRect() {
  auto rect = MaskConfig::GetRect("screen.availLeft", "screen.availTop",
                                  "screen.availWidth", "screen.availHeight");
  if (rect.has_value()) { ... }
  ...
}
```

The same patch hooks `GetDevicePixelRatio` (the config value is read once per process and zoom scales it as stock scales the real one) and the worker-side `WorkerNavigator` getters (platform, appVersion, userAgent, hardwareConcurrency, GPC) — all through `MaskConfig::Get*`. **Window geometry is no longer read from the config in any getter**: `innerWidth`/`innerHeight`, `outerWidth`/`outerHeight` and `screenX`/`screenY` forward to stock, with comments in the patch saying that `CamoucatWindow.sys.mjs` sizes the real content area to the identity's inner size and moves the first window to the identity's position, so iframes, popups and moved windows report their own values as in stock (`fingerprint-injection.patch`, `GetOuterWidth`, `GetScreenX`, `GetScreenY` hunks). The sizing is in `browser/additions/browser/modules/CamoucatWindow.sys.mjs:157-299` (`applyWindowSize`, holding the size through a late window-manager frame) and the positioning in `:111-147` (`applyWindowPosition`), registered by `camoucat-window-module.patch`; the module's header comment says `chrome://browser/content/` is content-accessible and must stay byte-identical to stock. A window a page opened keeps the size its `window.open()` features ask for.

**What this changes:**
- The getter returns the configured value directly from C++
- There is no JavaScript wrapper or proxy on the property, so `Object.getOwnPropertyDescriptor()` shows a native accessor and `toString()` returns `[native code]`
- Getter cost is matched to stock in both directions. Per-context reads are memoised: `browser/patches/cross-process-storage.patch` records 380-680 ns for `navigator.hardwareConcurrency` and 820-940 ns for `screen.width` against stock 152.0.4's 45 ns and 130 ns before the memo (`:64-69`). `zz-stock-cost-parity.patch` then makes the spoofed getters do stock's own work first and substitute afterwards, because returning early had made them several times *faster* than stock (`screen.width` 18-24 ns vs 107 ns, `colorDepth` 10-15 vs 93, `maxTouchPoints` 18 vs 81; comment at `zz-stock-cost-parity.patch:240-246`). Both are timings a page can measure

### HTTP Header Spoofing (network layer, not TLS)

`browser/patches/network-patches.patch` hooks `netwerk/protocol/http/nsHttpHandler.cpp` to override the `User-Agent`, `Accept-Language` and `Accept-Encoding` request headers from the config (the User-Agent falls back to `navigator.userAgent` when `headers.User-Agent` is unset; it is now read once per process into a constant string because `UserAgent()` also runs off the main thread):

```cpp
// netwerk/protocol/http/nsHttpHandler.cpp (paraphrased)
for (const char* key : {"headers.User-Agent", "navigator.userAgent"})
  if (auto value = MaskConfig::GetString(key)) { /* spoofed UA, read once */ }
...
if (auto value = MaskConfig::GetString("headers.Accept-Language")) { /* use spoofed AL */ }
if (auto value = MaskConfig::GetString("headers.Accept-Encoding")) { /* use spoofed AE */ }
```

`per-context-http-user-agent.patch` sends a `NewContext()` identity's own User-Agent on requests that have no browsing context of their own (shared and service workers, CSP reports, keepalive fetches; `netwerk/protocol/http/HttpBaseChannel.cpp`), and `network-patches.patch` reads a `network:ipv4Only` key (rule `ipv4-only-network-not-disable-ipv6`, `ci/tribal-rules.yml:1013`).

### DNS, HTTP/3 and UDP behind a proxy

Most of the browser changes in `v159.0-beta.53` concern what a proxied browser sends (`docs/proxy-dns.md`; patch files read, behaviour not run):

- **HTTP/3 over SOCKS5** (`zz-http3-socks5-udp.patch`, `d8bca4c`): with a SOCKS5 proxy that grants UDP ASSOCIATE, QUIC goes through the proxy's UDP relay; a proxy that refuses gets TCP, never a direct datagram (rule `http3-behind-socks5-stays-in-the-relay`, `ci/tribal-rules.yml:1190`). Stock Firefox uses no HTTP/3 behind a proxy. HTTP proxies: no HTTP/3.
- **Name resolution**: by default the proxy resolves names. `proxy_dns="doh"` (SOCKS5 launch proxy only) makes the browser resolve by DNS over HTTPS through the proxy, using `mozilla.cloudflare-dns.com`, with no fallback (rule at `ci/tribal-rules.yml:1232`).
- **Host-side lookups closed**: `https-first-proxy-dns.patch` makes HTTPS-First wait for the page's proxy before looking up its HTTPS record, and `trr-prefetch-proxy-dns.patch` stops a host-side prefetch of the DoH server's name. The project's rules record that before the first fix the host resolved the name of about 1 in 30 `http://` pages opened behind a proxy (`ci/tribal-rules.yml:1266-1276`, **Tier B**).
- **Requests after a context closes** (beacons, keepalive fetches, service workers) keep that context's proxy; the rules record that they previously left from the host's address (`ci/tribal-rules.yml:1255-1264`, **Tier B**). `proxy-filter-after-pac-failure.patch` keeps the proxy when a PAC script fails.
- **Optimistic data**: a TLS ClientHello can travel behind the SOCKS5 CONNECT request, off by default (`network.proxy.socks5_optimistic_data`, `zz-socks5-optimistic-data.patch`).

> **Important limitation:** this is HTTP-header spoofing, **not TLS/JA3/JA4 fingerprint impersonation.** Camoufox sends a real Firefox TLS ClientHello (because it *is* Firefox), which is coherent for a Firefox persona but cannot be changed to look like Chrome. There is no ja3/ja4 rewriting in the source (re-checked at `6950448` and camoucore `9e0589e`: the only `ClientHello` references concern when it is sent behind a SOCKS5 proxy, and the only `ja4` references are BrowserForge field names in the launcher's data mapping).

### Juggler Protocol Isolation

Camoufox uses **Juggler** (Firefox's automation protocol used by Playwright) instead of CDP. The full Juggler implementation lives under `browser/additions/juggler/` and is patched to run in an isolated scope (as described in the project README, **Tier B**; the isolated and main worlds are implemented in `browser/additions/juggler/content/FrameTree.js` and `Runtime.js`). Since `e3f9a20` (#847, 2026-10-12) Juggler is no longer registered as a `chrome://` package: its files are installed under `modules/juggler/` and loaded from `resource://gre/modules/juggler/` (e.g. `browser/additions/juggler/protocol/Dispatcher.js:5-7`; rule `juggler-is-not-a-chrome-package`, `ci/tribal-rules.yml:1062`), and the browser is built with `MOZILLA_OFFICIAL` (`browser/assets/base.mozconfig:36`). `isolated-world-global-order.patch` keeps driver calls from defining interfaces on the page's window, and `debugger-invisible-to-content.patch` also keeps Juggler's and the isolated world's frames out of stacks and `caller` a page reads while a driver call runs, and names `mw:` code after the document rather than `debugger eval code` (`README.md:453`, `:462-463`, **Tier B** for the behaviour; patch files present). The commit message reports that hCaptcha's script probed `chrome://juggler/content/content/WorkerMain.js` with `new Worker()`, so any build that registered a `juggler` package could be told apart from stock Firefox (**Tier B**):

```
┌─────────────────────────────────────────────────────────────┐
│                    PAGE EXECUTION                            │
├─────────────────────────────────────────────────────────────┤
│  ┌──────────────────────┐  ┌──────────────────────┐         │
│  │   PAGE SCOPE         │  │   JUGGLER SCOPE      │         │
│  │   (Visible to JS)    │  │   (Isolated)         │         │
│  │                      │  │                      │         │
│  │  - User's website    │  │  - Playwright code   │         │
│  │  - Detection scripts │  │  - Element queries   │         │
│  │  - Anti-bot checks   │  │  - Script injection  │         │
│  │                      │  │  - Event listeners   │         │
│  │  ❌ Cannot see       │  │                      │         │
│  │     Juggler scope    │  │  ✅ Can read/modify  │         │
│  │                      │  │     page scope       │         │
│  └──────────────────────┘  └──────────────────────┘         │
│                                                              │
│  🔒 Complete isolation - no __playwright__ variables leak   │
│  🔓 Opt-in main-world eval via "mw:" script prefix          │
└─────────────────────────────────────────────────────────────┘
```

From `browser/patches/playwright/1-leak-fixes.patch` — the webdriver property fix at C++ level. The pre-image of `Navigator::Webdriver()` (Firefox with Playwright's patch applied) checks Marionette and RemoteAgent and otherwise returns `true` under a "Playwright is automating the browser" comment; Camoufox deletes those checks and returns a flat `false`:

```cpp
// dom/base/Navigator.cpp
/* static */
bool Navigator::Webdriver() {
  return false;
}
```

This is the patch's only change (it diffs only `dom/base/Navigator.cpp`). The project ships no `policies.json` (rule `no-enterprise-policies`, `ci/tribal-rules.yml:979`, which records that any policy file puts Firefox in visible enterprise mode, e.g. DNS over HTTPS stands down). A separate opt-in, `main_world_eval=True` (config key `allowMainWorld`), lets you run a script in the page's main world by prefixing it with `mw:` (e.g. `page.evaluate("mw:" + script)`) — otherwise Playwright scripts stay in the isolated world (`browser/additions/juggler/content/Runtime.js` refuses an `mw:` call unless the flag is set). Two further patches touch what content can observe: `debugger-invisible-to-content.patch` adds a Debugger flag so that attaching a Debugger does not cause content-visible side effects (extra stack capture, a disabled Promise return-value optimisation, wasm deoptimisation), and `window-setter-seal.patch` keeps the per-context `window.setXxx()` helpers off `window` once init scripts have run.

### BrowserForge Integration (default fingerprint synthesis)

When you don't supply values, the launcher fills them with **BrowserForge** ([daijro/browserforge](https://github.com/daijro/browserforge), pinned at 2.0.1), described by its README as a Bayesian model retrained weekly on "real, human-classified browser recordings" (**Tier B**), and then runs the draw through a coherence check:

```python
# camoucore/python/core/src/browserforge_model.py:181-192 (abridged)
fingerprint = self._generator.generate(browser=..., os=..., conditions=..., device='desktop', gpu="any")
# camoucore/python/camoucat/src/fingerprints.py:1657
fingerprint = _generator().generate(browser='Firefox', **conditions, **screen_conditions)
```

- The launcher drew from BrowserForge 1.x until 2026-09-24, from **fpgen** until camoucore 0.8.x, and from BrowserForge 2 since camoucore **0.9.0** (`3116779`, 2026-12-17). Library `v0.5.13b2` and later therefore use BrowserForge; the stable `v0.5.12` pins camoucore 0.8.3 and still uses fpgen. The model ships inside the BrowserForge package, so the separate sha256-pinned fpgen model download is gone. Module and function names (`from_fpgen`, `fpgen.yml`) and parts of the launcher's own reference still say fpgen. The TypeScript launcher uses `browserforge-js` 2.0.1.
- With no `os` argument the launcher passes no OS condition and BrowserForge draws one from its model (`camoucore/python/camoucat/src/fingerprints.py:1642-1657`). The `launch_options` docstring says `Default: ["windows", "macos", "linux"]` (`utils.py:1553-1556`). The model's OS weights were not read: its data ships in the published package, not in the repository (**Tier D**). The `cpu` option narrows the OS to those with a recorded GPU for that CPU.
- `camoucore/python/camoucat/src/coherence.py` (`validate()` / `apply()`) holds whole-identity rules — Apple-Silicon core counts, GPU vs OS, Intel-Mac GPU vs core count and screen, `colorDepth`, `maxTouchPoints`, per-OS `devicePixelRatio` steps, window chrome, CPU vs GPU, UA/platform architecture — and is applied to generated fingerprints, bundled presets and hand-written configs.
- **Core count and display scale are the drawn identity's** since camoucore 0.9.3; before, the host's core count could be reported when the browser was not pinned. On Linux and Windows the browser is pinned to that many cores **by default** (`pin_cpu_cores=False` turns it off; `async_api.py:169-172`, `utils.py:843-860`; rules `identity-cores-are-drawn` and `identity-dpr-is-drawn`, `ci/tribal-rules.yml:312-350`). The launcher's documentation says this serialises concurrent launches.
- **Fonts**: a drawn identity on another OS gets one of the font lists BrowserForge records for Firefox on that OS (54 Windows, 10 macOS, 62 Linux lists in `font-lists.json`), instead of a list assembled from parts (`fingerprints.py:226-300`; camoucore 0.9.2). Voices and media devices come from catalogues in the package.
- **GPU and canvas planning**: `plan_rendering` (`camoucore/python/camoucat/src/utils.py:1004-1023`) decides the GPU. On the host's OS with no GPU named, the launcher now writes **no** WebGL vendor, renderer or parameters: the browser reports its own, as stock Firefox on that machine does, and no probe browser is started (camoucore 0.9.0, `58d8434`). A host without a working GPU driver therefore reports its software renderer (`llvmpipe` on Linux). When the identity claims another OS or names a GPU (`webgl_config`, a preset's GPU, a `webGl:*` key, including the host's own GPU), canvas and WebGL readback are replaced by `privacy.resistFingerprinting`'s random placeholder with a `LeakWarning` (`utils.py:2609-2617`; rule `cross-os-canvas-is-the-rfp-placeholder`, `ci/tribal-rules.yml:519`; `README.md:414-440`). A `webgl_config` pair must be one recorded for Firefox on that OS, otherwise `ValueError` (`webgl.py:246`). Avail-screen and touch values are claimed as Firefox's baseline fingerprinting protection reports them: the screen less 48 px on Windows, 76 px on macOS and nothing on Linux; more than one touch point becomes 5 (`follow_baseline_protection`, `fingerprints.py:764`).
- **CPU vendor**: canvas readback and encoded Opus differ between Intel and AMD (the RCPPS/RSQRTPS estimate tables), and far more between x86-64 and ARM64. `cpu-vendor-estimates.patch` (28,244 lines, mostly translated vector code) makes the build compute as the claimed CPU (rule `canvas-follows-the-claimed-cpu-vendor`, `ci/tribal-rules.yml:488`). The CPU follows the GPU or a core count only Intel ships where that decides it, otherwise x86 at 81.4% Intel, a figure taken from the Firefox Public Data Report (`set_cpu_default`, `fingerprints.py:729-757`; `launcher-constants.json:58`).

### Real Fingerprint Presets (opt-in)

The launcher also ships bundles of **recorded** fingerprints. `camoucore/python/camoucat/src/fingerprint-presets-v150.json` holds **239 presets** — 143 Windows / 37 macOS / 59 Linux (`min_firefox_version: 149`, `source: roverfox_fingerprints`); `fingerprint-presets.json` is an older bundle of 88 presets (57 / 14 / 17). At the previous pin they held 284 and 112; the smaller bundles arrived with the move to BrowserForge 2 (`3116779`). `_select_presets_file()` (`fingerprints.py:1036-1049`) picks the v150 bundle for binaries at Firefox 149 or later, and `from_preset()` rewrites the UA's Firefox version to the active binary's (`fingerprints.py:1177-1180`). Opt in with `fingerprint_preset=True`; pass a preset dict instead of `True` to pin a specific identity. A preset's GPU counts as a named GPU, so with the default `canvas_noise=None` a preset launch gets the canvas placeholder (see above).

### Passthrough and Camoucat Pro

- `passthrough=True` launches the browser as the host machine: nothing is drawn or injected, and options that set an identity raise `ValueError` (`camoucore/python/camoucat/docs/README.md`, "Passthrough"; `camoucore/python/core/src/passthrough.py`).
- **Camoucat Pro** is a paid service described in the launcher's documentation: a separate Pro browser build that runs on a lease, stored profiles synced through `api.camoubrowser.com`, managed proxies and WebGL drawn on a remote GPU. The documentation says it "has not opened to everyone yet"; a Pro option without a key raises `ProNotLaunched` (`utils.py:1282-1288`, `pro.py:262`). The client code for it is in the public launcher (`pro.py`, `pro_profile.py`, `pro_state.py`, `pro_update.py`). The Pro browser build's source is not in the repositories read (**Tier D**).

---

## Properties of C++-Level Spoofing

### vs. JavaScript Injection (puppeteer-extra-stealth, etc.)

| Detection Method | JS Injection | Camoufox |
|-----------------|--------------|----------|
| `Object.getOwnPropertyDescriptor` check | ❌ Detectable | ✅ Native |
| `Function.toString()` returns `[native code]` | ❌ Often fails | ✅ Native (no JS wrapper) |
| Worker vs main context mismatch | ❌ Detectable | ✅ Worker getters are hooked as well (`WorkerNavigator.cpp`); main/worker mismatches have occurred as bugs and were fixed (e.g. GPC, #760) |
| Property access timing analysis | ❌ Delay | ✅ No JS wrapper call; per-context reads are memoised, and spoofed getters do stock's work before substituting so they are not faster than stock either (`zz-stock-cost-parity.patch`, see above) |

### vs. CDP-based Solutions (Playwright/Chrome, Puppeteer)

| Detection Method | CDP-based | Camoufox |
|-----------------|-----------|----------|
| `navigator.webdriver` | Patchable but leaky | ✅ C++ level false |
| `window.__playwright__` | ❌ Present | ✅ Isolated Juggler scope |
| `Runtime.enable` detection | ❌ Detectable | ✅ Uses Juggler, not CDP |

---

## Fingerprint Capabilities

Coverage is broad and applied natively. The patches map onto these areas (non-exhaustive; 89 top-level patch files):

| Category | Properties Spoofed | Patch(es) |
|----------|-------------------|-----------|
| **Navigator** | userAgent, platform, hardwareConcurrency, oscpu, appVersion (now also per context, `setNavigatorAppVersion`), language, globalPrivacyControl (window and workers), maxTouchPoints; `doNotTrack` is set as a pref by the launcher; a context's own User-Agent on worker and other context-less requests | `navigator-spoofing.patch`, `fingerprint-injection.patch`, `touchscreen-fingerprint-spoofing.patch`, `locale-spoofing.patch`, `per-context-http-user-agent.patch` |
| **Screen** | width, height, availLeft/Top/Width/Height, colorDepth, pixelDepth (the CSS `color` media feature follows `colorDepth`); under the launcher's Xvfb display the X screen itself reports the claimed screen when it is smaller, and since `v159.0-beta.45` headless mode reports the claimed screen | `screen-spoofing.patch`, `fingerprint-injection.patch`, `virtual-display-claimed-screen.patch`, `headless-claimed-screen.patch` |
| **Window** | devicePixelRatio (zoom-scaled as in stock). `innerWidth`/`innerHeight`, `outerWidth`/`outerHeight` and `screenX`/`screenY` are **not** read from the config in any getter: the real window is sized and placed to the identity's values; headless windows have a desktop window's frame, so outer sizes exceed inner sizes | `fingerprint-injection.patch`, `camoucat-window-module.patch` (`CamoucatWindow.sys.mjs`), `window-position-wm-placement.patch`, `window-frame-headless.patch` |
| **WebGL / WebGPU** | UNMASKED_VENDOR/RENDERER (after stock's fingerprinting-protection checks, as for `RENDERER`), parameter table, supported extensions, shader precision formats; `getContextAttributes()` and live state (e.g. `lineWidth`, viewport) come from the real context. Browser-owned values follow Firefox 159 (e.g. `EXT_texture_norm16` on WebGL2, `EXT_clip_control`, the 64 KiB `MAX_UNIFORM_BLOCK_SIZE` cap; WebGL1 reports WebGL2's value for every shared parameter) rather than older recordings (rule `webgl-browser-owned-values-follow-firefox`, `ci/tribal-rules.yml:581`). On the host's OS the browser reports its own GPU, or `llvmpipe` on a software-rendering host. Since `v159.0-beta.49` headless mode composites and renders on the host's GPU (`headless-gpu-webrender.patch`, `layers.gpu-process.allow-headless`; on Linux the launcher or `gpu=` names the card) and in software where there is none. `navigator.gpu` exists only where Firefox exposes it for the claimed device (Windows, Apple Silicon), and the adapter is the host's only for an identity that claims no GPU of its own; otherwise the `gfx.blacklist.webgpu` pref blocks it (`ci/tribal-rules.yml:559`) | `webgl-spoofing.patch`, `offscreen-webgl2-pref.patch`, `headless-software-webgl.patch`, `headless-gpu-webrender.patch`; WebGPU through launcher prefs (`host_rendering.py`) |
| **Audio** | sampleRate, output latency, max channel count. **No audio noise** (the `audio:seed` key is marked `removed` in `158.0-beta.41`, `browser/settings/properties.json:146`); the render is stock's, one value per CPU architecture, the same in every context and launch (rule `audio-is-not-noised`, `ci/tribal-rules.yml:460`, which records 106 stock runs giving one value per architecture). A caller passing `audio:seed` gets a `FutureWarning` and the key is dropped (`camoucore/python/camoucat/src/fingerprints.py:146`) | `audio-context-spoofing.patch` |
| **CPU arithmetic** | canvas composite operations, encoded Opus, and on an x86-64/ARM64 mismatch also Web Audio, NaN signs and relaxed-SIMD wasm, computed as the claimed CPU (Intel, AMD or ARM64) computes them (config keys `cpu:arch`, `cpu:manufacturer`) | `cpu-vendor-estimates.patch` |
| **Fonts** | per-context installed-font list, system-UI and CSS2 system fonts following the context's own claimed OS, per-context font-group plumbing; no glyph-spacing or metrics noise (rule `no-glyph-spacing-noise`, `ci/tribal-rules.yml:422`); an unknown family falls back to the default sans on Windows and macOS identities; `local()` fonts are filtered by the context's list | `font-list-spoofing.patch`, `font-hijacker.patch`, `system-ui-font-spoofing.patch`, `font-system-fonts-css2.patch`, `anti-font-fingerprinting.patch`, `fontfaceset-privileged-ready.patch` |
| **Canvas** | not noised when the identity claims the host's OS and GPU: pixels are what the GPU and fonts render, with stock's per-session PNG `deBG` chunk left on (`ci/tribal-rules.yml:437`, rule `canvas-is-not-noised`; no `canvas:seed`), but the arithmetic follows the claimed CPU vendor (row above). When the identity claims another OS or GPU, the launchers turn on Firefox's `privacy.resistFingerprinting` canvas targets through the baseline overrides, so canvas and WebGL readback return random placeholder data, as in LibreWolf, Tor Browser and Mullvad Browser; stock Firefox does not do this, and the launch emits a `LeakWarning` (`canvas_noise`, default `None` = on only in that case; `ci/tribal-rules.yml:519`, `camoucore/python/camoucat/src/utils.py:2609-2617`). Since `v159.0-beta.51` the placeholder also covers canvas pixels read back through a WebCodecs `VideoFrame`. With no `os` argument BrowserForge draws the OS, so whether a default launch claims the host's OS depends on its OS mix and the host | `webcodecs-canvas-protection.patch` (otherwise prefs) |
| **Speech/Voices** | speechSynthesis voices (`speak()` on a spoofed voice starts and ends after the text's duration); `voices:speechd` key | `speech-voices-spoofing.patch`, `voice-spoofing.patch` |
| **Media** | enumerateDevices output with labels and group ids (a fake media engine, so a claimed device captures), codec-support probes (`media:spoof_codecs`) | `media-device-spoofing.patch`, `media-codec-spoofing.patch` |
| **Network** | WebRTC ICE IP (protocol level; fabricated host candidates take a port in the claimed OS's ephemeral range); a srflx candidate comes only from a real STUN answer and is never invented (rule `no-made-up-srflx`, `ci/tribal-rules.yml:393`; `webrtc-ip-spoofing.patch:489-494`); behind a SOCKS5 proxy, STUN/TURN/peer UDP goes through the proxy's UDP relay (UDP ASSOCIATE; `README.md:400`, **Tier B** for the end-to-end behaviour), and behind a proxy with no UDP path the page sees a machine whose UDP is blocked (host candidates only); Juggler records which contexts are proxied (`ci/tribal-rules.yml:408`); HTTP User-Agent + Accept-Language + Accept-Encoding; `network:ipv4Only`; the build's own User-Agent app name is set to `Firefox` (`MOZ_APP_UA_NAME`) | `webrtc-ip-spoofing.patch`, `webrtc-socks5-udp.patch`, `zz-webrtc-relay-host-port.patch`, `zz-http3-socks5-udp.patch`, `webrtc-proxy-local-network.patch`, `zz-webrtc-proxied-context.patch`, `network-patches.patch`, `user-agent-app-name.patch` |
| **Geo/Locale** | geolocation, timezone (per realm, including `document.lastModified` and XSLT dates), locale (Intl; the OS/default locale only), browser UI strings through packaged language packs; `geoip=True` reads the GeoIP AIO database by default (GeoLite2 `deprecated: true`, `camoucore/python/core/src/geoip.yml`) | `geolocation-spoofing.patch`, `timezone-spoofing.patch`, `locale-spoofing.patch` |
| **Host parity (Windows identity on a non-Windows host)** | `Math.sin/cos/tan/pow` computed with the Windows CRT's algorithms (`javascript.options.use_ucrt_math`); Windows shortcut tables and AltGr behaviour (`input:windowsKeyboard`); Windows behaviour prefs and scrollbars from the launcher; native line endings and six WebAuthn capability answers follow the presented OS. Browser-wide, not per context (`docs/HOST-PARITY.md`) | `windows-crt-math.patch`, `windows-keyboard.patch`, `native-line-break.patch`, `webauthn-client-capabilities.patch`, `webauthn-uvpaa-macos.patch` |
| **DOM/behavior** | closed shadow-root piercing for automation (opt-in `forceScopeAccess`; in locators too since `beta.53`), forced default pointer (any-pointer gains coarse only when `maxTouchPoints` > 0), optional instant CSS animations (`instantAnimations`, off by default), option-targeted events on `<select>` commits, mouse moves coalesced per frame like a 125 Hz mouse, `drag` events at the drag source, a pointer-lock crash fix for windows partly off-screen on X11, for a Windows identity, driven input events stamped on Windows' 15.625 ms tick (`MaskConfig::InputTimeStamp`, `browser/additions/camoucfg/MaskConfig.hpp:458-468`; `input-timestamp-tick.patch`) | `shadow-root-bypass.patch`, `force-default-pointer.patch`, `no-css-animations.patch`, `trusted-automation-events.patch`, `input-coalescing-parity.patch`, `drag-source-events.patch`, `pointer-lock-offscreen.patch`, `input-timestamp-tick.patch`, `juggler-input-hit-test.patch` |
| **Background traffic** | Remote Settings collections come only from the build's pinned dumps; Push connects only once a page subscribes; Nimbus starts without Normandy; `about:studies` registered as in stock (rule `no-background-traffic`, `ci/tribal-rules.yml:993`). Media plugin updates stay on: a fresh profile asks Mozilla for them and downloads them from Cisco and Google (same rule) | `bundled-remote-settings.patch`, `push-connect-on-demand.patch`, `nimbus-without-normandy.patch`, `about-pages-parity.patch` |

WebRTC spoofing is a real protocol-level implementation (`WebRTCIPManager` plus hooks in `PeerConnectionImpl.cpp` for SDP, ICE candidates and `getStats()`, keyed per user context), not just a JS toggle — though you can also fully disable WebRTC with `block_webrtc=True`.

---

## What Changed Since the 2026-11-20 Analysis

`6950448` (2026-12-27) is 272 commits ahead of `4c909d6` in the browser repository. The large deletion count in that diff (about 91,000 lines) is mostly the launchers leaving the repository, not removed features. Browser releases since: `v159.0-beta.43` (2026-11-22) to `beta.53` (2026-12-27); `beta.46`, `beta.47` and `beta.48` are the non-pre-releases among them. Unless noted, launcher changes below are in the library pre-releases `v0.5.13b*`, not in the stable `v0.5.12`.

- **Project renamed to Camoucat** (2026-12-12 to 12-14): see [Rename to Camoucat](#rename-to-camoucat-december-2026).
- **Launchers moved to `CamouBrowser/camoucore`** (`dfb6f58`, #1149, 2026-11-28); `python/` and `typescript/` are gone from the browser repository and `packages/` holds wrappers that pin one exact camoucore version.
- **Default-on launcher telemetry** (camoucore 0.6.3; stable since library 0.5.10): see [Launcher telemetry](#launcher-telemetry-on-by-default).
- **BrowserForge 2 replaces fpgen** as the generator (camoucore 0.9.0); preset bundles shrank from 284 and 112 to 239 and 88; font lists are drawn whole from recorded ones (0.9.2); core count and display scale are the drawn ones and core pinning is on by default (0.9.3).
- **On the host's OS no GPU is claimed**: the browser reports its own WebGL data instead of a recorded match for the host's GPU (camoucore 0.9.0).
- **Patch set 65 → 89**, none removed (`camoufox-window-module` became `camoucat-window-module`). Added: `branding-ui`, `debugger-script-load-group`, `emoji-fallback-font-resource`, `extension-startup-gc`, `headless-claimed-screen`, `headless-gpu-webrender`, `hidden-legacy-home`, `https-first-proxy-dns`, `idle-window-trim`, `juggler-input-hit-test`, `native-line-break`, `pointer-lock-unadjusted`, `proxy-filter-after-pac-failure`, `trr-prefetch-proxy-dns`, `update-url-firefox-version`, `webauthn-client-capabilities`, `webauthn-uvpaa-macos`, `webcodecs-canvas-protection`, `window-frame-headless`, `windows-import-lib-dist-subdir`, `windows-version-info-vendor`, `zz-http3-socks5-udp`, `zz-socks5-optimistic-data`, `zz-webrtc-relay-host-port`.
- **Headless on the GPU** (`8c2b00a`, from `v159.0-beta.49`): headless mode draws on the host's GPU with a desktop window's frame and the claimed screen; `headless="virtual"` and `"virtual-gpu"` still work and are deprecated (`README.md:498-500`).
- **HTTP/3, DNS and late requests behind a proxy** (`v159.0-beta.53`): see [DNS, HTTP/3 and UDP behind a proxy](#dns-http3-and-udp-behind-a-proxy). New `proxy_dns` launch option.
- **SOCKS5 proxies with a username and password** are accepted at launch and per context; the launcher hands the credentials to Juggler, since Playwright refuses them (`camoucore/python/camoucat/src/ip.py:18-45`).
- **Canvas readback through WebCodecs** `VideoFrame` is covered by the placeholder (`webcodecs-canvas-protection.patch`, `v159.0-beta.51`).
- **Humanized input in every release since `v159.0-beta.43`** runs in the launcher; `myuri` 4.0.0 → 5.1.5, with a new `settings` key (speeds, typing mistakes, pauses). `humanize` still defaults to off.
- **Juggler** follows a page across processes and the back/forward cache, routes mouse input through the compositor's hit test, and drives Firefox's `about:` pages (commit messages, **Tier B**; `juggler-input-hit-test.patch` read).
- **Config keys unchanged**: 79 live and 65 marked `removed` in `browser/settings/properties.json`.
- **Font bundle v2**: 1,616 faces, 2.6 GB extracted, 1.13 GB archive (`docs/FONTS.md:16-17`; release `font-bundle-v2`).
- **uBlock Origin** (bundled, pinned 1.75.4, on by default through the launcher) starts from precompiled filter lists.

Re-verified at `6950448` / camoucore `9e0589e`:

- **Exit-IP lookup** for a proxied `NewContext()` through the proxy to `ip-api.com` unless all four of `webrtc_ip`, `timezone_id`, `locale` and `geolocation` are given (`camoucore/python/core/src/ip.py:105-133`; `camoucore/python/camoucat/src/utils.py:1069-1096`; a failed lookup raises `InvalidIP`); launch-level `geoip=True` derives location, timezone and locale, and without a proxy also looks up the host's public IPv6 address (`utils.py:725-740`).
- **`main_world_eval` with the `mw:` prefix** (`browser/additions/juggler/content/Runtime.js:59-98`, `:397-398`), **`disable_coop`**, **`fonts` / `custom_fonts_only`**, `canvas_noise`.
- **14 `window.setXxx()` helpers** and their seal (`window-setter-seal.patch`; rule `fingerprint-setters-sealed-per-window`, `ci/tribal-rules.yml:720`).
- **`navigator.webdriver`** is a flat `false` (`browser/patches/playwright/1-leak-fixes.patch`, its only change).
- **No TLS fingerprint code** in the browser or launcher trees.

---

## What Changed Since the 2026-10-13 Analysis

*(As of `4c909d6`, when the launchers were still in the browser repository. Older sections are in the [changelog](CHANGELOG.md).)*

- **Firefox 156.0.1 → 159.0**; WebGL browser-owned values updated for 159.
- **Patch set 42 → 65**: `audio-fingerprint-manager` and `no-search-engines` removed; 25 added, among them `cpu-vendor-estimates`, `webrtc-socks5-udp`, `zz-stock-cost-parity`, `per-context-http-user-agent`, `windows-crt-math`, `windows-keyboard`.
- **Audio noise removed**; the render is stock's for the host (or claimed) CPU architecture.
- **CPU-vendor arithmetic** and the `cpu` launch option.
- **Window geometry no longer spoofed in getters**: the real window is resized and placed.
- **WebRTC**: no fabricated srflx candidate; WebRTC UDP over a SOCKS5 proxy's UDP relay.
- **Humanized input moved out of the browser** (`8b64b52`, after `v159.0-beta.42`).
- **No `policies.json`**; stock search engines returned; Remote Settings from pinned dumps, Push on demand.
- **Twice-monthly release train**; stock's PGO profile and LTO mode.

---

## Pros and Cons

### Advantages

| Pro | Details |
|-----|---------|
| **C++ level spoofing** | Values are substituted in native getters; no JS-level wrapper exists to inspect through descriptor, prototype or `toString()` checks |
| **Juggler isolation** | Page agent runs in an isolated scope (README, Tier B); not CDP, so no `Runtime.enable` tell |
| **Distribution-based draws** | BrowserForge model plus `coherence.py` rules (README, Tier B for the model's accuracy; fpgen in the stable `v0.5.12`); or opt into 239 recorded fingerprint presets |
| **Per-context identities** | `NewContext()` gives each context a fresh drawn (or preset) identity, plus per-context proxy, with timezone, locale, geolocation and WebRTC IP taken from the proxy's exit IP; setters sealed before page script runs. Without `canvas_noise`, contexts keep the host's OS and GPU |
| **Coverage** | Navigator, Screen, WebGL/WebGPU, audio device values, CPU-vendor arithmetic, Fonts, Voices, Media devices, WebRTC (including UDP through a SOCKS5 relay), geo/locale (canvas is not noised on the host's OS; random placeholder readback on another OS or GPU) |
| **No noise by design** | Canvas, audio render and text widths are left as stock renders them for the claimed hardware; the project's rules record that noise produces values no real machine produces (`ci/tribal-rules.yml:422-487`) |
| **Active development** | Tracks current Firefox (base 159.0); latest release and last commit read 2026-12-27 |
| **Humanized input** | `humanize=True` drives Playwright through `myuri` in the launcher process (per-channel, replaceable parts, one seed for Python and TypeScript) |
| **Proxy traffic** | WebRTC and HTTP/3 UDP go through a SOCKS5 proxy's relay; SOCKS5 credentials accepted; names resolved by the proxy or by DoH through it |
| **Debloated** | Firefox's telemetry and data reporting removed at compile time, onboarding disabled, Mozilla services and background traffic turned off in `camoucat.cfg` (`README.md:509-517`); no enterprise policy file. Stock search engines are kept (rule at `ci/tribal-rules.yml:979`). The launcher has its own telemetry, see Disadvantages |
| **Open source** | Browser MPL-2.0, Python and TypeScript launchers MIT — patches are all readable in `browser/patches/`, the launchers in `CamouBrowser/camoucore` |

### Disadvantages

| Con | Details |
|-----|---------|
| **Firefox only** | Cannot impersonate Chrome; Firefox is a small share of real traffic |
| **No TLS impersonation** | Sends genuine Firefox TLS (coherent, but can't be reshaped to Chrome JA3/JA4) |
| **Launcher telemetry on by default** | Anti-bot outcome counts and the proxy provider's domain are sent to `api.camoubrowser.com` from the host's own address; `telemetry=False`, `CAMOUCAT_TELEMETRY=0` or `DO_NOT_TRACK=1` turns it off ([details](#launcher-telemetry-on-by-default)) |
| **SpiderMonkey detection** | Some WAFs treat Firefox engine more suspiciously |
| **Build complexity** | Building the browser from source needs a Linux host (Windows and macOS are cross-compiled; `AGENTS.md:156-157`, `README.md:654-655`), with stock's PGO profiles and LTO; the font bundle is a separate 1.13 GB download (2.6 GB extracted, `docs/FONTS.md:16-17`). Most users fetch the prebuilt binary. The LTO link needs about 12 GB of memory (`README.md:700`) |
| **No Windows ARM64 build** | `release.yml` excludes Windows arm64 (commented "Fails (.mozbuild does not include clang++-cl)", `.github/workflows/release.yml:241-243`) |
| **Release lag** | By design the newest browser build is a pre-release: each train run promotes the previous pre-release and cuts a new one (`ci/release.py:4-17`). The stable pair is `v159.0-beta.48` with library `v0.5.12`, which predates GPU headless mode, HTTP/3 over SOCKS5, the BrowserForge switch and the drawn core count |
| **Cross-OS canvas differs from stock** | An identity claiming another OS or GPU than the host's gets random canvas/WebGL readback, which stock Firefox does not produce (the launcher warns; `ci/tribal-rules.yml:519`) |
| **Host-OS rendering** | The project docs state that the per-context patches control what APIs report, not how the host OS renders: text rasterisation, GPU rasterisation, system colours and real shader precision still show the host (`docs/per-context-patches.md:216`, "Known limitations", Tier B); the same section recommends running each identity on the OS it claims, or `canvas_noise=True`. Host-parity settings for Windows identities are browser-wide, not per context (`docs/HOST-PARITY.md`) |
| **Server hosts read as servers** | A host with no working GPU driver reports `llvmpipe`, which the project itself rates "less stealthy" (`README.md:420-428`) |

---

## Installation & Usage

### Quick Start

```bash
pip install -U "camoucat[geoip]"
# fetch the matching browser binary:
camoucat fetch
```

(`pip install camoufox` and `from camoufox.sync_api import Camoufox` still work, with a warning that the name changed.)

```python
# Sync API
from camoucat.sync_api import Camoucat

with Camoucat() as browser:
    page = browser.new_page()
    page.goto("https://example.com")
```

```python
# Async API
from camoucat.async_api import AsyncCamoucat

async with AsyncCamoucat() as browser:
    page = await browser.new_page()
    await page.goto("https://example.com")
```

### TypeScript / JavaScript

```javascript
import { Camoucat } from "camoucat";

const browser = await Camoucat({ headless: true });
const page = await browser.newPage();
await page.goto("https://example.com");
await browser.close();
```

(`README.md:304-312`; install with `npm install camoucat playwright-core`; npm publication not verified.)

### Without telemetry

```python
with Camoucat(telemetry=False) as browser:  # or CAMOUCAT_TELEMETRY=0 / DO_NOT_TRACK=1
    page = browser.new_page()
```

### Custom Fingerprint (raw config)

```python
config = {
    "window.innerWidth": 1920,
    "window.innerHeight": 1080,
    "navigator.platform": "Win32",
}

with Camoucat(config=config) as browser:
    page = browser.new_page()
```

### Real Fingerprint Preset

```python
# Use a recorded fingerprint instead of a generated one
with Camoucat(fingerprint_preset=True, os="macos") as browser:
    page = browser.new_page()
```

### With Proxy + Auto Geo/Timezone + Humanized Input

```python
with Camoucat(
    proxy={"server": "http://proxy:8080", "username": "user", "password": "pass"},
    geoip=True,        # derive lat/long/timezone/locale from the proxy's exit IP
    humanize=True,     # myuri in the launcher process, on every channel
    block_webrtc=True, # or leave it on and let webrtc-ip-spoofing use the proxy IP
) as browser:
    page = browser.new_page()
```

### Useful launch options (from `camoucore/python/camoucat/src/utils.py`)

`os`, `cpu`, `block_images`, `block_webrtc`, `block_webgl`, `disable_coop`, `webgl_config`, `geoip` / `geoip_db`, `humanize` (`True`, or a dict of `myuri(...)` / `raw()` per channel plus `seed` and `settings`), `locale`, `addons` / `exclude_addons` / `allow_addon_new_tab`, `fonts` / `custom_fonts_only`, `screen`, `window`, `fingerprint` / `fingerprint_preset`, `ff_version`, `headless` (also the deprecated `"virtual"` and `"virtual-gpu"`), `gpu`, `main_world_eval`, `enable_cache`, `virtual_display`, `pin_cpu_cores` (on by default on Linux and Windows), `canvas_noise`, `camera`, `passthrough`, `telemetry` (on by default), `executable_path` / `browser` (mutually exclusive), `firefox_user_prefs`, `proxy`, `proxy_dns`, and the Camoucat Pro options `pro_key`, `profile`, `warm_plan`, `managed`, `farm_gpu`, `hardware` (`utils.py:1495-1545`; `telemetry`, `headless="virtual*"` and `gpu` are read before it, `async_api.py:76-112`).

---

## When to Use

### Recommended For

- Firefox-tolerant targets
- High stealth requirements (JS injection fails)
- Fingerprint rotation needs (BrowserForge draws or recorded presets)
- Per-identity isolation at scale (per-context identities + proxy/geo)
- Python and TypeScript/JavaScript projects
- Long-running sessions

### Not Recommended For

- Chrome-only sites (cannot present a Chromium engine or Chrome TLS)
- SpiderMonkey-detecting WAFs
- Workflows that need TLS/JA3 impersonation of a non-Firefox client
- Quick prototyping (heavier setup than a pip-only stealth shim)
- Languages other than Python and TypeScript/JavaScript (use the server mode via `camoucat server`)

---

## Key Files

| File | Purpose |
|------|---------|
| `browser/additions/camoucfg/MaskConfig.hpp` | Central C++ config reader every patch calls into |
| `browser/patches/fingerprint-injection.patch` | C++ hooks for screen values, `devicePixelRatio` and the worker-side navigator getters (window size and position are not hooked) |
| `browser/patches/playwright/1-leak-fixes.patch` | `webdriver=false` (its only change) |
| `browser/patches/playwright/0-playwright.patch` | Juggler/Playwright integration |
| `browser/patches/webgl-spoofing.patch` | WebGL params, extensions, shader precision, UNMASKED_* |
| `browser/patches/webrtc-ip-spoofing.patch` | WebRTC IP replacement in SDP, ICE candidates and `getStats()`, per user context; never a made-up srflx |
| `browser/patches/network-patches.patch` | HTTP User-Agent, Accept-Language and Accept-Encoding override; `network:ipv4Only` |
| `browser/patches/webrtc-socks5-udp.patch`, `zz-http3-socks5-udp.patch` | WebRTC and HTTP/3 UDP through a SOCKS5 proxy's UDP relay |
| `browser/patches/headless-gpu-webrender.patch` | Headless mode on the host's GPU |
| `browser/patches/cpu-vendor-estimates.patch` | Canvas/Opus (and on an architecture mismatch, more) computed as the claimed CPU vendor |
| `browser/patches/zz-stock-cost-parity.patch` | Spoofed getters do stock's work first, so their cost matches stock |
| `browser/patches/audio-context-spoofing.patch` | AudioContext sample rate, output latency, channel count (no render noise) |
| `browser/patches/shadow-root-bypass.patch` | Closed shadow-root piercing for automation |
| `browser/patches/window-setter-seal.patch` | Seals the per-context `window.setXxx()` helpers once init scripts have run |
| `browser/patches/cross-process-storage.patch` | `RoverfoxStorageManager`: per-user-context value store and cache |
| `browser/additions/browser/modules/CamoucatWindow.sys.mjs` | Window sizing, positioning and startup work (replaces `browser-init.patch`) |
| `camoucore/python/core/src/launcher/humanize.py`, `_humanize_playwright.py` | Humanized input: per-channel `myuri()` / `raw()` run by the launcher |
| `camoucore/python/core/src/telemetry.py`, `antibot-rules.json` | Default-on anti-bot outcome counts and the provider rules they use |
| `browser/additions/juggler/input/MouseDispatch.js` | The one chokepoint every synthesized input event goes through (rule `input-through-one-chokepoint`, `ci/tribal-rules.yml:743`) |
| `browser/additions/juggler/` | Full patched Juggler automation protocol (loaded from `resource://gre/modules/juggler/`) |
| `camoucore/python/camoucat/src/fingerprints.py`, `camoucore/python/core/src/browserforge_model.py` | BrowserForge integration, preset routing, per-context init script |
| `camoucore/python/camoucat/src/coherence.py` | Whole-identity coherence rules |
| `camoucore/python/camoucat/src/fingerprint-presets-v150.json` | 239 recorded fingerprint presets; `fingerprint-presets.json` holds 88 older ones |
| `camoucore/python/camoucat/src/async_api.py` / `sync_api.py` | Per-context identity (`NewContext`) and init-script helpers |
| `camoucore/python/camoucat/src/utils.py`, `host_rendering.py` | Launch options; `plan_rendering` (own GPU vs canvas placeholder), WebGPU prefs |
| `browser/settings/properties.json` | Every declared config key and its type (79 live, plus 65 marked `removed` kept for older libraries) |
| `ci/tribal-rules.yml` | Settled design decisions with their evidence (e.g. no canvas or audio noise, CPU-vendor arithmetic, cross-OS canvas placeholder, no glyph-spacing noise, Juggler not a chrome package, HTTP/3 only inside the SOCKS5 relay, release train) |
| `docs/HOST-PARITY.md` | What a Windows identity on a Linux host still leaked and how each was closed |
| `docs/proxy-dns.md` | DNS, HTTP/3 and UDP behavior per kind of proxy |
| `packages/` | The `camoucat` release wrappers and the old-name `camoufox` packages |
| `camoucore/typescript/` | TypeScript/JavaScript launcher |
| `browser/upstream.sh` | Pins the upstream Firefox base version (currently 159.0) |

---

## Comparison

| Feature | Camoufox | XDriver | Patchright | puppeteer-stealth |
|---------|:--------:|:-------:|:----------:|:-----------------:|
| Spoofing Level | C++ | CDP | Driver source patch (TypeScript) | JavaScript |
| Browser | Firefox | Chromium | Chromium | Chromium |
| Fingerprint Rotation | ✅ BrowserForge draws (+ recorded presets) | ❌ None | ❌ None in driver source | Partial |
| Automation Isolation | ✅ Isolated Juggler scope (opt-in `mw:`) | ✅ `Runtime.enable` patch in bundle, env-var gated | ✅ `Runtime.enable` sends removed in driver patch | ❌ Partial |
| TLS impersonation | ❌ (real Firefox TLS) | ❌ | ❌ | ❌ |

---

## Conclusion

Camoufox, renamed Camoucat in December 2026, is one of two tools of the ten that fork Firefox rather than Chromium (the other is invisible_playwright). Fingerprint values are substituted in C++ getters, so the substitution is not observable through JS property-descriptor or prototype inspection. Verified at the 2026-12-27 snapshot (`6950448`, launcher `9e0589e`): Firefox 159.0 base, 89 patches in `browser/patches/` plus 2 Playwright/Juggler patches, BrowserForge-drawn identities with a coherence check, recorded-fingerprint presets, per-context identities with proxy-derived timezone, locale, geolocation and WebRTC IP, CPU-vendor arithmetic, headless mode on the host's GPU, HTTP/3 and WebRTC UDP through a SOCKS5 relay, and humanized input in the launcher (`myuri`). Canvas, audio and text are left as stock renders them for the claimed hardware; for an identity on another OS or GPU the launchers switch canvas and WebGL readback to Firefox's resistFingerprinting placeholder. The launcher sends anti-bot outcome counts to the project unless telemetry is turned off.

**Applicability constraint:** the engine is Firefox. Targets that treat Firefox differently from Chrome, or that probe SpiderMonkey engine behaviour (a residual signal the project documents), will identify the browser family regardless of fingerprint configuration.

**Limitation:** It is Firefox — small real-world share, and its genuine (unmodifiable) TLS fingerprint means you cannot masquerade as Chrome at the network layer.

---

*Analysis conducted for educational purposes. Facts verified against the cloned source trees and GitHub/PyPI release metadata as of 2026-12-27. Use responsibly.*
