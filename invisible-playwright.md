# invisible_playwright - Technical Analysis

> **Tool Type:** Custom Firefox Build (Anti-Detect Browser) driven through a vendored, modified copy of Playwright's Python client
> **Repository:** [github.com/oss-invisible/playwright](https://github.com/oss-invisible/playwright) (wrapper) · [oss-invisible/core](https://github.com/oss-invisible/core) (config, download, Juggler client) · [oss-invisible/firefox_antidetect_patch](https://github.com/oss-invisible/firefox_antidetect_patch) (the engine). All three were under `feder-cr` until wrapper 0.51.1 (2026-11-13; `CHANGELOG.md:979`, which says the old addresses redirect); the package URLs name the new organisation (wrapper `pyproject.toml:179-184`, core `pyproject.toml:84-87`). The sandbox clones were refreshed through the old `feder-cr` addresses.
> **Approach:** Firefox patched in C++ and rebuilt; fingerprint produced by the engine rather than injected into the page. Since wrapper `0.7.3` the Python client is a **modified, vendored copy of Playwright** (`invisible_playwright._pw`); since `0.8.0` there is no Node driver: a Python server in `_juggler/` answers the client and drives the browser over Juggler. Since `0.48.0` the same server can also be served on a WebSocket to stock Playwright clients (`launch_server()`). See [The client](#the-client-vendored-playwright-and-an-in-process-juggler-server).
> **Verified in source (Tier A):** the engine repository holds a **patch series**, not a Firefox tree. Its history was rewritten on 2026-10-27 (`eefcdbb`, "The 157 engine as a patch series, one folder per feature"); the full-tree branches that shipped before (`stealth/150`, `stealth/151`; sealed commit `a3819a7` for `firefox-41`) no longer exist upstream. The series now has 89 feature folders under `automation/`, `fingerprint/`, `network/`, `platform/` and `stillborn/`, 86 with a `hooks.patch` against Mozilla's files, 1,261 added files under `*/src/`, plus `SERIES`, `UPSTREAM.json` and `tools/engine.py` (`git ls-files` at `271699f`). **One directory of the engine, `gfx/idwr`, is no longer in it**: its files are in a private repository (see [Are the patches public?](#are-the-patches-public)). Core 79.93.0 seals tag `firefox-79`, Firefox **159.0** (`seal.json`: `series_commit` `87ee8b5`, `source_commit` `8a31345`; the series' own `UPSTREAM.json` names `FIREFOX_159_0_RELEASE`). The series was read from a depth-1 clone of `main` at `271699f` (2026-12-27), two days after the `firefox-79` release; the exact release commit is not in that clone, so an engine statement below describes `main` and may differ from the shipped binary in detail. Series paths are relative to its root and are **Tier A** for what the files say, but no tree was rebuilt from them. Commit messages are cited as **Tier B**. Statements citing `a3819a7`, `fec80c8`, `d5457fa` or the `stealth-*/v150.0.1` tags describe the pre-rewrite engine.
> **Anti-bot service claims:** none as pass rates. The README shows a "5/5 detection suites passed" image without naming the suites in text (`README.md:24`) — **Tier B** — and names reCAPTCHA, hCaptcha and Cloudflare Turnstile as the scorers of the "two questions" it says it answers (`README.md:28`); it links per-vendor explainer articles. Commercial-service coverage is **Tier D**.
> **Maintenance:** wrapper `79.67.0` (2026-12-25), pinning `invisible-core` `79.93.0` (2026-12-25); engine release `firefox-79` (2026-12-25, still Firefox 159.0). The wrapper's `main` already carries version `79.70.0` (changelog dated 2026-12-26), 185 commits past the `v79.67.0` tag; no tag, GitHub release or PyPI upload of it existed on 2026-12-27. The core's `main` is 132 commits past `v79.93.0`. Twelve engine releases since the previous pass (`firefox-68` 2026-11-21 … `firefox-79`). **Version numbers changed scheme** with 77.65.0 (2026-12-22), which directly follows 0.64.1: the first number is now the engine's, the second is the package's own and keeps growing (`README.md:73-77`, `CHANGELOG.md:357-360`); a requirement such as `invisible-playwright<1` stays on the old series. **The licence changed** with wrapper 0.63.1 and core 73.87.0 (both 2026-12-10), from `MIT AND Apache-2.0` to **PolyForm Noncommercial 1.0.0** for the projects' own code: see [Licence](#licence). 2,741 stars (2,610 on 2026-11-20), 303 forks, 11 contributors, 4 open issues, last push 2026-12-27 (GitHub API, 2026-12-27). Both READMEs open with a sponsored affiliate link to a residential-proxy provider (wrapper `README.md:19-22`, core `README.md:3-6`); no code references it.
> **Verified:** 2026-12-27 against `invisible_playwright` @ `f1c75b5` (`main`, version 79.70.0, unreleased), `invisible_core` @ `c7db47c` (`main`, 79.93.0), `firefox_antidetect_patch` @ `271699f` (`main`, depth-1 clone). Previous pass 2026-11-20: `d1bfea3` (0.57.1), `191f0fa` (v67.79.0), `9110d5d` (tag `firefox-67`). The clones are shallow and nothing on this page infers deleted history from them.

> [!IMPORTANT]
> **The shipped browser contacts GitHub once on every launch, and since engine `firefox-64`
> it cannot be turned off.** The engine reads no pref for it; the opt-out this page used to
> document no longer exists. The wrapper README describes the request and says it "is not
> optional". Details in [Launch telemetry](#launch-telemetry).

> [!IMPORTANT]
> **The wrapper and the core are no longer MIT.** Since 2026-12-10 their own code is under
> the PolyForm Noncommercial License 1.0.0, with a conditional permission for commercial use.
> Details in [Licence](#licence).

---

## Table of Contents

- [Licence](#licence)
- [Are the patches public?](#are-the-patches-public)
- [Launch telemetry](#launch-telemetry)
- [What the patches actually change](#what-the-patches-actually-change)
- [The client: vendored Playwright and an in-process Juggler server](#the-client-vendored-playwright-and-an-in-process-juggler-server)
- [Supply chain](#supply-chain)
- [Other network activity](#other-network-activity)
- [Code quality](#code-quality)
- [Claims versus source](#claims-versus-source)
- [Comparison](#comparison)
- [Applicability](#applicability)

---

## Licence

| Part | Licence | Source |
|---|---|---|
| Wrapper, own code | **PolyForm Noncommercial 1.0.0** with an additional permission, since 0.63.1 (2026-12-10) | `pyproject.toml:27` (`LicenseRef-PolyForm-Noncommercial-1.0.0 AND Apache-2.0`), `LICENSE`, `README.md:376`, `CHANGELOG.md:661-662` |
| Core, own code | the same, since 73.87.0 (2026-12-10) | core `pyproject.toml:17-22`, `LICENSE` |
| Vendored Playwright client (`_pw/`); the core's `injected.js` and `keylayout.py` | Apache-2.0 | `THIRD_PARTY_FORK.md:3-15`, core `THIRD_PARTY.md` |
| Engine binary and patches | MPL-2.0, per the wrapper README | `README.md:376` |
| Firefox branding archives in the core wheel | MPL-2.0; the `official` set's `LICENSE` withholds Mozilla trademark rights | `src/invisible_core/branding/{official,unofficial}/LICENSE`; not named in the licence field or in `THIRD_PARTY.md` |

Noncommercial use is free. For a commercial use the "Additional permission: commercial use"
section of `LICENSE` asks for a message to the contact address in `SECURITY.md`: if no terms
are asked for within 30 days, that message is a free licence for the use it describes;
otherwise terms are agreed case by case. The licensor can stop granting this for new messages. Releases up to wrapper 0.62.0 and core 72.86.0
declared `MIT AND Apache-2.0`. This is a summary of the text, not legal advice (**A** for the
declarations).

---

## Are the patches public?

**Mostly. The engine repository is a per-feature patch series against a Mozilla release tag,
readable since 2026-10-27, but one directory that is compiled into the browser is now kept in
a private repository.** The series replaced a full Firefox fork whose history no longer exists
upstream.

| Check | Result |
|---|---|
| Engine source public | **Yes, except `gfx/idwr`** (next row). Layout at `271699f`: 89 folders (13 `automation/`, 48 `fingerprint/`, 6 `network/`, 18 `platform/`, 4 `stillborn/`); 1,261 files under `src/` (476 of them with `test` in the path) (**A**, `git ls-files`) |
| Closed directory | `fingerprint/fonts/idwr/CLOSED.json` pins `gfx/idwr` to a commit and a tree hash in `oss-invisible/DWriteCore`, which the project's own documentation describes as private (`docs/STRUCTURE.md:10`, `AGENTS.md:9`). At `firefox-67` the same directory was public (83 files under `fingerprint/fonts/idwr/src/`). It is a C port of DirectWrite and of the math functions of Windows' `ucrtbase.dll`, built into libxul; the folder's description says the browser uses the math outside Windows and that the text rasterizer has no caller outside its own test (`fingerprint/fonts/idwr/FEATURE.md:13-29`) (**A** for the pin and the description; the closed files were not seen). Whether the `firefox-79` binary was already built from the closed copy was not established (**D**); a CI list in the series mentions closed directories with the date 2026-12-11 |
| Base | Mozilla's tag `FIREFOX_159_0_RELEASE` of `mozilla-firefox/firefox` (`UPSTREAM.json:2-3`, **A**); 89 folders listed in `SERIES`. First exported against `FIREFOX_157_0_1_RELEASE` (`eefcdbb`), moved to 159.0 in `255271b52d` (2026-10-30) (**B**) |
| Series reproduces the shipped tree | Claimed, not checked. `UPSTREAM.json:4-7` records `source_branch` `port/159-phase4`, `exported_from` `dc8eb7d`, `exported_tree` `2b765a4` and, without the closed directory, `exported_tree_open` `615eb91`. The project's rule is that `tools/engine.py verify` must say "identical"; without the private files it prints `gfx/idwr not verified: no closed source given` (`docs/decisions/series-01-export-is-the-only-writer.md`, `AGENTS.md:9-11`). The seal's `source_commit` `8a31345` is not in the clone (**B**) |
| Mozilla's files vs the project's own | Logic lives in `Stealth*` files; Mozilla files keep short hooks marked `STEALTH-HOOK(<folder>)`, listed in the folder's `HOOKS.json` (**A**) |
| Relationship to `mozilla-firefox/firefox` | GitHub marked the repository as a fork of `mozilla-firefox/firefox`, while the rewritten history contains no Mozilla commit: `eefcdbb` has no parents (both API, 2026-11-20; not re-checked) |
| Built binaries published | Windows x86_64 `.zip` and Linux x86_64 `.tar.gz` (`seal.json`). Linux arm64 ended with `firefox-55` (wrapper `CHANGELOG.md:1323-1324`, `README.md:69`); macOS ended 2026-08-26. The publish workflow writes and uploads `checksums.txt` (`sha256sum firefox-*-stealth-*`, `platform/ci/src/.github/workflows/publish.yml:176-181`, `:249`); from `firefox-70` releases also carry crash-symbol archives, which that file does not list (`:182-184`, `:253-254`) |
| Build infrastructure | Builds run in the project's CI on GitHub-hosted runners or a managed runner per platform (`docs/decisions/ci-10-…md:3`); the Latitude.sh build node described on 2026-11-20 no longer exists according to entries dated 2026-12-11 in `platform/ci/src/scripts/ci/retired-cases.json` (**B**) |

### Caveats

**1. An outside rebuild is not complete.** Anyone can apply the series to Mozilla's tag and
compare the result with `exported_tree_open`, but that leaves out `gfx/idwr`, and
`gfx/moz.build` adds that directory to the build (`fingerprint/fonts/idwr/hooks.patch:9`).
The folder's own description says libxul does not link without it (`FEATURE.md:42`), so a
build from public files alone needs that hook, and the calls that depend on it, removed.

**2. The binary's source is named by a commit outside the series.** The seal pins both a
`series_commit` (`87ee8b5`) and a `source_commit` (`8a31345`), and `UPSTREAM.json` on `main`
names a later export (`dc8eb7d`). An auditor has to trust the project's `verify` step to tie
the series to the shipped build.

**3. The folder descriptions are now filled in.** The "TODO: one paragraph" placeholders and
the stale `usage_ping` entries noted on 2026-11-20 are gone from every `FEATURE.md`. One found
out of step with the code: `network/proxy-udp/FEATURE.md:12-14` still describes the
`udp: coherent` field that the `road` record replaced.

**4. Earlier caveats, now historical.** Up to `firefox-43` the shipping work lived on
`stealth/151` of a full Firefox fork and `main` carried none of it. The only diffable pair was
`stealth-base/v150.0.1` → `stealth-head/v150.0.1`, **104 files, +14,279 / −59** (re-derived
2026-10-13). These figures describe Firefox 150/151-era engines and are not a size measure of
the current series.

**Net:** *auditable per feature, with two gaps: the series-to-binary link is a claim, and one
compiled directory is closed.* [Camoufox](./camoufox.md) and [Clearcote](./clearcote.md) also
publish patch files; [CloakBrowser](./cloakbrowser.md) publishes no engine source.

---

## Launch telemetry

**The patched browser issues one HTTPS GET to GitHub every time it starts, and since
engine `firefox-64` (core 64.69.0, 2026-11-14) nothing in the browser, the core or the
wrapper turns it off.**

### Current state (series at `271699f`, core 79.93.0, wrapper 79.67.0 / `main`)

| Property | Finding | Tier |
|---|---|:--:|
| **Where the code is** | `platform/launch-counter/`: the module `src/browser/components/StealthLaunchCounter.sys.mjs` (31 lines) and a manifest that registers `StealthLaunchCounter.fire` in Firefox's `browser-before-ui-startup` category (`StealthLaunchCounter.manifest`). The only hooks in Mozilla's files are the build registration (`hooks.patch:9`) and a test entry (`:22`); at `firefox-67` the call was a line in `BrowserGlue.sys.mjs`, which is now "as in the tag" (`FEATURE.md:31`) | A |
| **No pref, no opt-out** | The module reads no pref. Its header: "It is MANDATORY: no preference gates it and no preference moves it. The address is the constant below, the same in every binary" (`StealthLaunchCounter.sys.mjs:14-15`); the URL is a `const` (`:18-19`). The only file in the series that names `usage_ping` is the engine's own test, which sets `usage_ping.enabled = false` and `usage_ping.url` to another address and asserts one request still goes to the fixed address (`src/browser/components/tests/unit/test_stealth_launch_counter.js:62-78`), and that the module reads no preference at all (`:89-95`). No file under the wrapper's or the core's `src/` names `usage_ping`. The project records it as a decision: "it cannot be turned off or moved" (wrapper `tests/gates/proxy_requests_beyond_stock.json:103`) | A |
| **What is transmitted** | `fetch("https://github.com/oss-invisible/firefox_antidetect_patch/releases/download/usage-counter/launch.txt", { method: "GET", credentials: "omit", cache: "no-store" })`, rejection and exceptions swallowed (`StealthLaunchCounter.sys.mjs:18-30`): no payload, no query string, no cookies, a standard Firefox User-Agent. The engine test checks GET, `SEC_COOKIES_OMIT` and `FETCH_CACHE_MODE_NO_STORE` (`test_stealth_launch_counter.js:44-60`). GitHub's `download_count` of that asset is the counter, shown as the launches badge (`README.md:11`) | A |
| **When** | Once per browser process, at the end of `BrowserGlue._beforeUIStartup` (`final-ui-startup`), "before any tab is created" (`StealthLaunchCounter.sys.mjs:5-8`, `FEATURE.md:9-12`) | A |
| **Does it respect the proxy?** | **By the source, yes when the browser is driven by the package; not run.** When Firefox starts with `-juggler-pipe`, Juggler registers a proxy channel filter at `command-line-startup` (`automation/juggler/src/juggler/components/Juggler.js:92-109`), before `final-ui-startup`. Every channel that asks the proxy service (http/https included) is stored unanswered until `Browser.setBrowserProxy` or `Browser.setNoBrowserProxy` arrives (`network/doh/src/juggler/EarlyProxyHold.js:31-50`, `:78-85`; `NetworkObserver.js:1180-1203`); there is no release on a timer (`EarlyProxyHold.js:57-59`). The core sends one of the two as its first command and closes the browser if it is refused (`invisible_core/juggler/connection.py:1618`, `:1775-1792`). A held channel is then answered with the context proxy, or, for a request with no context such as this one, the browser proxy (`TargetRegistry.js:890-919`; `NetworkObserver.js:1253-1291`). So the counter leaves through the session proxy when there is one, and directly when there is none; the wrapper README says the same (`README.md:236`), and its proxy test list declares the resulting `CONNECT` (`proxy_requests_beyond_stock.json:99-105`). A binary started without `-juggler-pipe` (by hand, or by another driver) has no hold, and the request goes out on the host's configuration | A (source), D (run) |
| **Disclosed** | **Yes**: wrapper README "Launch counter" section, which says the request "carries no payload, goes through the proxy of the session when there is one, and is not optional" (`README.md:234-236`); engine tree README "Anonymous launch counter" section: "It is not optional: the request is made at every start, to this address, and nothing in the package or in a setting skips it or moves it" (`platform/repo/src/STEALTH_README.md:51-78`). The earlier README sentence that the package refuses the two old prefs is gone; a caller's `usage_ping` prefs pass through as ordinary prefs the engine does not read | A |

### History

| When | State |
|---|---|
| 2026-05-23 (`2850813ea8`) to `d5457fa` (2026-08-14) | Compiled literal, `https://github.com/feder-cr/invisible_firefox/releases/download/usage-counter/launch.txt` (`BrowserGlue.sys.mjs:404`), gated by `invisible_firefox.usage_ping.enabled` (default `true`) |
| wrapper 0.12.2 / core 27.18.0 (2026-09-05) → `a3819a7` | Address read from `invisible_firefox.usage_ping.url`, which the core declared for every session (`prefs.py:361-362` at `415bbd8`); engine default on `firefox_antidetect_patch`, literal fallback on `invisible_playwright`. Opt-out: `extra_prefs={"invisible_firefox.usage_ping.enabled": False}` |
| wrapper 0.51.0 (2026-11-12) | The wrapper refuses the two prefs in `extra_prefs` (`CHANGELOG.md:1023-1025`) |
| core 64.69.0 / engine `firefox-64` (2026-11-14) → now | The engine reads no pref; the core declares none; the wrapper neither refuses nor forwards. Between `firefox-67` and `271699f` the call moved from a line in `BrowserGlue.sys.mjs` to a category entry, with the same request |

The current code (`platform/launch-counter/src/browser/components/StealthLaunchCounter.sys.mjs:18-31`):

```javascript
const USAGE_PING_URL =
  "https://github.com/oss-invisible/firefox_antidetect_patch/releases/download/usage-counter/launch.txt";

export const StealthLaunchCounter = {
  fire() {
    try {
      fetch(USAGE_PING_URL, {
        method: "GET",
        credentials: "omit",
        cache: "no-store",
      }).catch(() => {});
    } catch (e) {}
  },
};
```

The `a3819a7` code, for comparison (pre-rewrite engine):

```javascript
// browser/components/BrowserGlue.sys.mjs:387-423  (stealth/151 @ a3819a7; comments abridged)
try {
  if (Services.prefs.getBoolPref("invisible_firefox.usage_ping.enabled", true)) {
    const usagePingUrl = Services.prefs.getStringPref(
      "invisible_firefox.usage_ping.url",
      "https://github.com/feder-cr/invisible_playwright/releases/download/usage-counter/launch.txt");
    fetch(usagePingUrl, { method: "GET", credentials: "omit", cache: "no-store" })
      .catch(() => {});
  }
} catch (e) {}
```

It ran from `_beforeUIStartup` (`:386`), called from the `final-ui-startup` case
(`:194-195`); the pref default was `firefox.js:3683`. The engine README of that revision
documented it as an "Anonymous launch counter" (`README.md:52-88` at `a3819a7`).

**What the ping is and is not.** It is a counter, not a profile: no identifier, no
payload, no cookies. What changed is control: it was disclosed but opt-out until engine
`firefox-63`, and it is now disclosed and mandatory. In a session the package drives, the
source routes it through the session proxy; that was read, not run.

---

## What the patches actually change

### The current series, by folder

Folder and file counts from `git ls-files` at `271699f` (**A**). Where a series file is cited
below it was read (**A**); otherwise behaviour is from commit messages and the wrapper
changelog (**B**).

| Area | Folders | Files | Layer |
|------|--------:|------:|-------|
| `automation/` (Juggler and its pipe, input, navigation, network interception, downloads, file chooser, hybrid X-rays, window size) | 13 | 369 (259 in `automation/juggler`) | automation protocol — Playwright's Firefox transport |
| `fingerprint/` (fonts, screen and window, locale and time, canvas, WebGL, WebGPU, JS surface, media, audio, hardware, geolocation, input, WebRTC network) | 48 | 842 (221 in `fingerprint/fonts`, 145 of them under `fonts/bundle/src/browser/fonts/`) | 1–2 — JS engine, navigator, graphics, fonts, audio |
| `network/` (`doh`, `route`, `proxy`, `proxy-udp`, `file-drive-url`, `ipv6-literal`) | 6 | 150 | 4 — DNS, proxy, WebRTC UDP |
| `platform/` (prefs, CI, release, launch counter, hidden desktop, build config and tools, declared Windows version, backports) | 18 | 334 | build, defaults, telemetry |
| `stillborn/` (`api-keys`, `security-state`, `telemetry`, `updater`) | 4 | 43 | Mozilla services kept from acting or redirected |

What matters to the claims on this page (**B** unless a series, core or wrapper file is cited):

- **Noise is now in WebGL drawing only.** The 2D canvas has read back as drawn since
  `firefox-52` (`CHANGELOG.md:1444-1447`; README: "Canvas readback changes no byte",
  `README.md:351`); no `hooks.patch` touches `CanvasRenderingContext2D.cpp` (**A**). In
  79.67.0 the WebGL noise moved from readback into the shaders: ANGLE's translator reads each
  smooth varying a fraction of a pixel away, by an offset that depends on the position and the
  seed (`fingerprint/webgl/interpolator-noise/FEATURE.md`; pref
  `zoom.stealth.webgl.interpolator_noise`, `StealthPrefList.yaml:399-406`, **A**). In the same
  release WebGPU noise and audio noise were removed; an offline audio render "now reads the
  same under every seed" (`CHANGELOG.md:98-100`, `:197-198`).
- **WebRTC UDP uses the proxy only when measured whole.** The core measures, through a SOCKS5
  proxy's relay, whether its UDP leaves from the TCP exit for every address family; only the
  verdict `coherent` becomes `udp: whole` in the `road` record it sends with the proxy command,
  anything else is `none` (`invisible_core/_udp_exit.py:7-24`, **A**). With `none` UDP "goes
  nowhere, never direct", and HTTP/3 is not used (`network/proxy-udp/FEATURE.md:9-17`). The
  interface list WebRTC gathers on is declared by the core and never read from the host, and
  its IPv6 host address is the one measured at the exit
  (`fingerprint/webrtc/declared-network/FEATURE.md`).
- **DNS goes over DoH through the proxy, and some proxies also get the name.** Lookups of a
  context with a proxy are forced to DoH with no fallback to the system resolver, and the DoH
  request leaves by that context's proxy (`network/doh/FEATURE.md`; `invisible_core/_proxy.py:472-478`).
  The provider is `https://mozilla.cloudflare-dns.com/dns-query`, bootstrap address
  `162.159.61.4` (`invisible_core/prefs/network.py:66-68`, **A**). Since 77.65.0 the proxy
  receives the resolved address only if it was measured to accept addresses; a proxy that takes
  only names, or was not measured, receives the site's name (`CHANGELOG.md:409-419`), and since
  79.67.0 the name is also sent when the DoH server does not answer on a road that sends names
  (`CHANGELOG.md:136-137`; `network/route/FEATURE.md`). SOCKS4 never receives a name. In those cases the
  proxy operator's resolver takes part, as with a stock Firefox. No ECH is sent behind a proxy
  (`CHANGELOG.md:128`). `network.proxy.allow_bypass` and `network.proxy.failover_direct` are
  `false` (`_proxy.py:470`, `prefs/network.py:59`, **A**), and the engine no longer reads the
  host's system proxy settings (`network/proxy/FEATURE.md`).
- **Per-context egress.** From `firefox-64` a request a page causes leaves in the context of
  that page, by that context's proxy and resolver — TURN names, OCSP, Safe Browsing completions
  (`CHANGELOG.md:950-953`); e2e tests exist, not run here. The exit is measured again at most
  every 120 s when a context or page is opened; the time zone and position follow a changed
  exit, the language does not (`_juggler/exit_follow.py:45`, `CHANGELOG.md:385-389`).
- **Security state placed by the core.** Since 0.58.0 every profile starts with Mozilla's
  intermediate certificates, OneCRL and CRLite filters: the core downloads them, runs the engine
  once in a generate mode, and copies the result into each profile
  (`stillborn/security-state/FEATURE.md`; `invisible_core/_security_state.py:22-53`, **A**). The
  browser itself does not sync them while the placed copy is under seven days old; behind a
  proxy the copy is dated at each launch, so the browser does not sync them through the proxy
  (`_security_state.py:771-779`). This replaced the `stillborn/intermediates` list of
  `firefox-67`; see [Other network activity](#other-network-activity).
- **Updater: the check goes out, nothing follows.** The update check to `aus5.mozilla.org` goes
  out as official Firefox sends it (`stillborn/updater/FEATURE.md:19-20`).
  `StealthUpdate.sys.mjs` then reports no update whatever the answer, refuses every download and
  refuses the Windows background-update task (`:29-36`, `:49-51`, `:62-64`); the build uses the
  release update channel (`platform/build-config/src/.mozconfig:39`) (**A**). The core also sets
  `app.update.auto` to false (`invisible_core/prefs/product.py:49`).
- **Identity.** Every identity reports Firefox 159 for Windows; a GPU persona stands for one
  real Windows 11 GPU (`CHANGELOG.md:1339-1341`). Since 77.65.0 the declared Windows version
  comes from the seed (`CHANGELOG.md:400-402`), and a listed set of values (time zone,
  languages, position, processors, GPU and others) can be changed in a running session through
  the profile's persona file (`CHANGELOG.md:366-373`). `INVPW_TRUE_HEADLESS` was retired in
  0.62.0: `headless=True` is a real window on a hidden display (`CHANGELOG.md:692-695`).
  79.67.0 adds bundled H.264/AAC decoding on Linux and answers the PlayReady key-system names as
  Firefox on Windows does (`CHANGELOG.md:114-116`).

### Pre-rewrite engine, read at the code level (`stealth/150` tag pair and `a3819a7`)

The rest of this section is the 2026-10-13 reading of engines up to `firefox-41`, kept for
the history. It was not re-derived against the series; where the series supersedes a point,
the point says so.

Areas touched by the 104-file `stealth-base → stealth-head` diff (Firefox 150.0.1):

| Area | Files | Layer |
|------|------:|-------|
| `juggler/**` (screencast, content, protocol, pipe, components) | 41 | automation protocol |
| `netwerk/**` (socket, http, base) | 9 | 4 — network |
| `gfx/thebes` | 6 | 2 — fonts, graphics |
| `dom/media/webrtc/transport` (incl. `nICEr/src/ice`) | 7 | 4 — WebRTC IP |
| `dom/base` | 5 | 2 — navigator surfaces |
| `dom/media/webaudio` | 4 | 2 — audio fingerprint |
| `js/src/vm`, `js/src/debugger` | 4 | 1 — JS engine / debugger tells |
| `dom/media/webspeech/synth` | 2 | 2 — speech voices |
| `modules/libpref/init` | 2 | defaults (includes the usage-ping pref) |

**1. A C++ fingerprint surface driven by static prefs.** At `stealth-head/v150.0.1`,
`StaticPrefList.yaml` added 24 `zoom.stealth.*` entries (44 at `fec80c8`, 46 at
`a3819a7`), read inside the engine — the same seeded-config pattern as Camoufox's
`MaskConfig`. In the series those prefs moved to their own file,
`platform/prefs/src/modules/libpref/init/StealthPrefList.yaml` (with `StealthPrefs.js`).
At `271699f` that file has 56 entries, **50** of them `zoom.stealth.*` (677 lines; 50 at
`firefox-67`); a few more names are read at runtime without a static declaration (e.g.
`zoom.stealth.securitystate.generated_at`, `stillborn/security-state/FEATURE.md:24`;
`zoom.stealth.apikey.*`, `stillborn/api-keys`) (**A**). The core names 64 distinct
`zoom.stealth.*` strings (67 at `191f0fa`, same count; a different measure).

**2. Canvas noise written against specific detector internals.** At `a3819a7`
`CanvasRenderingContext2D.cpp:2264-2338` applied ±1 on one channel for ~12.5% of pixels
before `toDataURL`/`getImageData`, skipping canvases below 64×64, the alpha channel and
zero-valued channels — the last explicitly to survive CreepJS's `clearRect` trap — with a
comment naming FP Pro's `tampering_ml` threshold; comments at `:2389-2407` said the actual
`tampering_ml` driver was `OfflineAudioContext` noise. **Superseded for 2D canvas** since
`firefox-52` (above).

**3. SOCKS5 UDP ASSOCIATE in the network stack.** At `a3819a7` `nsSOCKSUDPIOLayer.cpp`
(+423 lines) was present but hooked in only when `network.proxy.socks_remote_udp` was true
(`netwerk/base/nsUDPSocket.cpp:614-624`), which the core did not set
(`_proxy.py:278-290` at `415bbd8`, `UDP_GOES_THROUGH_SOCKS = False`); behind a proxy the
engine synthesised a server-reflexive candidate from the exit IP. **Superseded** since
`firefox-63` (above); `UDP_GOES_THROUGH_SOCKS` and the exit-capability probe
(`_capability.py`) are gone from the core.

Fonts at `a3819a7` came from a bundled set (`browser/fonts/`, 128 files) with a generated
metrics manifest (`gfx/thebes/StealthBundleFontList.cpp`); the series keeps a bundle under
`fingerprint/fonts/bundle/` (145 files under `src/browser/fonts/`), and pages see that list
and nothing of the host's (`fingerprint/fonts/font-list/FEATURE.md`).

> [!NOTE]
> **The Juggler files are the part of the engine a Playwright-style client needs.**
> Playwright drives Firefox over Juggler, which is not part of upstream Firefox. In the
> series it is `automation/juggler` (259 files). That is separate from the *client*, which
> is no longer a stock `playwright` package: see
> [The client](#the-client-vendored-playwright-and-an-in-process-juggler-server).

**Architecture:** the same seeded-config-in-C++ pattern as Camoufox. The claim "the
fingerprint is produced by the engine instead of injected into the page" is consistent
with the pre-rewrite code and with the series layout; the client additionally runs a
page-side script (`invisible_core/juggler/injected.js`) in Firefox's utility world for
selectors and actionability, and plans pointer motion in Python (see below).

---

## The client: vendored Playwright and an in-process Juggler server

The first revision of this page described the client as an unmodified `playwright`
package. That was accurate at wrapper `0.7.0` and has not been since `0.7.3`.

| Property | Finding | Tier |
|---|---|:--:|
| Dependencies | `invisible_core==79.93.0`, `psutil>=5.9`, `pyee>=13,<14`, `greenlet>=3.1.1,<4.0.0`. **`playwright` is not a runtime dependency** (`pyproject.toml:43-114`; the comment at `:70-75` says reintroducing it would not visibly break anything); it appears only in the `dev` extra, pinned `playwright==1.61.0` (`:120`). A `remote` extra adds `websockets>=13` for `launch_server()` (`:117`) | **A** |
| What is vendored | Playwright's Python client 1.61.0 as `invisible_playwright._pw` (68 files), Apache-2.0 (`_pw/LICENSE`; `THIRD_PARTY_FORK.md:15`, `_pw/README.md:3`, `_pw/_repo_version.py`). Imports are rewritten to the `invisible_playwright._pw` namespace (`_pw/README.md:12-16`) | **A** |
| What was changed in it | `MODIFIED by invisible_playwright` markers in 13 files: `_impl/_playwright.py:44` (chromium and webkit refused), `_impl/_browser.py:80`, `:127`, `:240` and `_impl/_browser_context.py:94`, `:157`, `:399`, `_impl/_page.py:157` (page numbering, events), `_impl/_connection.py:155`, `:161`, `:226`, `:630` (a warning when a script subscribes to an event the package never sends; a backport of playwright-python#3147), `_impl/_helper.py:95`, `_impl/_sync_base.py:45`, `_impl/_disposable.py:21` (wait fixes, two of them taken from playwright-python 1.64/1.65), `_impl/_assertions.py:30`, `:110`, `{sync,async}_api/_context_manager.py` (`:60`, `:32`; the in-process transport) and `{sync,async}_api/_generated.py` (chromium/webkit accessors raise). `_pw/README.md:22-33` lists the modified files and says "Everything else is upstream, byte for byte"; the list leaves out `_assertions.py` and `_helper.py` and names `_impl/_frame.py`, which carries no marker, and the statement was not checked against upstream 1.61.0 (**D**) | **A** |
| Node driver | **Removed** in `0.8.0` (2026-08-30; `CHANGELOG.md:3484-3493`; `THIRD_PARTY_FORK.md:21` dates it 2026-08-28). A first install downloads the browser only | **A** |
| What replaces it | The wrapper's `_juggler/` answers the Playwright protocol: `server.py` (9,361 lines, was 6,426), `dispatcher.py` (1,372), `remote.py` (1,087), `pointer.py` (977) and 19 smaller modules (16,946 lines in all, was 10,286). The Juggler client lives in the core, `invisible_core.juggler`: `connection.py` (the pipe), `protocol.py` (generated from the shipped `Protocol.js`; **85 commands, 35 events**, `:5`, was 82/35), pointer planner, keyboard tables (`keylayouts_windows.py`, 11,029 generated lines) and `injected.js` (8,157 lines, was 8,121; seven marked changes at `:2761`, `:6525`, `:6710`, `:7250`, `:7277`, `:7455`, `:7733`) | **A** |
| Served mode | `launch_server()` (0.48.0, `CHANGELOG.md:1195-1198`) serves one browser on a WebSocket to any Playwright client; identity, prefs and env stay the server's; "There is no version check, no 428" (`_juggler/remote.py`, module docstring). Default host `127.0.0.1` (`remote.py:93`), and the address carries a random secret path unless the caller sets one (`:327`, `:447`). A caller may bind a wildcard host; only the printed address is rewritten to loopback (`:366-372`) | **A** |
| Out of scope (refused by name) | `APIRequestContext`, tracing and trace artifacts, HAR, CDP sessions and `connectOverCDP`, WebAuthn, PDF, clock, the recorder, video overlays (`_juggler/perimeter.py`). `set_offline` and downloads work since 0.44.0 (`CHANGELOG.md:1403-1408`); `expose_function`/`expose_binding` since 0.52.1 (`:934`). README: "tracing, HAR, CDP, the API request context" (`README.md:83`). On `main` (79.70.0) `record_video_dir` is also refused; it was accepted before and no video was written (`CHANGELOG.md:12-13`) | **A** |
| Changed Playwright semantics | `bypass_csp=True` no longer switches a page's Content Security Policy off: the policy stays in force and only what the caller's code adds gets through (79.67.0, `CHANGELOG.md:104-105`). A viewport that does not fit the seed's declared screen is refused (`:380-383`), and a context with a route keeps its HTTP cache, which Playwright turns off (0.63.1, `:663-664`) | **B** |
| Pointer motion | `humanize=True` is the default (`launcher.py:98`). The path is drawn by the **server** (`_juggler/pointer.py`) for every client, in-process or served; `_cursor.py` (268 lines) decides who draws. The planner is `invisible_core.juggler._motion`. The browser's own motion fallback was removed in 0.55.0 (`CHANGELOG.md:841`). `show_cursor` draws an overlay in the browser's chrome window, on by default (`launcher.py:185-195`, `invisible_core/prefs/session.py:181`). `prep_recaptcha=True` (opt-in; ignored with `profile_dir`, `launcher.py:256`) seeds cookies from the persona (`persona_cookies`, `invisible_core/_cookies.py:292`, called at `launcher.py:522`) | **A** |
| Version coupling | `_engine.assert_playwright_range()` (`_engine.py:67`) compares the **vendored** client's version with the seal's range (1.55.0 – 1.61.0); `assert_wire_version()` (`:37`) compares the version the running engine reports with the seal | **A** |

The wrapper's README now says the returned object "follows the Playwright `Browser` API … served
by this package's fork of the Playwright client" (`README.md:115`), which matches
`launcher.py:8`: `Browser` comes from `invisible_playwright._pw.sync_api`. The fingerprint
sampler and GPU persona pool are imported from `invisible_core` directly; the wrapper's
re-export shims were removed in 0.55.0 (`CHANGELOG.md:838-840`).

---

## Supply chain

| Property | Finding | Tier |
|---|---|:--:|
| Binary origin | `https://github.com/oss-invisible/firefox_antidetect_patch/releases/download/{tag}/{asset}` (`invisible_core/constants.py:223-225`) — same organisation as the source, public. Pinned tag `firefox-79` (`seal.json`) | **A** |
| Checksums published | `checksums.txt` (`sha256sum firefox-*-stealth-*`) written and uploaded by the engine's publish workflow (`platform/ci/src/.github/workflows/publish.yml:176-181`, `:249`); the core does not read it | **A** |
| Checksums verified in code | **Yes — against the seal rather than a release file.** The archive's SHA-256 (`_sha256_file`, `download.py:553`) is compared with the per-asset digest in `seal.json`, which ships inside the `invisible-core` wheel (`download.py:751-756`) | **A** |
| Cached binaries re-checked | **Partly.** A cache hit runs `verify_engine` (`download.py:706`; `seal.py:642`): Version and BuildID against the sealed leg plus the stealth markers in the Juggler entries (`seal.py:603`) — an identity check, not a re-hash. The `omni.ja` digest is compared only when adopting an unstamped tree, and only if the tree has an `omni.ja` (`download.py:592-602`) | **A** |
| Dependency pinning | `invisible_core==79.93.0`, an exact `==` specifier (`pyproject.toml:69`), with an import-time assertion in `_pin.py`. The literal moves on every engine release (`pyproject.toml:58-62`) | **A** |
| Dangerous constructs | **None found** in either installed package's Python source, including the vendored `_pw/`: no `eval`/`exec`, no `pickle.load`, no `shell=True`, no `verify=False`. The metrics script's three wrapper hits are in repository tooling that is not part of the package: `ci/linux-images/probe.py:497` (`shell=True`), and two false matches in `scripts/` (a method named `eval`, a GDB command string). The page-side `invisible_core/juggler/injected.js` calls `eval` at `:6557`, `:6704`, `:6733` and `:7023` as part of Playwright's expression evaluation | **A** |
| Bundled third-party assets | Firefox branding archives (`src/invisible_core/branding/`, from `FIREFOX_159_0_RELEASE` per `SOURCE.json`), MPL-2.0; not named in the licence metadata (see [Licence](#licence)) | **A** |

The pinning rationale is documented in `pyproject.toml:48-68`: the maintainers moved off a
git direct reference because `pip check` cannot detect a violated direct reference.

---

## Other network activity

Every external host referenced in the two installed packages' Python source (the wrapper
references none; the core's are below). The browser's launch request is covered under
[Launch telemetry](#launch-telemetry):

| Host | Purpose | Trigger |
|------|---------|---------|
| `github.com` | engine binary from `oss-invisible/firefox_antidetect_patch` releases (`constants.py:223-225`); GeoIP database from `daijro/geoip-all-in-one` (`constants.py:238-243`, `_geoip_db.py:121`) | engine: first run / version change; GeoIP: checked at most once a day (`_geoip_db.py:45`) |
| `api.github.com` | release index, asked once per download even without a token, then the direct link (`download.py:121-153`); with retries when `STEALTHFOX_GITHUB_TOKEN` or `GITHUB_TOKEN` is set (`download.py:164-183`, `environment.py:35-36`); GeoIP latest-tag fallback (`_geoip_db.py:133`) | download path |
| `api.ipify.org`, `ipv4.icanhazip.com`, `checkip.amazonaws.com`; `api6.ipify.org`, `ipv6.icanhazip.com` (`_geo.py:300-303`) | public-IP echo for timezone, locale and the exit's address families; through the proxy when one is set, from the host otherwise | **default launch** (`timezone=""`, `locale="auto"`, `launcher.py:99-100`) |
| `1.1.1.1`, `1.0.0.1`, `162.159.36.1`, `[2606:4700:4700::1111]`, `[2606:4700:4700::1001]` (`/cdn-cgi/trace`, `_geo.py:304-312`) | the same question asked by address, to learn whether the proxy accepts addresses | behind a proxy only, through it |
| STUN `141.101.90.1:3478`, `162.159.207.1:3478`, `[2606:4700:49::]:3478`, `162.159.207.0:443`, `[2606:4700:49::]:443` (`_udp_exit.py:116-117`; overridable with `udp_stun_servers`) | UDP-exit measurement of a SOCKS5 proxy, sent through the proxy's UDP relay | launch with a SOCKS5 proxy, a context given its own proxy, and a changed exit |
| `firefox.settings.services.mozilla.com` (`constants.py:254`) | Mozilla's intermediate certificates, OneCRL and CRLite filters, fetched by the core's Python process, "not through the proxy of a launch" (`_security_state.py:51-53`; `CHANGELOG.md:226-229`) | a launch on a cold cache, before the browser starts; again when the cached state is over 24 h old, in the background, or with the launch waiting (up to 60 s) when it is over 5 days old (`_security_state.py:32-38`, `:191-199`); every `invisible-playwright fetch` (`cli.py:94`). `STEALTHFOX_SECURITY_STATE` naming a ready directory turns it off (`:48-49`) |
| `mozilla.cloudflare-dns.com` (`prefs/network.py:66`, bootstrap `162.159.61.4`) | the browser's DoH resolver | behind a proxy only, through the proxy |
| `pypi.org` (`release.py:107`) | version checks in maintainer tooling | not the runtime path |

**Firefox's own background traffic is left on by design.** A comment in the core lists the
telemetry, data-reporting and service prefs it stopped declaring so that Gecko's defaults apply
(`invisible_core/prefs/__init__.py:125-136`). The one exception is download reputation,
`browser.safebrowsing.downloads.remote.enabled` set to false (`prefs/privacy.py:34`). What the
engine changes on its side is in the `stillborn/` folders: the security-state collections are
placed by the core instead of synced (above); the update check to `aus5.mozilla.org` goes out
as retail sends it and everything after the answer is refused
(`stillborn/updater/FEATURE.md:19-35`); and the shutdown ping is sent by a background task that
receives the session's proxy, and is not started while that proxy is undecided
(`stillborn/telemetry/FEATURE.md:14-32`). The build sets `MOZILLA_OFFICIAL=1` and the release
update channel (`platform/build-config/src/.mozconfig:20`, `:39`), on which Firefox's telemetry
reporting defaults on. The core gives the sender 10 s before the session's processes are ended
(`SENDER_GRACE`, `invisible_core/juggler/_profile.py:37`). In a session the package drives,
every channel that asks the proxy service is held from `command-line-startup` until the core's
first command and then answered with the context or browser proxy
(`network/doh/src/juggler/EarlyProxyHold.js:31-50`; `TargetRegistry.js:890-919`), so by the
source Firefox's own early requests do not leave before the proxy is known (**A** source; not
run).

The repository [`feder-cr/invisible_firefox`](https://github.com/feder-cr/invisible_firefox)
(a desktop profile manager that, in the last copy read, `602f70f` of 2026-08-14,
integrated the commercial proxy provider `api.sx.org` with a user-supplied key) returned
HTTP 404 on 2026-11-20. The wrapper's `pyproject.toml:58-60` and the core's
`constants.py:218-222` state that it was deleted on 2026-08-18. It was never a dependency
of `invisible_playwright`.

---

## Code quality

Production code only; tests and vendored trees excluded (the vendored Playwright client
`_pw/` and `invisible_core/juggler/injected.js`). `scripts/codemetrics.py`, run on
2026-12-27 on both `main` branches. Method and comparison against the other tools:
[CODE-REVIEW.md](CODE-REVIEW.md).

| Metric | `invisible_playwright` | `invisible_core` |
|---|---:|---:|
| Production LOC | 50,856 (19,387 on 2026-11-20) | 76,810 (46,831), incl. the generated `keylayouts_windows.py` (11,029) |
| Test files | 1,320 (426) | 464 (209) |
| Bare `except:` | 1 | 0 |
| Broad `except` | 136 (2.7/kLOC) | 106 (1.4/kLOC) |
| `print(` | 489 | 553 |
| `time.sleep` | 25 | 43 |
| TODO/FIXME | 1 | 0 |
| `shell=True` / `eval` / `pickle` / `verify=False` | 1 / 2 / 0 / 0 (repository tooling, not the package; see [Supply chain](#supply-chain)) | 0 / 0 / 0 / 0 |
| CI workflows | 28 | 11 |

The counts include repository scripts and CI tooling, which account for most of the growth. The
code under `src/` went from about 12.9k to 19.9k lines in the wrapper and from 44.8k to 56.2k in
the core; `scripts/` went from 6.5k to 28.3k and from 2.0k to 23.0k. For scale: the vendored
`_pw/` is 68 files and about 62,000 Python lines, and `invisible_core/juggler/injected.js` is
8,157 lines. The largest first-party files are `_juggler/server.py` (9,361) and the
core's generated `keylayouts_windows.py` (11,029). The comment style is discursive:
`pyproject.toml` spends about 20 lines on one version pin (`:48-68`).

---

## Claims versus source

The submission stated *"I would rather give you what is measured than what is claimed."*
Against the source at the commits above:

| Claim | Status |
|---|---|
| Firefox patched in C++ and rebuilt | **Verified (A) for the pre-rewrite engine** (104 files at the `stealth/150` pair). **Verified (A) for the current series** as patch files: 89 feature folders, 86 `hooks.patch` files against Mozilla's files and 1,261 added files, against `FIREFOX_159_0_RELEASE`, with `gfx/idwr` held in a private repository; not rebuilt here |
| "The fingerprint is set inside the engine, not injected into the page … No JS shim" (`README.md:32-33`) | **Consistent with the pre-rewrite diff (A)** and with the series layout. The client also runs a page-side script, `invisible_core/juggler/injected.js`, in the utility world for selectors and actionability, with seven marked changes |
| Driven by stock Playwright | **Not accurate since 0.7.3 (A)** — the wrapper ships a modified vendored client (`_pw/`), does not depend on `playwright`, and drives Firefox through a Python Juggler server, which `launch_server()` can also expose to stock clients. The README no longer says otherwise |
| "Playwright's API, sync and async, with no code changes" (`README.md:83`) | **API-compatible with named exclusions (A)** — tracing, HAR, CDP, `APIRequestContext` and others refuse by name (`_juggler/perimeter.py`), and `bypass_csp` behaves differently from Playwright; the returned classes are the vendored copy's |
| "Canvas readback changes no byte" (`README.md:351`) | **Consistent with the series (A)** for 2D canvas: no hook in `CanvasRenderingContext2D.cpp`, and the noise code is in the WebGL shader translator. Not run |
| "DNS resolves through the proxy" (`README.md:363`) | **Consistent with the source (A)**: DoH through the context's proxy, and the site's name sent to the proxy when it takes only names or was not measured. Not run |
| The series rebuilds the shipped engine | **Tier B** — the project's `verify` step; not reproduced. The sealed `source_commit` is not in the clone and one directory is closed |
| Same seed reproduces the same machine | **Not verified (D)** — no run was performed. The changelog says readings for a fixed seed changed in 79.67.0 (`CHANGELOG.md:88-90`) |
| Test harness is public and reproducible | **Verified present (A)** — 1,320 test files, 28 CI workflows. `tests/vendor/` holds unmodified copies of three detector libraries (BotD 2.0.0, FingerprintJS 5.2.0, fpscanner 1.0.6, under generic file names) used by `tests/test_detectors_e2e.py`. The CreepJS copy present on 2026-11-20 is gone, and no test names CreepJS, Sannysoft or BrowserLeaks any more |
| Detector-suite results in the README | **Tier B** — author-run, not reproduced here (the "5/5 detection suites passed" image, `README.md:24`) |
| Anti-bot service coverage | **Not claimed as pass rates** — the README names reCAPTCHA, hCaptcha and Cloudflare Turnstile as scorers and links explainer articles per vendor, with no pass-rate table |

---

## Comparison

Against the other engine-level Firefox and Chromium entries. The invisible_playwright column
is as of 2026-12-27; the other columns are as of their own pages.

| | invisible_playwright | Camoufox | Clearcote | CloakBrowser |
|---|---|---|---|---|
| Engine | Firefox 159.0 (patch series) | Firefox fork (see its page) | Chromium (ungoogled; see its page) | Chromium (Pro; see its page) |
| Spoofing level | C++ engine | C++ engine | C++ engine | C++ engine |
| Engine source published | **Yes, except one directory** — per-feature patch series against Mozilla's tag; `gfx/idwr` is in a private repository | Yes | Yes | **No** |
| Patch readability | 89 feature folders (`FEATURE.md`, `hooks.patch`, `src/`) | `.patch` files | patch files in `patches/series` | n/a |
| Client | **vendored, modified Playwright Python client** + in-process Juggler server | own launcher | Playwright/Puppeteer SDK | Playwright/Puppeteer SDK |
| Launch telemetry | **yes, mandatory** (no pref since `firefox-64`) | none found | none found | none found |
| Binary checksum verified in code | Yes — fresh download against the sealed digest; cached engine: identity check | Yes | Yes (+ GPG) | Yes (Ed25519) |
| Fingerprint rotation | per-seed | statistical generator | per-seed / real-profile import | per-seed |

It is the **only tool in this comparison whose browser makes an unsolicited network
request at startup by default**, and now the only one where that request cannot be
switched off by configuration. Of the two Firefox entries, Camoufox ships its own
launcher while invisible_playwright keeps the Playwright API shape on a vendored copy of the
client.

---

## Applicability

**Suited to:** Playwright codebases that want engine-level Firefox fingerprinting without
adopting a bespoke launcher API — the README describes a two-line switch from
`playwright.sync_api`, with named exclusions (tracing, HAR, CDP, `APIRequestContext`) —
and, through `launch_server()`, Playwright clients in other languages. Also to reviewers
who want to read the engine changes feature by feature.

**Constraints:** Firefox only, so targets that probe SpiderMonkey engine behaviour
identify the browser family regardless of configuration — the same structural limit
Camoufox documents. Windows x86_64 and Linux x86_64 only. The wrapper and the core are under
a noncommercial licence since 2026-12-10, with a conditional permission for commercial use
(see [Licence](#licence)). The link from the published series to the shipped binary rests on
the project's own `verify` step, and one compiled directory is not public. The launch ping to
`github.com` is mandatory; see [Launch telemetry](#launch-telemetry). On a cold cache, and
again when its cached copy is over a day old, the core fetches Mozilla's certificate data from
the host's own address, whatever proxy the session uses.

**Opting out of the launch ping:** not possible through the package since engine
`firefox-64`. Earlier revisions of this page documented
`InvisiblePlaywright(extra_prefs={"invisible_firefox.usage_ping.enabled": False})`; on the
current engine that pref is not read. What remains is outside the package: rebuilding the
engine from the series without `platform/launch-counter` (an outside rebuild also has to do
without `gfx/idwr`, see [Caveats](#caveats)), or blocking the request on the network.

---

*Analysis conducted for educational purposes against the source at the commits above,
read in an isolated container — see [METHODOLOGY.md](METHODOLOGY.md#source-handling).
Nothing was installed, built, or executed. Use responsibly.*
