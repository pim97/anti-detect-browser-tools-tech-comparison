# Clearcote - Deep Technical Analysis

> **Tool Type:** Custom Chromium Build (Anti-Detect Browser)
> **Repository:** [github.com/clearcotelabs/clearcote-browser](https://github.com/clearcotelabs/clearcote-browser)
> **Approach:** Engine-level (C++) fingerprint controls compiled into an ungoogled-chromium fork, plus real-machine fingerprint import
> **What is verified:** **63** human-readable patches in `patches/series`, applied over pinned Chromium `158.0.8127.107` (`UPSTREAM_REVISION`; Windows x64 and Linux x64) — including `010-user-agent-and-webdriver`, `110-runtime-enable`, `100-webrtc-leak` (**Tier A**). Two open builds lag behind it: Linux arm64 on Chromium 151 and macOS arm64 on Chromium 150 (`sdk/node/src/release.ts:68-109`), the latter with three font patches kept outside `series` (`patches/macos-150/`). This is the **open** build only: per the project README, the licensed builds (free key, Personal or Pro) carry private patches that are not in the public tree (**Tier B**)
> **Anti-bot service claims:** **none** — publishes open-auditor results (CreepJS) and a self-referential coherence gate, not commercial-WAF pass rates (**Tier D** for coverage; the auditor results are **Tier B**). One commercial bot detector is now named in source: SDK comments say fingerprint.com's agent reported bot "bad" (`chromium_automation`) when Playwright's `--disable-features=MediaRouter` was in effect, measured by the vendor on 2026-11-01, and the SDK keeps MediaRouter enabled for that reason (`sdk/node/src/launchopts.ts:115-121`; the result is **Tier B**). The project's stated position is "don't trust us, verify us."
> **Maintenance:** Active but **experimental pre-release**, and **single-maintainer (1 contributor)** — the lowest contributor count of the ten tools compared. Browser `v0.1.0-pre.27` (2026-12-26; the open Windows and Linux x64 build moved from Chromium 151 to 158); `v0.1.0-pre.26` (2026-12-04) added an open **Linux arm64** build on Chromium 151; the open **macOS arm64** build is still `v0.1.0-pre.24`, Chromium 150. SDK `clearcote` **0.82.0** on npm + PyPI (2026-12-27; the NuGet package version in `sdk/dotnet/src/Clearcote/Clearcote.csproj:13` is also 0.82.0); `clearcote-mcp` 0.3.2. 334 stars, 45 forks, 7 open issues. BSD-3-Clause.
> **Verified:** 2026-12-27 against `clearcotelabs/clearcote-browser` @ `7164142` (one commit after `sdk-v0.82.0`; the tree pins `v0.1.0-pre.27`), previously `389653c` (99 commits); `clearcote-profiles` @ `a5f6459` (unchanged).

---

## Table of Contents

- [What is Clearcote?](#what-is-clearcote)
- [How It Works](#how-it-works)
- [What Makes It Different](#what-makes-it-different)
- [Fingerprint Capabilities](#fingerprint-capabilities)
- [Pros and Cons](#pros-and-cons)
- [Installation & Usage](#installation--usage)
- [When to Use](#when-to-use)
- [Key Files](#key-files)
- [Comparison](#comparison)

---

## What is Clearcote?

Clearcote is an **open-source, de-Googled Chromium build** (BSD-3-Clause, built on [ungoogled-chromium](https://github.com/ungoogled-software/ungoogled-chromium)) that moves fingerprint control **into the C++ engine** rather than injecting JavaScript. Like [Camoufox](./camoufox.md) (Firefox) and [CloakBrowser](./cloakbrowser.md) (Chromium), the substitution happens in C++. Unlike either, Clearcote publishes no anti-bot service claims; its published evidence is open-auditor output and a coherence regression gate.

Two things define it:

1. **A coherent identity from one seed.** A single `--fingerprint=<seed>` derives an internally consistent persona (GPU, screen, hardware, audio-context metadata, voices) and applies deterministic per-site "farbling" (canvas/WebGL), in the model [Brave](https://brave.com/privacy-updates/3-fingerprint-randomization/) pioneered. The font list is not drawn from the seed: the engine uses one canonical list per claimed OS, or an imported profile's own list (`patches/040-fonts.patch`; the engine side is described in `sdk/python/clearcote/_fontpersona.py:8-14`), and the README now says fonts, languages and timezone do not come from the seed (languages and timezone come from options or `geoip`) (**Tier B**). Since SDK 0.75.0 a new seeded Windows profile on a Windows host gets a fixed list of Windows and Office fonts, so the page sees the ones that PC has installed and every such profile on that PC shares one font set (`sdk/node/src/hostfonts.ts:1-22`). Same seed ⇒ same identity; different seed ⇒ an unlinkable one. On the open build the noise is derived **per eTLD+1** (registrable domain), not from one global value — `components/ungoogled/farble_seed.{cc,h}` (`ungoogled::GetFarbleSeed64`) mixes the session root with the site so one site is stable while different sites are mutually unlinkable. On licensed r60+ engines the SDK now defaults new profiles to one noise seed for all sites instead (since SDK 0.70.5, `sdk/node/src/noisemode.ts:1-18`).
2. **Import of a *real* machine's fingerprint.** Beyond synthetic seeds, `--fingerprint-profile=<json>` makes the browser present a captured real Chrome's GPU / screen / fonts / voices / audio / WebGL `getParameter` table. Profiles come from a built-in collector, a curated library ([clearcote-profiles](https://github.com/clearcotelabs/clearcote-profiles)), or a converter for the open [10k-record dataset](https://github.com/Vinyzu/chrome-fingerprints).

Everything in the open build ships as **readable patches** on a pinned Chromium revision (`UPSTREAM_REVISION` → `158.0.8127.107`), with **GPG-signed, SHA-256-checksummed** release builds — the project's stated stance is "don't trust us, verify us." (The build is designed to be reproducible from source; `docs/VERIFY.md` states that Chromium cross-builds are **not yet bit-for-bit deterministic**, so a byte-identical hash match is the goal, not a guarantee today, and full build provenance/attestation is a roadmap item. Since `pre.25` the Windows and Linux builds are official ThinLTO + PGO builds using Chromium's own PGO profile, which the Windows build downloads separately from the source tarball, `config/args.gn:42-60`. `config/` holds GN arguments for Windows and Linux only; no build configuration for the open macOS build was found.) Per `CREDITS.md`, the engine-level controls build on adryfish's `fingerprint-chromium`, the farbling model is Brave's, and the in-browser agent layer is ported from `chromiumfish` (MIT).

**Open build vs licensed builds (Tier B — `README.md`, `llms.txt`, SDK READMEs).** The tree describes one open build and one licensed build. The open build needs no account, is described as reproducible from the public source, and exists for Chromium 149, 150, 151 and 158; 152 to 157 were not opened, and the README now gives no dates ("not every major does", "A few months after Chrome"). The licensed build is offered three ways: a free key (one browser at a time, newest build only; claimed with a GitHub account at least 30 days old, a card check or a company Google account), Personal ($15/month, up to 15 browsers) and Pro ($49/month, up to 250), the paid ones with older builds and version pinning. The README's December 2026 table lists licensed builds up to Chromium 159 (`159.0.8154.113` on Windows and Linux, `159.0.8154.59` on macOS), states that the licensed binary is *not* reproducible from public source, and lists "private stealth patches, profile library" as licensed-only. The per-feature table in `sdk/node/README.md:947-962` names the private additions: coalesced pointer samples, WebRTC server-reflexive and host-candidate handling, and request-header hygiene on revalidation on every licensed tier, and recorded human mouse trajectories (clicks at a position) on **Pro only**; the open build, the free key and Personal use synthetic Bézier paths. The README also states that no tier unlocks more spoofing. The public `100-webrtc-leak` patch already fabricates the srflx candidate and suppresses host candidates, so the README's tier table and the public patch overlap on WebRTC; the SDK and Docker comments nevertheless treat the open engine as having "no WebRTC UDP egress block" (see Network layer). Switches the SDKs send that the open series implements: `--socks5-credentials` (`963`, `984`), `--proxy-auth` (`978`), `--socks5-udp` (`973`), `--fingerprint-schema` and `--fingerprint-gpu-backend-real` (`980`), plus `--portable-profile` / `--profile-encryption-key` (`964`). A search of `patches/` at `7164142` finds none of `--disable-fingerprint-voices`, `--allow-third-party-cookies`, `--block-third-party-cookies`, `--disable-runtime-suppression`, `--enable-runtime-bindings`, `--webrtc-direct-stun`, `--fingerprint-passthrough`, `--transparent-proxy`, `--fingerprint-noise-per-profile`, `--fingerprint-noise-flat-areas`, `--fingerprint-webgl-no-read-margin`, `--disable-webgl-noise`, `--disable-socks5-udp-quic` or `cc-persona-host-facts`. The SDK probes the binary for a switch name before sending it (`sdk/node/src/launchopts.ts:623`), drops the gated ones it does not find, with a warning except for the cookie and noise-style switches (`:1107-1165`), and its comments tie newer options to licensed engine revisions (`personaSchema` 3 to 10 to engines 154 r36 to 156 r51, `:787-807`; `noisePerProfile` to r60 and `webglNoise` to r70, `:1119-1122`). Some SDK comments still describe now-public features as licensed-only (`socks5Udp` "Needs a PRO engine 151 r17+", `sdk/node/src/index.ts:404-405`; `shaderDialect` "Requires a PRO engine ... 151 r15+", `shaderdialect.ts:23`), although `973` and `966` are in the open series.

**Server-side personas on licensed engines.** From licensed engine r51, per the SDK, the engine derives no persona of its own: before each launch the SDK asks a persona service (`persona.clearcotelabs.com` or `persona-us.clearcotelabs.com`) for a signed persona token, sending the persona switches, the host GPU vendor, the lease's run token and, for an imported profile, the profile's exact JSON; the engine refuses to start without the token (`sdk/node/src/persona.ts:1-19,38`). The SDK sends nothing for engines without the r51 marker switch (`persona.ts:90-93`), which includes the open build. The engine side is in the licensed build and is **Tier B**. The README also advertises *hosted* Clearcote browsers (an API on clearcotelabs.com that returns a CDP URL, residential IP included, €1 per GB) and hosted agent runs; since SDK 0.41–0.44 the SDKs reach them through `launch(cloud=True)` / `CLEARCOTE_CLOUD=1` and a `Cloud` client (`sdk/node/src/cloud.ts:1-24`, humanized in the SDK by default). The service itself is not part of the tree and was not examined.

Clearcote is positioned as a **privacy / fingerprint-coherence browser**, not a service-specific bypass tool. Its published evidence comes from open-source fingerprint auditors (below), not commercial-WAF pass rates. Service coverage is therefore evidence Tier D.

---

## How It Works

### Architecture Overview

```
            Chromium (Google, BSD-3)   →  pinned 158.0.8127.107
                │
   ungoogled-chromium  →  removes Google services, telemetry, integration
                │
       Clearcote patches (63, human-readable)  →  engine-level identity controls
                │
        ┌───────┴────────────────────────────────┐
        │  --fingerprint=<seed>                   │   one seed → a coherent
        │     → DerivePersona(seed)               │   machine (per-eTLD+1 farble)
        │  --fingerprint-profile=<gzip+b64 JSON>  │   import a real machine's
        │     → ApplyProfileOverride(...)         │   exact identity
        └───────┬────────────────────────────────┘
                │
   official ThinLTO + PGO build (cross-compiled Windows /
   native Linux)  →  GPG-signed + SHA-256-checksummed binary
                │
   Clearcote binary  +  Playwright drop-in SDKs (npm + PyPI + NuGet)
        │
   SDK auto-downloads + SHA-256-verifies the per-OS binary
   (Win x64 / Linux x64: 158; Linux arm64: 151; macOS arm64: 150, unsigned)
```

### Engine-level controls (not JS injection)

Identity getters are intercepted in C++ and seeded from the persona, so there is no JS wrapper, proxy, or `[native code]` mismatch for a page to inspect. The same approach Camoufox uses for Firefox, applied to Chromium across navigator/screen/WebGL/audio plus secondary surfaces (`getBattery`, `navigator.connection`, `keyboard.getLayoutMap`, `getScreenDetails`, CSS `@media`, `MediaCapabilities.decodingInfo()`, `enumerateDevices()`, `storage.estimate()`, `performance.memory`). The unmasked WebGL renderer is **session-constant** (one GPU on every origin, not a per-site tell), and canvas/WebGL noise is **deterministic per eTLD+1** so it is stable within a session. Audio samples are not noised: `020-audio` defines frame-count and sample-rate noise helpers, but their only call site is commented out (`patches/020-audio.patch:71,94,116-120`), so the patch sets `AudioContext` sample rate and latencies from the persona and leaves rendered samples as stock Blink produces them; the project README now says the same (`patches/README.md` still describes `AudioBuffer` farbling).

The patch set (63 diffs, listed in `patches/series` and applied in order) contains the behavioural changes; `900-windows-build-fixes`, `901-windows-sdk-26100-build` and `905-rc-invoked-guard` are Windows cross-build mechanics. The move from 151 to 158 added only `901`, which targets the older Windows SDK the toolchain has and leaves out Chromium's WinRT haptics backend; the release notes say 47 of the other 62 patches are unchanged and 15 were adapted to renamed or moved Chromium code, with no new fingerprint features (**Tier B**). Patches `956`–`958` (macOS persona fonts) apply only to the open 150 macOS build and are not in `series` (`patches/macos-150/README.md`). Selected entries:

- `001-farble-seed-core` — the per-eTLD+1 seed engine + the `FingerprintNoiseEnabled()` master toggle behind `--disable-fingerprint-noise`. Since 150 it also exposes `CanvasNoiseEnabled()` behind `--disable-canvas-noise` (canvas 2D only), and `--disable-gpu-string-spoof` (switch defined in `000`) reports the real WebGL vendor/renderer strings while the rest of the persona stays on.
- `002-persona-profile` — the coherent persona engine (`components/ungoogled/persona_profile.{cc,h}`) *and* the profile-import loader `ApplyProfileOverride`.
- `010-user-agent-and-webdriver` — UA / UA-CH (incl. high-entropy `bitness`/`wow64`/`model`), `navigator.platform`, and hiding `navigator.webdriver` + automation/headless tells.
- `070-webgl-gpu` — session-constant unmasked GPU, the full `getParameter` table + `getSupportedExtensions`, plus `--disable-gpu-fingerprint` to present the host's **real** backend coherently.
- `071-webgl2-extension-split` / `955-webgl-persona-parity` (new in 150) — an imported profile's WebGL1 and WebGL2 extension lists apply to their own contexts, and the advertised extension set equals what `getExtension()` returns.
- `075-webgpu-coherence` — `navigator.gpu` adapter vendor/architecture/limits forced coherent with the WebGL GPU (so WebGPU can't contradict WebGL).
- `100-webrtc-leak` — fabricates the srflx candidate at `--webrtc-ip`, sends no real STUN, suppresses host candidates, and with `--webrtc-ip` set turns non-proxied UDP back on (see Network layer). (`enable_mdns` is `true` in `config/args.gn` since 150; the comment there says this patch, not that flag, decides which candidates exist.)
- `110-runtime-enable` / `120-headless` — the `Runtime.enable` tell is addressed by making the V8 inspector's Runtime agent skip binding registration, stop reporting console messages and report `enabled()` as false (`v8-runtime-agent-impl.{cc,h}`); the headless tell is the product token, changed from `HeadlessChrome` to `Chrome` (`headless_browser_impl.cc`). An SDK comment records the side effects with Playwright (`setContent()` times out, which the `pre.27` release notes list as a known issue; the `console` and `pageerror` page events receive nothing; and `exposeFunction()`/`exposeBinding()` stop working after a navigation) and adds an opt-in `stockRuntime` that passes `--disable-runtime-suppression` only on licensed engines r32+, which carry a private patch (`1043`) restoring stock behaviour; on the open build the option is not applied and the SDK warns (`sdk/node/src/launchopts.ts:1193-1232`). A narrower opt-in, `runtimeBindings` (`--enable-runtime-bindings`), restores only `exposeFunction()`/`exposeBinding()` across navigations on licensed engines r54+ and is likewise not applied on the open build (`launchopts.ts:1246-1282`).
- `130-humanized-input` — trusted CDP input + a cursor overlay, plus a cookie-serialization hardening fix. `200-agent-and-humanized-input` carries the in-browser agent (`--agent-llm-*`) and its humanized click path.
- `142-touch-pointer-coherence` (new in 150) — a desktop persona with touch points keeps a mouse as the primary pointer; an imported profile's touch-point count is applied. The patch header records a known gap: the CSS `any-pointer` bit does not follow a profile-imported touch count. `977-persona-active-predicate` (151) states that it closes this: a touch-capable desktop persona now also reports `any-pointer:coarse`, and a profile import drives the same surfaces as a seed (`patches/977-persona-active-predicate.patch:14-16,277-307`).
- `210-tls-network-persona` — version-variant TLS ClientHello fields follow a claimed Chromium major (see Network layer).
- `220-no-farble-switch` (new in 150) — a raw-string `--cc-no-farble` switch that keeps the persona and turns the per-site canvas/WebGL/DOM noise off (it also gates `020`'s unused audio-noise helpers). Its own header says it overlaps `--disable-fingerprint-noise` and "should probably be reconciled", and that the switch is not a declared constant like the others.
- Added with 151 and carried to 158 (`960`–`985`, per `patches/README.md` and the patch headers): `960` removes the page-visible `fakeShadowRoot` attribute that `050` exposed and sets the persona's Chrome version pool, now 158 stable builds; `961`/`962` make `Sec-CH-DPR`, the `resolution` media query, `srcset`/`image-set()` and pointer-event screen coordinates follow the persona; `963`/`984` (RFC 1929 SOCKS5 authentication, `--socks5-credentials`), `978` (`--proxy-auth`, engine-side HTTP proxy authentication) and `973` (SOCKS5 UDP ASSOCIATE behind `--socks5-udp`, plus a developer smoke-test tool); `964` (portable cookie key, opt-in); `965` (bit-exact Windows `Math.tanh` for a Windows persona); `966` (HLSL shader dialect via `CLEARCOTE_SHADER_DIALECT=hlsl`, opt-in in the engine and set by the SDK by default for a Windows claim on a non-Windows host, `sdk/node/src/index.ts:275-282`); `967`–`970`, `982`, `983`, `985` (WebGPU limits clamped to the real adapter, D3D11 shader precision, no ASTC/ETC for a Windows persona on a non-D3D host, `bgra8unorm` preferred format, WebGPU features and architecture per GPU model, stencil masks); `971`, `972`, `975` (system-ui font, window frame, initial window fits the work area); `974` (`--clearcote-validate-persona`, a cross-surface self-check that prints a report and exits); `976` (Android uniform limits); `977` (one persona-activation rule: no persona = host values, seed = persona plus per-site noise, profile = capture without noise); `979` (battery values substituted at the dispatcher); `980`/`981` (opt-in persona schema 2, `--fingerprint-schema=2`).

### Real-machine fingerprint import

The SDK gzip+base64-encodes a captured profile into `--fingerprint-profile`; the renderer decodes and parses it and **overrides the seed-derived fields** with the real values (GPU vendor/renderer + the full `getParameter` table + extensions, screen geometry, `hardwareConcurrency`/`deviceMemory`, fonts, speech voices, audio metadata, CSS display metadata, media-device roster, codec matrix). Fields absent from the profile fall back to the seed (with no seed, to the seed-0 base persona, and with no per-site noise; `patches/977-persona-active-predicate.patch:10-13`), so partial profiles stay coherent. The README now says to use a profile *instead of* a seed: a seed next to a profile adds canvas noise that strict checkers score as tampering (**Tier B**). Notably, it imports the **device** identity but keeps Clearcote's own (current) Chrome version — importing the dataset's older version (records are Chrome ~114/115) would contradict the real UA, a self-inflicted tell (see `tools/fingerprint-collect/convert_dataset.py`, which skips `uaFullVersion` by default).

Since 150 the loader also applies the profile's touch-point count (`142`) and keeps separate WebGL1 and WebGL2 extension lists (`071`); it also reads `navigator.uadata.high_entropy.uaFullVersion` when a profile contains one (`patches/002-persona-profile.patch:311`), which is why the converter leaves it out by default; since 151 a capture's version is honoured only within the engine's own major (`977-persona-active-predicate.patch:14`). Since SDK 0.69.1 `encodeProfile` adds the PCI device id that Chrome 118+ prints to the WebGL renderer string of older captures (`sdk/node/src/angledeviceid.ts`; the same table is applied to `clearcote-profiles` at `a5f6459`). The SDKs additionally accept `profile="auto"`, which resolves a captured profile for the host from a licensed profile service on clearcotelabs.com (with a local-directory fallback) and sets no seed; SDK comments say a seed alongside a profile engages farbling and makes profile fields apply only partially (`sdk/python/clearcote/__init__.py:457-467,738-740`) (**Tier B**). On licensed r51+ engines the profile no longer travels on the command line but goes to the persona service (`sdk/node/src/persona.ts:14-16`).

A bundled `verify_profile.py` launches the binary with a profile, reads the live surfaces, and prints a PASS/FAIL table — so you can confirm the browser is actually presenting what you imported.

### Real-GPU canvas bridge (opt-in)

Because you can't make one GPU emit another GPU's exact pixels in software, spoofing only the GPU *string* leaves a mismatch a strict pixel-vs-hardware check can notice. Clearcote's answer is the **canvas bridge** (`065-canvas-bridge` + the WebGL recorders in `060`/`070`): with `--canvas-bridge-url` set, it forwards canvas/WebGL **operations** (geometry, shaders, uniforms, draws, procedural textures, `readPixels`, `toDataURL`, and `measureText`) over a WebSocket to a real-GPU render host and returns that host's authentic pixels/metrics — so readbacks are coherent with the GPU the profile claims. It carries a **per-origin policy** (`--canvas-bridge-mode=off|all|allow|deny` + allow/deny eTLD+1 lists; default `all`), a cold-miss `--canvas-bridge-fallback=block|local`, and a speculative content-version prefetch. Unset, Clearcote renders locally exactly as before. Sources sourcing a texture from an image/2D-canvas/video, or using 3D textures, auto-fall-back to local rendering. See `docs/CANVAS-BRIDGE.md`, which marks the bridge experimental and lists `--no-sandbox` as required (the renderer opens the bridge socket, which the sandbox blocks; `docs/CANVAS-BRIDGE.md:6,140`); the SDKs add `--no-sandbox` automatically when a bridge URL is set (`sdk/node/src/fingerprint.ts:794-803`, `sdk/python/clearcote/_fingerprint.py:645-659`).

### Network layer

Chromium's TLS and HTTP/2 stack is stock Chrome's by default, so the JA3/JA4 and HTTP/2 shape come from the same Chromium as the JS-visible identity (no spoofed-JS-over-real-TLS mismatch). This is true of any real-Chromium tool; Clearcote is *not* an HTTP-impersonation library and offers no separate headless HTTP tier. One engine patch does sit in this layer: `210-tls-network-persona` (`net/socket/ssl_client_socket_impl.cc` plus new `net/ssl/network_persona.{h,cc}`) swaps only version-variant ClientHello fields — the post-quantum key-share group (X25519Kyber768 for claimed majors 124–130, none below 124) and the ALPS codepoint — when `--fingerprint-tls-profile=chrome-<major>` names a major different from the build's; with a claimed major equal to the build's it is a no-op, and the cipher list and extension permutation are untouched. The SDK passes the switch by default (`tls_profile="match-persona"`, `sdk/python/clearcote/_fingerprint.py:660-667`). The `pre.27` release notes list a known issue read from code, not measured: a profile older than 152 can still send newer TLS fields such as Trust Anchor IDs (**Tier B**).

The SDK adds proxy handling: credentialed SOCKS5 proxies are routed via `--proxy-server` plus `--socks5-credentials`, and HTTP(S) credentials via `--proxy-auth` when the binary carries that switch (otherwise they stay with Playwright, whose credential handling turns on request interception), because Playwright rejects SOCKS credentials in its descriptor (`sdk/node/src/launchopts.ts:847-879`). Both switches are in the open 158 build (`963`/`984`, `978`); on an engine without SOCKS5 authentication the SDK warns (`launchopts.ts:811-813`). It sets `--webrtc-ip-handling-policy=disable_non_proxied_udp` by default (`launchopts.ts:526-531`) and disables QUIC/HTTP-3 when a proxy is set (`launchopts.ts:300-306`; a TCP proxy can't carry QUIC — real proxied Chrome falls back to TCP too). On the open build that policy does not hold once a WebRTC IP is given: `100-webrtc-leak` sets `enable_nonproxied_udp = true` whenever `--webrtc-ip` is present (`patches/100-webrtc-leak.patch:34-41`), so a page's TURN server could read the real address. Behind a proxy the SDK therefore drops a WebRTC IP that its geo lookup filled, on every engine unless the SOCKS5 UDP relay is in use on a licensed one, and since SDK 0.70.9 also with `geoip: true`; an address the caller sets explicitly is kept, with a warning (`sdk/node/src/geoip.ts:489-514`). WebRTC then gathers no candidates behind a proxy. An opt-in `socks5Udp` option relays WebRTC UDP through a SOCKS5 proxy with UDP ASSOCIATE; the engine side (`973`) is in the open build, although the SDK documents it as needing a PRO engine 151 r17+ (`launchopts.ts:312-335`, `sdk/node/src/index.ts:395-406`) and drops a looked-up WebRTC IP on the open build even with the relay on. Since SDK 0.67.0 the SDK first asks the proxy for a UDP association and launches without the relay, with a warning, when the proxy refuses (`launchopts.ts:417-435`); on licensed r54+ engines HTTP/3 is carried through the relay (`launchopts.ts:300-310`). Since SDK 0.45.0 every launch also sends `--allow-third-party-cookies` (or `--block-third-party-cookies` with `allowThirdPartyCookies: false`); neither switch is in `patches/`, and the SDK drops them without a warning on an engine that lacks them (`launchopts.ts:1124-1136,1166-1183`). The SDK ties both to licensed engines from 152 r22 (`sdk/node/src/index.ts:309-315`), so on the open build the option has no effect; what the open 158 build does with third-party cookies by default is not stated in the tree (**Tier D**).

Every launch now also sends feature switches meant to match a settled Chrome: Topics, Attribution Reporting and Fenced Frames off (since 0.70.3) and FedCM on (since 0.71.1), each left alone when the caller names it (`launchopts.ts:204-243,492-524`). `globalPrivacyControl` is enabled only for a Windows claim on an engine of 159 or newer (`:245-290`), which no open build is.


---

## What Makes It Different

Versus the other custom-browser entries here:

| | Clearcote | Camoufox | CloakBrowser |
|---|---|---|---|
| Engine | Chromium (Chrome-compatible) | Firefox | Chromium |
| Spoofing level | C++ engine | C++ engine | C++ engine |
| Source | **Open build**: BSD-3, 63 readable patches (licensed builds add private patches) | Fully open | Wrapper MIT; **binary proprietary** |
| Build verifiability | ✅ open build: build-from-source + GPG-signed + SHA-256 (bit-for-bit determinism = roadmap goal) | ✅ | ❌ (closed binary) |
| Synthetic fingerprint rotation | Per-seed personas | ✅ fpgen (statistical; repo HEAD) | ✅ |
| **Import a real machine's fingerprint** | ✅ + curated library + verifier | ⚠️ synthetic by default; opt-in bundle of pre-captured real presets (see [camoufox.md](./camoufox.md)); no capture-and-verify tool assessed | ❌ |
| Real-GPU render bridge | ✅ (opt-in canvas/WebGL op-forwarding) | ❌ | ❌ |
| Human mouse input | ✅ (trusted CDP `humanize` / `humanizedClick`; recorded human trajectories need a Pro licence per the README) | ✅ | ✅ |
| Platforms | **Windows x64 + Linux x64** (open 158); **Linux arm64** (open 151); **macOS arm64** (open 150, unsigned); Intel macOS through the Docker image | Linux/macOS/Windows | Windows/others |

Per the sources read, this entry has an **open, build-verifiable Chromium patch series** (the open build only — every change in it can be read and rebuilt, versus CloakBrowser's closed binary), **import of a captured machine's fingerprint with a verifier** (Camoufox ships a bundle of pre-captured real presets instead), and the opt-in, experimental **real-GPU canvas bridge** (renders canvas/WebGL on hardware that has the claimed GPU, rather than only spoofing the string); neither other column has a corresponding bridge.

---

## Fingerprint Capabilities

| Category | Controlled (seed *or* imported profile) |
|----------|-----------------------------------------|
| **Navigator** | UA + UA-CH brand/platform/version + high-entropy hints (`bitness`/`wow64`/`model`) (defaults to a real "Google Chrome" brand set), `hardwareConcurrency`, `deviceMemory` (real Chrome's power-of-two steps since 150), languages, `webdriver=false` (C++); `brand` can be Edge and `platform` accepts windows/linux/macos/android personas (UA/UA-CH level — binaries exist for Windows, Linux x64/arm64 and Apple Silicon macOS) |
| **GPU / WebGL** | Unmasked vendor/renderer (session-constant), the full `getParameter` table (limits, bit depths, aliased ranges, anisotropy), supported-extension list (WebGL1 and WebGL2 lists kept separate, advertised set equals gettable set — 150); `--disable-gpu-fingerprint` presents the host's *real* GPU coherently, `--disable-gpu-string-spoof` swaps only the vendor/renderer strings (150); for a Windows persona on a non-D3D host, D3D11 shader precision, no ASTC/ETC extensions and an HLSL shader dialect (151: `966`, `968`, `969`); stencil masks from the persona (`985`) |
| **WebGPU** | `navigator.gpu` adapter vendor/architecture/device + `adapter.limits` forced coherent with the WebGL GPU; since 151 limits are clamped to the real adapter, features and architecture follow the GPU model, and `getPreferredCanvasFormat()` is `bgra8unorm` for a Windows persona (`967`, `970`, `982`, `983`) |
| **Rendering noise** | Deterministic per-site canvas / WebGL farbling (audio samples are not noised, see above) — or **off** via `fingerprintNoise: false` / `--disable-fingerprint-noise` (for detectors that score noise itself as tampering), `--disable-canvas-noise` for canvas 2D only (150), or the raw-string `--cc-no-farble` (patch `220`) — plus an opt-in, experimental **real-GPU canvas bridge** for hardware-accurate readbacks. SDK options for licensed engines only: one noise seed per profile instead of per site (`noisePerProfile`, r60, on by default for new profiles since 0.70.5), WebGL readback noise off on its own (`webglNoise: false`, r70) and the r57 noise placement (`flatAreaNoise`, `webglReadMargin`) (`sdk/node/src/launchopts.ts:1107-1136`) |
| **Screen / window** | width/height/avail, colorDepth, devicePixelRatio (also `Sec-CH-DPR`, the `resolution` media query and `srcset` since 151: `961`, `962`), realistic window geometry (window frame and initial window fit the persona's work area since 151: `972`, `975`), `maxTouchPoints=0` by default (honours `--fingerprint-max-touch-points` or an imported profile; a touch-capable desktop persona keeps a mouse as primary pointer — 150; new Windows profile folders are set to 0 because the vendor measured that the engine reports touch points but sends no touch events, `sdk/node/src/touchmode.ts:1-19`), an opt-in `realComputer` that shows this computer's own screen, touch and display language (SDK 0.70.4), a realistic `jsHeapSizeLimit`, `storage.estimate()` quota |
| **Audio** | AudioContext sampleRate / baseLatency / outputLatency from the persona (host values when no persona is active, `977`); rendered samples are not noised (`020-audio.patch:115`) |
| **Locale / network** | timezone + `navigator.languages` + `Accept-Language` + the ICU/`Intl` UI locale all pinned to one language (matched to the exit IP's region by `geoip`: the SDK finds the exit IP through the proxy with an IP-echo service (`api.ipify.org`, `icanhazip.com`, or `CLEARCOTE_GEOIP_ECHO_URL`) and looks it up in an offline GeoIP database it downloads on first use; the ip-api.com fallback is off by default, `sdk/node/src/geoip.ts:1-20,31-40`). **The lookup runs by default**: with `geoip` unset ("auto" mode) the SDK fills any unset timezone, language, location and WebRTC IP and, on failure, warns and launches; `geoip: false` or `CLEARCOTE_GEOIP=off` skips it, `geoip: true` fails closed (`geoip.ts:403-408,452-478`; called on every launch path, `sdk/node/src/index.ts:1195,1372,1837`). WebRTC egress IP fabricated at `--webrtc-ip` (no STUN/LAN leak), which the SDK no longer fills behind a proxy (see Network layer); TLS ClientHello version-variant fields follow a claimed Chromium major (`210`, no-op when it equals the build's) |
| **Long-tail** | speech voices, installed-font enumeration (per `patches/README.md`, since 150 a default Windows list of about 300 families and 231 metric-compatible substitutes for a Windows persona on Linux; `system-ui` resolves to Segoe UI for a Windows persona on Linux since 151, `971`; clone fonts live in `assets/fonts/`), bit-exact Windows `Math.tanh` for a Windows persona (`965`), CSS `@media` (pointer/hover/color-gamut/resolution), battery (substituted at the dispatcher since 151, `979`), connection, keyboard layout, `getScreenDetails()`, `MediaCapabilities.decodingInfo()` codec matrix, `enumerateDevices()` roster |
| **DRM** | Widevine / EME — `requestMediaKeySystemAccess('com.widevine.alpha')` resolves like real Chrome (CDM fetched on demand from Google's own component server; never bundled). Opt-in (`widevine=True`) for open-build launches; since SDK 0.48.0 on by default for licensed launches on an engine r32+, and since SDK 0.70.2 on Windows and macOS only from r63, because older engines send the DRM request with a clear client id that the vendor saw flagged (`sdk/node/src/widevine.ts:13-22,406-418`; the measurement is **Tier B**) |
| **Behavior** | Bézier mouse movement as trusted input (SDK-side paths through Playwright's native mouse; an engine-routed click is opt-in via `CLEARCOTE_HUMANIZE_ENGINE_CLICKS`), with a per-seed motor persona (arcs, overshoot; since SDK 0.68.0 per-identity speed and rhythm, a longest step of 55–110 px drawn per persona, `sdk/node/src/motion.ts:655-664`, and the pointer moving off after a click), paths paced against a wall clock, scrolling in whole wheel notches, key rollover, and humanized form filling (selects, ranges, date segments, `maxlength`, masked fields; `sdk/node/src/forms.ts`, shared test vectors across the three SDKs); since SDK 0.68.0 a reading pause of 0.8–4 s after a page load before the next action, on by default (`attention: false` opts out; `sdk/node/src/attention.ts:1-14`); capitals and shifted symbols typed through a real Shift key, humanize's DOM reads run in a CDP isolated world, optional visible cursor (an SDK-injected JS overlay); recorded human trajectories for clicks at a position need a Pro licence (README). Since SDK 0.76.0 the DOM events Playwright dispatches before actions get random names, so a page cannot listen for them (`sdk/node/src/pwevents.ts:1-15`); since 0.80.0 `isolatedEvaluate()` reads the page from an isolated world and `waitForChallenge()` waits for a full-page Cloudflare check to clear without clicking (`sdk/node/src/challenge.ts:1-30`) |

### Published evidence

The project states that each build is audited (**Tier B**) with in-repo scripts (`scripts/creepjs_audit.py`) against open-source fingerprint auditors (CreepJS) on real Windows: `navigator.webdriver = false`, UA ↔ UA-CH version consistent, WebRTC reports the mocked IP with no LAN leak, **0% headless / 0% stealth**, surfaces stable per seed. A **stealth-coherence regression gate** (`scripts/stealth_coherence.py`, documented in `docs/STEALTH-COHERENCE.md`) checks twelve self-referential invariants against the shipped Windows binary. Ten are enforced (`REQUIRED`): `measureText` widths on Chrome's native 1/512-px grid and equal between the main thread and an `OffscreenCanvas` worker, `getBoundingClientRect` equal to `Range` rects, the WebGPU vendor matching the WebGL `UNMASKED_VENDOR` family, `Blob` native line endings matching the claimed OS, and, added since the previous refresh, five Canvas/WebGL/WebGPU readback cross-checks (flat fills stay uniform, overlapping reads agree, export paths agree). Two are documented `KNOWN_GAPS`: `origin-invariant` (readback is keyed by registrable domain by design), and `webgl2-pbo-readback-vs-readpixels`, recorded on 2026-12-15: in the then-current public build (`v0.1.0-pre.25`, Windows) a WebGL2 read into a `PIXEL_PACK_BUFFER` returns a few channels one step apart from a direct `readPixels`, a difference a page can observe (`scripts/stealth_coherence.py:100-126`; `docs/STEALTH-COHERENCE.md`, "Current known gaps"). The gap is still listed after the move to 158. The `pre.27` release notes also list a Windows persona on the Linux build writing Linux line endings for `Blob` `endings: "native"`, which shows the real OS (**Tier B**). The gate's Windows job downloads the SDK-pinned `chrome.exe` and is called by the npm, PyPI, NuGet, MCP and Docker publish workflows (`workflow_call`; `nuget.yml:46`, `mcp.yml:61`, `docker.yml:45`) and by manual dispatch, and `docs/RELEASING.md` lists it in the release checklist. A separate `patch-integrity.yml` workflow runs Layer 0 (series ↔ patch files ↔ the 63-entry `scripts/patch_markers.json` manifest) on pushes and PRs that touch `patches/`; Layer 1 (reverse-applying the series against the build tree) is enforced at build time by `scripts/01-apply-patches.sh`; Layers 1 and 2 (marker strings present in the binary) are the mandatory pre-publish step 4a of `docs/RELEASING.md`, and in CI Layer 2 runs on demand against the pinned release binary (`docs/PATCH-INTEGRITY.md`). The repository has ten workflows in all. These are **open auditors, not commercial WAFs** — there are no published commercial-WAF pass rates.

---

## Pros and Cons

### Advantages

| Pro | Details |
|-----|---------|
| **Open + build-verifiable (open build)** | BSD-3, 63 readable patches, GPG-signed + SHA-256-checksummed builds you can rebuild and diff (bit-for-bit reproducibility is the stated goal, not yet guaranteed); the licensed builds are outside this. |
| **Engine-level (C++)** | Native getters — no JS-injection artifacts (`[native code]`, descriptor checks, timing). |
| **Real-fingerprint import** | Present a *real* machine's identity (collector + curated library + dataset converter), with a verifier to confirm it loaded. |
| **Real-GPU canvas bridge** | Opt-in op-forwarding renders canvas/WebGL on hardware that actually has the claimed GPU — coherent readbacks, not just a spoofed string. |
| **Coherent identity** | One seed → a consistent machine, stable per site; session-constant GPU; locale pinned end-to-end; since 151 one persona-activation rule across surfaces (`977`) and a built-in persona self-check (`--clearcote-validate-persona`, `974`). |
| **Cross-platform binary** | Windows x64 (cross-compiled) **and** native Linux x64 (open 158); an open **Linux arm64** build (Chromium 151, `v0.1.0-pre.26`; built without PGO and, per its release notes, smoke-tested under emulation only, not on ARM hardware), picked by the SDK on aarch64 hosts since 0.72.1; an open **macOS arm64** build (Chromium 150, `v0.1.0-pre.24`, unsigned and not notarized, `docs/VERIFY.md` §2a) that the SDK runs natively on Apple Silicon without a licence key since SDK 0.68.4 (`sdk/node/src/release.ts:90-109`); runs in Docker (headful on Xvfb by default, headless optional); on an Intel Mac `launch()` starts the Docker image through Docker Desktop (`sdk/node/src/docker.ts:1-17`). |
| **Drop-in automation** | Playwright SDKs for Node, Python and .NET (npm, PyPI, NuGet); `launch()` returns a standard Playwright `Browser` (`IBrowser` in .NET); Puppeteer and other CDP clients attach through the `serve()` endpoint; auto-downloads the right per-OS binary. |
| **Other entry points** | Standing CDP endpoint (`serve()` / `clearcote serve`; `serveMultiplex` runs one browser per identity), the `clearcote` CLI (since 0.82.0 `clearcote report <url>` visits a page once and writes a JSON file with the page's text, a screenshot and host facts for a support request; the file stays local, `sdk/node/src/report.ts:1-21,330-333`), the `clearcote-mcp` server (0.3.2; 20 tools, plus `run_task` when `CLEARCOTE_API_KEY` is set, `mcp/clearcote_mcp/server.py:536-538`; also packaged as an MCPB bundle in `mcp/mcpb/`), the Docker image (`teamflatearth/clearcote`, also pushed to `ghcr.io/clearcotelabs/clearcote` by `docker.yml`), and hosted browsers through `launch(cloud=True)` (vendor service, not examined). |
| **In-browser AI agent** | `launchAgent` / `runAgentTask` + a `clearcote-agent` CLI drive a page from natural-language goals via OpenRouter (or any OpenAI-compatible endpoint), acting through Chrome's Actor framework with real trusted input. |
| **De-Googled browser** | De-Googled base (ungoogled-chromium removes Google services and telemetry); `AGENTS.md:126` tells contributors not to add phone-home calls; the open build is free. No browser-originated launch request was found. SDK network calls outside the page: **by default on every launch**, the `geoip` lookup (an IP echo to `api.ipify.org` / `icanhazip.com`, through the proxy when one is set; direct lookups are cached for 10 minutes; the GeoIP database from GitHub on first use and when older than 30 days), skipped with `geoip: false` or `CLEARCOTE_GEOIP=off` (`sdk/node/src/geoip.ts:31-40,403-478`); with a licence key, a build lookup, a seat checkout and a heartbeat to `lease.clearcotelabs.com` (fallback `www.clearcotelabs.com`, `sdk/node/src/license.ts:21-38`), the checkout carrying a persistent random per-machine id, the OS, and the SDK and engine versions, which a code comment calls telemetry (`license.ts:142-168,802-811`, `sdk/node/src/index.ts:1251-1252`), and, on r51+ licensed engines, a persona-token request per launch (`persona.ts`); with `profile="auto"`, the profile service; with `version`, the version catalog on clearcotelabs.com, kept 10 to 15 minutes per machine (`download.ts:1475-1497,1543-1570`); the Widevine CDM fetch from Google when Widevine is on; an opt-in CRLSet fetch from Google's component updater (`crlset`, `sdk/node/src/index.ts:359-372`). |
| **Noise toggle** | `fingerprintNoise: false` for sites that flag the noise itself. |

### Disadvantages

| Con | Details |
|-----|---------|
| **macOS and Linux arm64 trail by eight and seven majors** | The open macOS build is Chromium 150 (`v0.1.0-pre.24`) and the open Linux arm64 build 151 (`v0.1.0-pre.26`) while Windows and Linux x64 are on 158, so keyless users there run an engine without the upstream security fixes since. The macOS build is not signed with an Apple Developer ID or notarized, so the quarantine flag must be cleared (`docs/VERIFY.md` §2a; the SDK clears it after the hash check, `release.ts:90-94`); its three font patches are not rebased and no macOS or arm64 GN configuration is published (`patches/macos-150/README.md`, `config/`). Intel Macs get the linux/amd64 Docker image instead. |
| **No schedule for open-build security updates** | The open Windows and Linux x64 build stayed on `151.0.7922.108` from 2026-10-28 to 2026-12-26 and then jumped to 158; the README gives no schedule for the next one. |
| **`launch()` runs without the Chromium sandbox by default** | Playwright adds `--no-sandbox` unless `chromiumSandbox` / `chromium_sandbox` is true, and the SDKs neither set that option nor strip the flag (it is not in `DEFAULT_IGNORED_ARGS`, `sdk/node/src/launchopts.ts:911`); the project's own .NET test asserts the flag is present on a default launch and gone with the option (`sdk/dotnet/tests/Clearcote.Tests/LaunchLaneTests.cs:343-351`). Passing the option restores the sandbox. The READMEs do not mention this. `serve()` starts the browser itself and keeps the sandbox, except as root on Linux and, since SDK 0.82.0, on a Linux host where the sandbox cannot start: it then restarts once with `--no-sandbox` and prints a warning unless `quiet` is set (`sdk/node/src/index.ts:1669-1692,1973-1981`). |
| **No certificate revocation list by default** | The engine never downloads Chrome's CRLSet, so revoked or distrusted CA keys stay trusted unless the caller opts in with `crlset` (`sdk/node/src/index.ts:359-372`, `crlset.ts:1-10`). |
| **Experimental pre-release** | Young project (`v0.1.0-pre.27`); APIs and binaries may change; not battle-tested at scale. |
| **Open/licensed split** | Newer Chromium majors (README: licensed up to 159, open 158) and the private patches are licence-gated and not in the public tree, and recorded mouse motion needs Pro; 152 to 157 never became open builds; SDK options such as `personaSchema` 3–10, `stockRuntime`, `runtimeBindings`, `noisePerProfile`, `webglNoise`, pass-through (`fingerprint: "off"`), `transparentProxy` and the third-party-cookie switches need an engine that is not in the open build; on r51+ licensed engines a launch also depends on the vendor's persona service (tokens are cached until they expire); the free key is latest-build only (pinning is Personal and Pro). |
| **Open 150 and older were DCHECK-enabled** | Up to `pre.23` the open build was non-official, so upstream DCHECKs were fatal ("page crashed!" / `STATUS_BREAKPOINT`) and a root container needed `--cap-add=SYS_NICE`. Since `pre.25` it is an official build with DCHECKs compiled out (`config/args.gn:42-48`; `docs/RELEASE-SMOKE-TEST.md:76-83`; `docker/README.md:363-367`). The open macOS build is Chromium 150; whether it was built official is not stated in the tree (**Tier D**). |
| **No commercial-WAF benchmarks** | Evidence is open-auditor results, not published commercial-WAF pass rates. It is not marketed as a service-specific bypass. |
| **Not yet bit-for-bit reproducible** | Cross-builds aren't byte-deterministic today (embedded paths/timestamps/linker nondeterminism); patches + config are fully auditable, but attested reproducibility is a roadmap item. |
| **No CAPTCHA solving / proxy pool in the SDK** | No built-in solver or proxy pool in the SDK or binary. Separately, the vendor offers hosted browsers with residential IPs included (README, **Tier B**), and `llms.txt` lists a Profile Manager desktop app (a separate repository, not examined). |
| **Single seed = single identity per session** | Per-process persona; rotate by launching with a new seed/profile (`serveMultiplex` starts one browser per identity). |
| **Chromium build effort** | Since 151 the official ThinLTO build of the Windows target takes about 12 hours on 8 cores and about 31 GB of RAM at the link (`docs/BUILDING.md:21,105`, `config/args.gn:45-46`; vendor figures, **Tier B**); the published binary avoids this. |

---

## Installation & Usage

```bash
pip install clearcote          # Python
# or: npm install clearcote    # Node / TypeScript
# or: dotnet add package Clearcote   # .NET
```

```python
from clearcote import launch

# synthetic seed (platform defaults to the host OS; pass platform to spoof another)
browser = launch(fingerprint="user-7423", platform="windows", timezone="America/New_York")

# or import a real machine's identity (ready-made profile from clearcote-profiles);
# the README says to pass a profile instead of a seed, not with one
browser = launch(fingerprint_profile="clearcote-profiles/samples/vinyzu-04201.json")
page = browser.new_page()
page.goto("https://example.com")
browser.close()
```

The SDK auto-downloads + SHA-256-verifies the pinned binary **for your OS** (Windows x64, Linux x64, Linux arm64 or Apple Silicon macOS; archive and inner-binary hashes, `sdk/node/src/release.ts:37-111`) on first use, then caches it; without a licence key it fetches the open build (Chromium 158 on Windows and Linux x64 since SDK 0.81.0, 151 on Linux arm64, 150 on macOS). Since SDK 0.71.0 a licensed build is used only with a release manifest signed by an Ed25519 key pinned in the SDK (`docs/PRO-RELEASE-MANIFEST.md`, `release.ts:184-192`). The proxy-region lookup runs by default; `geoip=True` makes a failed lookup abort the launch and `geoip=False` turns it off. Add `humanize=True` for trusted mouse movement; `widevine=True` on a persistent context enables DRM (on by default for licensed launches, on Windows and macOS from engine r63). On an Intel Mac, `launch()` runs the Docker image (`docker=False` turns that off).

**Drive a page with the in-browser AI agent (Node):**

```javascript
import { launchAgent, runAgentTask } from "clearcote";

const ctx = await launchAgent({
  agentLlmKey: process.env.OPENROUTER_API_KEY,   // turns the agent on
  agentModel: "openai/gpt-4o-mini",
});
const page = ctx.pages()[0] ?? (await ctx.newPage());
await page.goto("https://news.ycombinator.com");
await runAgentTask(page, "Open the top story and summarize it.", { maxSteps: 12 });
await ctx.close();
```

Or from the terminal: `clearcote-agent --goal "..." --url https://example.com` (one-shot) or `clearcote-agent -i` (REPL).

**Standing CDP endpoint (any CDP client, including Puppeteer):** `clearcote-serve --port 9222 --fingerprint seed-123 --platform windows`, or `serve()` in code; `npx clearcote serve` starts the multi-identity form (one browser per identity, chosen by the connection URL). The MCP server is `npx -y clearcote-mcp` (20 tools).

**Verify what loaded:**

```bash
python tools/fingerprint-collect/verify_profile.py --executable <chrome> profile.json
#   hardwareConcurrency  12   12   PASS   ·   glRenderer  ANGLE (Intel, Arc A770 …)  …  PASS
#   VERIFIED: clearcote is loading the profile.
```

**Run in Docker (Linux):** `docker/Dockerfile` (browser runtime libs + a base font set so canvas/text hashes stay coherent + Xvfb + the SDK) is published as `teamflatearth/clearcote` and serves CDP on :9222; `docker/serve.py` runs the browser headful on Xvfb by default and pure-headless with `CC_HEADLESS=1`, taking the persona from `CC_*` environment variables; with `CC_SCREEN` unset (the default since SDK 0.60) the virtual display takes the seed's own screen size (`docker/README.md:60`). On Linux the persona defaults to a coherent **native Linux** identity (Linux-shaped GPU/voices/audio devices); `CC_PLATFORM=windows` / `platform: "windows"` spoofs Windows-on-Linux. The image runs as the non-root user `cc`; running as root no longer needs `--cap-add=SYS_NICE` from the open 151 build on (`docker/README.md:363-367`). The image runs Chrome **with** its sandbox when started with the seccomp profile shipped in the image (`--security-opt seccomp=...`; `docker/README.md:223-262`, `docker/sandbox_check.py`, `docker/serve.py:712-724`); without it, it falls back to `--no-sandbox` and logs why. The SDKs pass that profile only to an x86_64 Docker daemon (`sdk/node/src/docker.ts:36-44,759-770`). With a licence key, no proxy and `CC_WEBRTC_IP` unset, the container looks up its own public address at start through the SDK's IP-echo services; behind a proxy, and on the open engine, none is filled, and `CC_WEBRTC_IP=off` skips the lookup (`docker/webrtc_ip.py`, `docker/README.md:72,156-207`). The README asks for a named cache volume on every run because each container without it downloads the licensed engine (about 164 MB) again, counted against the key's download limit (**Tier B**). The image is also published to `ghcr.io/clearcotelabs/clearcote`.

---

## When to Use

### Recommended For

- Chromium-required targets where you want **native (non-JS) fingerprint control**
- Cases where **auditability matters** — you need to read/rebuild/verify the browser, not trust a binary
- Presenting a **specific real machine's** identity (or a library of them), not just random synthetic ones
- Needing **hardware-coherent canvas/WebGL readbacks** (via the real-GPU canvas bridge)
- Privacy-first browsing/automation on **Windows or Linux** (incl. headless in containers), or on Apple Silicon macOS with the open 150 build
- Playwright users (Node, Python, .NET) wanting a drop-in with a coherent identity + `geoip`; Puppeteer and other CDP clients through the `serve()` endpoint
- Driving a page with a natural-language **in-browser AI agent** on a coherent identity

### Not Recommended For

- Intel macOS (Docker route only), or macOS or Linux arm64 work that needs the current open Chromium major or a signed, notarized macOS app
- Production work needing a proven track record against **enterprise anti-bot services** (it's pre-release and unbenchmarked there)
- Built-in **CAPTCHA solving** or a proxy pool in the SDK (the vendor offers hosted browsers separately)
- Firefox impersonation (use [Camoufox](./camoufox.md))

---

## Key Files

| File | Purpose |
|------|---------|
| `patches/` | 63 human-readable engine patches (`series` lists the order) — fingerprint switches, per-eTLD+1 farble core, persona + profile import, UA/webdriver, fonts, canvas + canvas-bridge, WebGL/WebGPU, audio/screen/media/touch, WebRTC leak, Runtime.enable/headless tells, humanized input + in-browser agent, TLS network persona, timezone/locale/geolocation, farble escape switch, Windows build fixes, SOCKS5 authentication and UDP relay, HTTP proxy authentication, portable profile key, persona validator and schema 2; `patches/macos-150/` holds three font patches for the open macOS 150 build only |
| `components/ungoogled/persona_profile.*`, `farble_seed.*` | `DerivePersona(seed)`, the per-eTLD+1 seed engine, and the `--fingerprint-profile` override loader |
| `tools/fingerprint-collect/` | profile collector (`collect.html`/`collect.js`), dataset converter (`convert_dataset.py`), and `verify_profile.py` |
| `tools/canvas-bridge-server/` | reference real-GPU canvas-bridge render host (`server.py`) |
| `sdk/node`, `sdk/python`, `sdk/dotnet` | Playwright drop-in SDKs (npm, PyPI, NuGet), each with a test suite; `clearcote` and `clearcote-agent` CLIs |
| `mcp/`, `docker/` | `clearcote-mcp` server (`mcp/clearcote_mcp/server.py`, 20 tools; `mcp/mcpb/` bundle); Docker image sources (`docker/Dockerfile`, `docker/serve.py`, `docker/webrtc_ip.py`) |
| `config/args.gn`, `config/args.linux.gn` | published GN build arguments for Windows and Linux (`is_official_build = true` and PGO since 151); none for macOS or Linux arm64 |
| `scripts/creepjs_audit.py`, `scripts/stealth_coherence.py` | per-build fingerprint audit + the stealth-coherence regression gate |
| `scripts/verify_patches.py`, `scripts/patch_markers.json`, `.github/workflows/` | the patch-integrity gate and its per-patch manifest (63 entries); ten workflows (SDK publishing, CI, MCP publishing, `stealth-coherence.yml`, `patch-integrity.yml`) |
| `docs/VERIFY.md`, `docs/BUILDING.md`, `docs/CANVAS-BRIDGE.md`, `docs/STEALTH-COHERENCE.md`, `docs/PATCH-INTEGRITY.md`, `docs/MACOS-FONTS.md`, `patches/README.md` | verify a release (incl. the macOS quarantine step) / build from source / run the bridge / the coherence gate / the patch gate / macOS persona fonts / per-patch notes |

---

## Comparison

| Feature | Clearcote | Camoufox | CloakBrowser | Patchright |
|---------|:---------:|:--------:|:------------:|:----------:|
| Spoofing level | C++ engine | C++ engine | C++ engine | Driver source patch (TypeScript) |
| Engine | Chromium | Firefox | Chromium | Chromium |
| Open source | ✅ open build | ✅ full | ⚠️ wrapper only | ✅ |
| Signed / checksummed builds | ✅ | ✅ | ✅ wrapper verifies a pinned Ed25519 signature over `SHA256SUMS` (binary closed) | N/A |
| Real-fingerprint import | ✅ | ⚠️ presets | ❌ | ❌ |
| Real-GPU render bridge | ✅ | ❌ | ❌ | ❌ |
| Fingerprint rotation | per-seed | ✅ statistical | ✅ | ❌ none in driver source |
| Human mouse | ✅ | ✅ | ✅ | ❌ none first-party |
| Platforms | Win + Linux (x64, arm64) + macOS arm64 (Intel macOS via Docker) | Linux/mac/Win | Win/others | cross |

---

## Conclusion

Clearcote's stated position is not service-specific coverage but **"read the source, rebuild it, and verify it"** (`README.md`, `docs/VERIFY.md`). Of the Chromium-engine forks in this report, only its open build publishes both the patch series and the build recipe (CloakBrowser ships a closed binary); it also has real-machine fingerprint import with a bundled verifier and an opt-in, experimental real-GPU canvas bridge, on a Chrome-compatible Chromium base. Between `389653c` and `7164142` (2026-12-27 refresh) the open Windows and Linux x64 build moved from Chromium 151 to 158 (`v0.1.0-pre.27`) with the same 62 patches plus one build-only patch, and an open Linux arm64 build on 151 (`v0.1.0-pre.26`) appeared, while the open macOS arm64 build stayed on 150. The SDKs went from 0.70.1 to 0.82.0: WebRTC no longer reports the proxy's exit IP unless UDP is relayed, new Windows profiles on a Windows PC show that PC's own fonts, Playwright's page events are renamed, licensed downloads need a signed manifest, `serve()` retries without the sandbox where Linux cannot start it, and `clearcote report` was added. The project's own caveat remains that builds are not yet bit-for-bit reproducible.

**Applicability:** Chromium-based automation on Windows x64 or Linux x64 (Linux arm64 on the older open 151 build, Apple Silicon macOS on 150) where the engine source must be readable and rebuildable. Distinguishing verified capabilities of the open build: 63 published patches, GPG-signed and SHA-256-checksummed builds, real-machine fingerprint import with a bundled verifier, and a `110-runtime-enable` patch.

**Constraints:** the open macOS arm64 and Linux arm64 builds are eight and seven majors behind, and the macOS build is unsigned (Intel Macs use Docker); the open browser build is `v0.1.0-pre.27`; `launch()` runs without the Chromium sandbox unless the caller passes Playwright's `chromiumSandbox` option; the SDK's `geoip` lookup contacts IP-echo services by default unless turned off; newer Chromium majors and private patches are in licensed builds that are not in the tree; 1 contributor; no published commercial-WAF results (evidence Tier D for service coverage); builds are not yet bit-for-bit reproducible per the project's own `docs/VERIFY.md`.

**Limitation:** still an early pre-release with **no published benchmarks against commercial anti-bot services** — its demonstrated results are against open-source fingerprint auditors (CreepJS, and the self-referential coherence gate).

---

*Analysis conducted for educational purposes. Use responsibly.*
