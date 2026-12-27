# SeleniumBase - Technical Analysis

> **Repository:** [seleniumbase/SeleniumBase](https://github.com/seleniumbase/SeleniumBase)
> **Category:** Browser Automation & Testing Framework
> **Language:** Python (~99%, per `AGENTS.md:15`)
> **Type:** Selenium wrapper with UC Mode + CDP Mode (undetected Chromium automation)
> **Approach:** ChromeDriver binary patching + disconnect/reconnect + CDP-native driver (based on NoDriver) + optional PyAutoGUI CAPTCHA solving
> **What is verified:** `seleniumbase/undetected/` ships `patcher.py`, `cdp.py` and a full `cdp_driver/` package; 216 Python files with `cdp` in their path across the tree, 200 of them under `examples/cdp_mode/`; an in-tree MCP server (`mcp_servers/server.py`) wraps Pure CDP Mode (**Tier A**)
> **Anti-bot service claims:** the README demonstrates a Cloudflare challenge page via a runnable example script (`examples/cdp_mode/raw_gitlab.py`, `README.md:144`) and a Turnstile on a login page (`raw_cdp_planetmc.py`, `README.md:70`) rather than publishing a coverage grid (**Tier B**)
> **Maintenance:** **4.60.5** (2026-12-24); 11 releases since 4.58.2 (2026-11-19): 4.58.3 (2026-11-21), 4.58.4 (2026-11-24), 4.59.0 and 4.59.1 (2026-11-25), 4.59.2 (2026-11-29), 4.60.0 and 4.60.1 (2026-12-07), 4.60.2 (2026-12-11), 4.60.3 (2026-12-16), 4.60.4 (2026-12-19), 4.60.5 (2026-12-24). 13.4k stars, 1,616 forks, 33 contributors, 12 open issues, last push 2026-12-24. MIT.
> **Verified:** 2026-12-27 against `seleniumbase/SeleniumBase` @ `3b7e6dd` (the v4.60.5 tag; 152 commits after the 2026-11-20 read of `11f3610`).

---

## Overview

SeleniumBase is a comprehensive Python framework built on Selenium 4.x that combines browser automation, E2E testing, web crawling/scraping, and anti-bot bypass. It provides two automation transports: **UC Mode** (Undetected-Chromedriver Mode) and **CDP Mode** (a CDP-native driver derived from NoDriver), the latter being the project's documented path for stealth work.

The README headline at `3b7e6dd` reads **"All-in-one Browser Automation Framework: Web Crawling / Testing / Scraping / Stealth"** (`README.md:13`). The intro calls SeleniumBase "a complete framework for browser automation and testing" that "Includes stealth options" (`README.md:60`), and describes CDP Mode as "the successor to plain UC Mode" that "can bypass bot-detection, handle CAPTCHAs" (`README.md:62`, **Tier B**). The agent playbook `SKILLS.md` recommends CDP Mode "for maximum stealth" (line 139) and describes UC Mode alone as the older path. UC Mode is still present and is the on-ramp that launches and patches the browser; under `SB(uc=True)`, `sb.open(url)` calls `activate_cdp_mode(url)` instead of navigating through chromedriver (`fixtures/base_case.py:235-247`, **Tier A**). The newer **Stealthy Playwright Mode** attaches Playwright to the same CDP-driven browser.

Since 4.53.0 the tree also ships an **MCP server** (`mcp_servers/server.py`, 2,056 lines; console script `seleniumbase-mcp`, installed with the `[mcp]` extra) that exposes Pure CDP Mode (`sb_cdp.Chrome`) as 24 MCP tools, including `solve_captcha`. It holds one global browser session, and `start_browser(headless=None)` resolves to headless on Linux and headed on Windows and macOS (`server.py:210-217`); its README notes that headless mode may be less stealthy (`mcp_servers/README.md:19`) (**Tier A**). Since 4.60.0 the `seleniumbase` / `sbase` command starts this MCP server instead of the CLI whenever the `UV` environment variable is set, as it is under `uvx` and `uv run`; if `mcp` cannot be imported, it first installs `mcp` with `uv pip install`, without a version pin (`console_scripts/run.py:894-924`, **Tier A**).

4.55.1 added an opt-in **Fast Mode** (`SB(fast=True)`, `--fast` for pytest and behave; default off; `plugins/sb_manager.py:136`, `plugins/pytest_plugin.py:872-880`). When it is set, the `sb_cdp` wrappers skip the fixed 0.2 s `page.wait` after clicks, the 0.05 s wait after scrolls, and the `CDP_MODE_OPEN_WAIT` sleep after `open()` (`core/sb_cdp.py:47-53`, `core/browser_launcher.py:485-491`). The option text describes it as running "at full speed" and says it "may impact stealth" (**Tier B**). It does not change the per-event pauses inside `cdp_driver/element.py`; only `fast_type()` / `fast_keys()` skip those (**Tier A**). Since 4.58.0 Fast Mode also changes the launch command line: UC Mode and CDP Mode keep Chromium's IPC flooding protection on, and add `--disable-ipc-flooding-protection` only when Fast Mode is set (`core/browser_launcher.py:2809-2812`, `cdp_driver/config.py:289-292`; the code comment calls the switch detectable, **Tier A**).

4.58.0 also added a **`no_tt`** option (`SB(no_tt=True)`, `--no-tt`; `plugins/sb_manager.py:130`, `plugins/pytest_plugin.py:1346-1359`). UC Mode and CDP Mode no longer pass `--test-type` unless a proxy is set; with a proxy they still pass it (it suppresses startup infobars) unless `no_tt` is set (`core/browser_launcher.py:2849-2863`, `cdp_driver/config.py:275-284`, **Tier A**). The option help says `--test-type` "is detectable, however very few sites are currenly trying to detect it" (**Tier B**).

**Headless CDP Mode** was reworked between 4.59.0 and 4.60.5. When a headless Pure CDP Mode browser reports a `Headless` user agent, `cdp_util.start()` quits it and launches it again with a cleaned `--user-agent` (`cdp_driver/cdp_util.py:740-775`). The window is 1440x1056 (`config/settings.py`). On navigation, the driver sets a 1920x1080 virtual screen (Chrome 142 and later per the code comment; older versions get a viewport override), sets the notification permission to "prompt" (`cdp_driver/browser.py:534-576`), and sends User-Agent Client Hints metadata with the user-agent override (`cdp_driver/connection.py:379-548, 600-639`). The metadata builder has a fixed GREASE brand (`Not/A)Brand`, version 8). It recognises a Chrome user agent only when the browser's executable path contains "google"; for other Chromium builds whose user agent carries only a `Chrome/` token it matches no brand (**Tier A**, not run). The 4.59.0 release notes say headless CDP Mode "now has all the stealth of headed CDP Mode" (**Tier B**), while `SKILLS.md:141` still advises running headed when investigating detection because headless "can change your fingerprint".

**Automatic CAPTCHA attempts:** since 4.60.4 every CDP Mode page load checks the page title. If it contains `...` or `…`, as a "Just a moment..." interstitial does, and still does after about 0.65 to 1 s, `solve_captcha()` runs without being called (`cdp_driver/tab.py:393-412`, `cdp_driver/browser.py:736-758`, `core/sb_cdp.py:183-200, 4089-4104`). The check is on any title with an ellipsis, not only challenge pages, and no option to turn it off was located. `solve_captcha()` does nothing when it recognises no CAPTCHA (**Tier A**).

**Chromium sandbox on Linux:** since 4.60.4 CDP Mode always passes `--no-sandbox` on Linux, and its `sandbox=True` default no longer has an effect there (`cdp_driver/config.py:367-368`). Before that, it did so only when running as root or with `sandbox=False`. The UC Mode launcher passes `--no-sandbox` on Linux as well (`core/browser_launcher.py:2697-2701`). On Windows and macOS neither stealth mode adds it by default (**Tier A**).

## Technical summary

| Property | Verified state |
|---|---|
| **Automation transports** | Two: patched ChromeDriver (UC Mode, `undetected/patcher.py`) and a CDP-native driver derived from nodriver (`undetected/cdp_driver/`; protocol bindings come from the external `mycdp` package, `setup.py:180`). 216 Python files with `cdp` in their path. **Tier A** |
| **ChromeDriver marker removal** | `window.cdc_*` / `$cdc_*` injection sites overwritten with equal-length whitespace; call-function cache name randomised (`undetected/patcher.py:212-248`). `Chrome.get()` additionally collects window properties matching `^[a-z]{3}_[a-z]{22}_` and registers a `Page.addScriptToEvaluateOnNewDocument` script that deletes them (`undetected/__init__.py:381-439`). **Tier A** |
| **`Runtime.enable` tell** | No `Runtime.enable` call and no `Runtime` event handler located in the SeleniumBase tree (0 matches; a control search for `runtime` matches six files under `undetected/`). The CDP bindings come from the external `mycdp` package and the protocol traffic was not observed. CDP Mode attaches no WebDriver, but no explicit countermeasure was found. **Tier D** |
| **Input simulation** | UC-Mode PyAutoGUI methods move with `pyautogui.moveTo(x, y, 0.25, pyautogui.easeOutQuad)` and then click (`browser_launcher.py:1265-1292`; CDP-Mode equivalent `sb_cdp.py:2380-2408`, 0.27 s). CDP-Mode `click()` sends `Input.dispatchMouseEvent` events — one `mouseMoved` to the element centre, then press and release at the centre ±0.875 px with randomised 3.6–4.6 ms and 15–16 ms pauses (`cdp_driver/element.py:498-583`) — and falls back to a JS `el.click()` (`element.py:369-399`). Typing goes through `Input.dispatchKeyEvent` (rawKeyDown/char/keyUp on Windows and macOS, `char` events only on Linux, `element.py:850-867`). Since 4.58.0 the rawKeyDown/char/keyUp path brackets uppercase letters and shifted symbols with a `Shift` keydown and keyUp and sets the Shift modifier and the unshifted key text on each event (`element.py:877-1017`); the Linux `char` path is unchanged. `press_keys()` adds 40–49 ms per key, and `fast_type()` / `fast_keys()` (added between 4.51.12 and 4.54.13) remove the pauses (`element.py:824-1019`). The `sb_cdp` click wrappers then wait a fixed 0.2 s unless Fast Mode is set. **No mouse-motion model** beyond the single eased move — `rg -i 'bezier|trajector|jitter'` over the whole tree returns 0 matches. **Tier A** |
| **Fingerprint spoofing** | None implemented at the engine level; stealth is protocol- and driver-level. CDP Mode can apply timezone, locale, user-agent, platform and geolocation overrides over CDP (`cdp_driver/browser.py:459-479, 524-525`). Since 4.59.x user-agent overrides also carry Client Hints metadata (`cdp_driver/connection.py:379-548`), and headless mode removes the `Headless` token from the user agent and sets a 1920x1080 virtual screen (see Overview). No canvas, WebGL, audio or hardware-property rewriting code was located (a search for those terms hits only the `--enable-3d-apis` / `--use-angle=swiftshader-webgl` launch options and their help text, recorder JS, and `base_case.py` canvas-drawing test helpers). **Tier A** |
| **CDP Mode launch flags** | Chrome is started directly, not through chromedriver, with the `Config` default arguments (`cdp_driver/config.py:229-266`) and a `--disable-features=` list that includes `IsolateOrigins` and `site-per-process` (`:340-347`). 4.60.5 took `UserAgentClientHint`, `WebRtcHideLocalIpsWithMdns`, `WebAuthentication`, `PasskeyAuth` and `PrivacySandboxSettings4` off that list for UC and CDP Mode, so those Chromium features keep their defaults, and dropped the `--disable-auto-reload`, `--animation-duration-scale=0` and `--wm-window-animations-disabled` switches. Since 4.58.0 `--test-type` is added only when a proxy is set and `no_tt` is not (never for Brave, `:275-284`), `--disable-infobars` is added for Chrome for Testing (`:267-274`), and `--disable-ipc-flooding-protection` only in Fast Mode (`:289-292`); `--headless=new` when headless (`:361-362`); `--no-sandbox` always on Linux (`:367-368`); `--ignore-certificate-errors` when a proxy is set (`:353-356`). The temporary profile sets the WebRTC policy to `disable_non_proxied_udp` (`:435-438`). The UC-Mode launcher applies the same `--test-type`, infobar and IPC-flooding rules (`core/browser_launcher.py:2809-2812, 2847-2863`). It passes `--disable-popup-blocking` again since 4.60.3 unless the new `enable_popup_blocking` option (`--epb`) is set (`:2880-2885`). No `--enable-automation` argument; `--disable-blink-features=AutomationControlled` appears once in the tree, in the Edge WebDriver branch (`core/browser_launcher.py:4601-4603`). **Tier A** |
| **CAPTCHA handling** | Click-based solving for Turnstile, reCAPTCHA, DataDome slider, Friendly Captcha, Incapsula hCaptcha (`sb_cdp.py:2763-2784`); the async `cdp_driver` `Tab.solve_captcha()` handles four of the five, without the DataDome slider (`cdp_driver/tab.py:1755`). That async solver runs automatically on page loads whose title contains an ellipsis (since 4.60.4). **Tier A** that the code paths exist |
| **Engine coverage** | Chromium only for stealth features |
| **Test integration** | pytest and unittest — the only one of the ten tracked tools providing this |
| **MCP server** | `mcp_servers/server.py`: 24 `@mcp.tool` functions over Pure CDP Mode, stdio transport; `seleniumbase-mcp` console script (`setup.py:348`), `[mcp]` extra. **Tier A** |
| **Project state** | 33 contributors, 12 open issues, 13,350 stars, 1,616 forks, last push 2026-12-24; 4.60.5 released 2026-12-24 |

Claim scope: the project publishes runnable example scripts against named protected
sites rather than a coverage grid. Script existence is verifiable (**Tier A**); outcomes
are not published as measurements.

> **Note on this analysis:** claims below were verified against the SeleniumBase source
> at commit `3b7e6dd` (2026-12-24, v4.60.5). Code excerpts were re-read at that commit,
> and line numbers refer to it; file paths are given so you can check them yourself.

---

## How It Works - Technical Deep Dive

SeleniumBase's stealth is delivered by two cooperating layers plus an optional CAPTCHA layer:

1. **UC Mode** — patches ChromeDriver, launches Chrome, and uses a disconnect/reconnect trick so the browser looks driver-free during detection.
2. **CDP Mode** — a CDP-native driver (a fork based on `ultrafunkamsterdam/nodriver`) that drives Chrome over the DevTools Protocol with **no WebDriver attached at all**. This is now the recommended "maximum stealth" path.
3. **PyAutoGUI CAPTCHA layer** (optional extra outside Linux) — OS-level mouse clicks for checkbox-style CAPTCHAs.

### UC Mode (Undetected-Chromedriver Mode)

UC Mode is based on the undetected-chromedriver project but with significant enhancements. It uses **three core techniques**:

### 1. ChromeDriver Binary Patching

The patcher modifies the chromedriver executable to remove the JavaScript that injects the `cdc_` markers websites scan for. The real implementation lives in `seleniumbase/undetected/patcher.py` (`Patcher.patch_exe`, lines 212–248). Rather than just renaming variables, it **overwrites the injected JS with whitespace** (same byte length, so the binary size is preserved) and randomizes the call-function cache name:

```python
# seleniumbase/undetected/patcher.py  (Patcher.patch_exe)
def gen_js_whitespaces(match):
    return b"\n" * len(match.group())          # blank out the injected JS

with io.open(self.executable_path, "r+b") as fh:
    file_bin = fh.read()
    # 1) Neutralize:  window.cdc_<22chars>_(Array|Promise|...) = window.(Array|...)
    file_bin = re.sub(
        b"window\\.cdc_[a-zA-Z0-9]{22}_"
        b"(Array|Promise|Symbol|Object|Proxy|JSON|Window) "
        b"= window\\.(Array|Promise|Symbol|Object|Proxy|JSON|Window);",
        gen_js_whitespaces, file_bin,
    )
    # 2) Neutralize the "|| ..." fallback form as well
    file_bin = re.sub(
        b"window\\.cdc_[a-zA-Z0-9]{22}_"
        b"(Array|Promise|Symbol|Object|Proxy|JSON|Window) \\|\\|",
        gen_js_whitespaces, file_bin,
    )
    # 3) Randomize the '$cdc_<22chars>_' call-function cache name
    file_bin = re.sub(b"'\\$cdc_[a-zA-Z0-9]{22}_';",
                      gen_call_function_js_cache_name, file_bin)
    fh.seek(0)
    fh.write(file_bin)
```

**Why it works:** Websites scan for the `window.cdc_*` / `$cdc_*` markers that chromedriver injects. UC Mode blanks out the injecting JS (replacing it with equal-length whitespace) and randomizes the cache-key name, so detection scripts can't find the markers. `is_binary_patched()` checks for the literal `window.cdc_adoQpoasnfa76pfcZLmcfl_` string to decide whether a re-patch is needed.

### 2. Browser-First Launch Strategy

The launch ordering:

```
Normal Selenium Flow (Detectable):
┌──────────────┐     launches      ┌─────────────┐
│ chromedriver │ ─────────────────→│   Chrome    │
└──────────────┘                   └─────────────┘
     ↑ Bot signatures visible from start

UC Mode Flow (Stealthy):
┌─────────────┐   starts first    ┌─────────────┐
│   Chrome    │ ←─────────────────│  UC Mode    │
└─────────────┘                   └─────────────┘
       ↓ Running clean
┌──────────────┐   connects after  ┌─────────────┐
│ chromedriver │ ─────────────────→│   Chrome    │
└──────────────┘                   └─────────────┘
     ↑ Connects to already-running browser (patched)
```

**Why it works:** Normal Selenium launches Chrome *through* chromedriver, which injects detectable artifacts from the start. UC Mode launches a patched, standalone Chrome and connects afterward, so the browser appears clean during page load.

### 3. Disconnect/Reconnect Mechanism

The signature UC Mode technique — disconnect chromedriver during sensitive moments. The real logic is in `seleniumbase/core/browser_launcher.py` (`uc_open_with_reconnect`, line 611). Note it navigates by opening the URL in a **new tab via `window.open`** while disconnected, then reconnects and switches to that tab:

```python
# seleniumbase/core/browser_launcher.py  (uc_open_with_reconnect, abridged)
if url.startswith("http:") or url.startswith("https:"):
    script = 'window.open("%s","_blank");' % url
    if not hasattr(driver, "cdp_base"):
        driver.execute_script(script)     # open target in a new tab
        time.sleep(0.05)
        driver.close()                    # close the blank origin tab
    else:
        driver.cdp.open(url)              # CDP Mode already active
    if reconnect_time == "disconnect":
        driver.disconnect()               # stay disconnected
        time.sleep(0.008)
    else:
        driver.reconnect(reconnect_time)  # disconnect, wait, reconnect
        time.sleep(0.004)
        page_actions.switch_to_window(
            driver, driver.window_handles[-1], 2
        )
```

The function also short-circuits in two cases: when CDP Mode is already active it calls `driver.cdp.get(url)` instead (`browser_launcher.py:627-630`), and for Opera and Comet it activates CDP Mode rather than reconnecting (`:613-625`).

The `reconnect()` / `disconnect()` / `connect()` primitives live in `seleniumbase/undetected/__init__.py` (`reconnect` line 480, `disconnect` line 532, `connect` lines 549–592). `reconnect(timeout)` (default `0.1` s) stops the chromedriver service, sleeps for `timeout`, then restarts it — so during the wait window the page runs with no WebDriver connection attached.

```python
# High-level SB API (aliases of the above):
sb.uc_open_with_reconnect(url, reconnect_time=4)   # open + reconnect after N sec
sb.uc_open_with_disconnect(url, timeout)           # open + stay disconnected
sb.disconnect(); sb.connect(); sb.reconnect(timeout)
sb.uc_click(selector)                              # click while disconnected
```

**Why it works:** Bot detection scripts check for chromedriver's presence during page load and interactions. By disconnecting during those moments, the browser appears as a normal user session.

### 4. CDP Mode (the recommended maximum-stealth path)

CDP Mode drives Chrome purely over the Chrome DevTools Protocol with **no WebDriver connected**. Its driver is a fork **"based on NoDriver"** (`seleniumbase/undetected/cdp_driver/`; the docstring on line 1 of `cdp_util.py` and `browser.py` says so), i.e. derived from `ultrafunkamsterdam/nodriver`. The high-level wrapper is `seleniumbase/core/sb_cdp.py` (4,105 lines; class `CDPMethods` has 277 methods, 217 of them public, after 4.59.0 added `get_numeric_text()`) and the entry class is `sb_cdp.Chrome` (`sb_cdp.py:4062`).

```python
# seleniumbase/fixtures/base_case.py  (activate_cdp_mode)  and
# seleniumbase/core/browser_launcher.py (uc_open_with_cdp_mode)
sb.activate_cdp_mode(url)   # disconnect WebDriver, drive Chrome over CDP only
```

Under the hood, `uc_open_with_cdp_mode` calls `driver.disconnect()`, reads the browser's CDP endpoint, spins up an asyncio event loop, and connects the NoDriver-based `cdp_driver` to the running browser. From then on all interaction goes through CDP:

```python
sb.cdp.open(url)
sb.cdp.click(selector)
sb.cdp.type(selector, text)
sb.cdp.get_text(selector)
sb.cdp.gui_click_element(selector)   # OS-level click via PyAutoGUI
sb.cdp.scroll_down()
```

**CDP Mode advantages:**
- No WebDriver session attached (the chromedriver service is stopped on entry from UC Mode, and Pure CDP Mode never starts one)
- Can be entered from UC Mode mid-session (`sb.activate_cdp_mode()`)
- A "Pure CDP Mode" entry point (`from seleniumbase import sb_cdp; sb = sb_cdp.Chrome()`) runs CDP-only without ever starting a SeleniumBase test/WebDriver session
- The project documents it as the path for heavily protected sites (**Tier B**)

### 5. Stealthy Playwright Mode

Added in the 4.5x line: **Stealthy Playwright Mode** (`examples/cdp_mode/playwright/`). It is a subset of CDP Mode where **Playwright attaches to the SeleniumBase-launched stealth browser** via the remote-debugging URL using Playwright's `connect_over_cdp()`. This lets Playwright scripts inherit SeleniumBase's stealth and CAPTCHA-solving while using Playwright's own API.

```python
# examples/cdp_mode/playwright/ (sync format)
from playwright.sync_api import sync_playwright
from seleniumbase import sb_cdp

sb = sb_cdp.Chrome()                      # launch stealthy browser
endpoint_url = sb.get_endpoint_url()      # its CDP endpoint
with sync_playwright() as playwright:
    browser = playwright.chromium.connect_over_cdp(endpoint_url)
    # ...drive with Playwright APIs, backed by SeleniumBase stealth...
```

It ships in three formats: `sb_cdp` "sync", `SB()` "nested sync", and `cdp_driver` "async". Because it attaches to the system Chrome that SeleniumBase already launched (`channel="chrome"` style), you can **skip the large `playwright install` browser download** entirely.

### 6. PyAutoGUI Integration for CAPTCHAs

For checkbox-style CAPTCHAs, UC/CDP Mode can use PyAutoGUI to click at the OS level, outside the browser context. PyAutoGUI is in `install_requires` on Linux (`setup.py:229`) and an **optional extra** on other platforms (`pip install seleniumbase[pyautogui]`, `setup.py:308-310`); `install_pyautogui_if_missing()` also installs it on first use (`browser_launcher.py:1177`). The click-solving methods are in `seleniumbase/core/browser_launcher.py` and `seleniumbase/core/sb_cdp.py`:

```python
# UC Mode (WebDriver) side — browser_launcher.py
sb.uc_gui_click_captcha()     # auto-detect + click (Turnstile / reCAPTCHA)
sb.uc_gui_click_cf()          # Cloudflare Turnstile checkbox
sb.uc_gui_click_rc()          # Google reCAPTCHA checkbox
sb.uc_gui_handle_captcha()    # auto-detect CF vs reCAPTCHA and handle

# CDP Mode side — sb_cdp.py
sb.cdp.solve_captcha()        # click-solve via CDP (alias: click_captcha())
sb.cdp.gui_click_captcha()    # click-solve via PyAutoGUI
```

The dispatcher `sb_cdp.__click_captcha()` (`sb_cdp.py:2763-2784`) inspects the page source and routes to the correct handler. At `3b7e6dd` it recognizes **five** CAPTCHA situations (detectors at `sb_cdp.py:2506-2573`). Since 4.58.0 the DataDome detector and slider handler match the `geo.captcha-delivery.com` captcha/interstitial iframe anywhere in the page (`sb_cdp.py:2533-2542, 2623-2629`). 4.60.3 narrowed one Turnstile selector to `[data-testid*="challenge-"] div:not([class])` (`sb_cdp.py:2799-2802`), and 4.60.4 made CDP Mode page loads call the solver automatically (see Overview):

- Cloudflare Turnstile (`_on_a_cf_turnstile_page`)
- Google reCAPTCHA (`_on_a_g_recaptcha_page`)
- Incapsula/Imperva hCaptcha (`_on_an_incapsula_hcaptcha_page`)
- DataDome slider CAPTCHA (`_on_a_datadome_slider_page` → `__gui_slide_datadome_captcha`)
- Friendly Captcha (`_on_a_friendly_captcha_page`)

```python
# seleniumbase/core/sb_cdp.py  (__click_captcha dispatcher)
if self._on_a_cf_turnstile_page(source):      pass          # -> Turnstile click
elif self._on_a_g_recaptcha_page(source):     ... recaptcha
elif self._on_an_incapsula_hcaptcha_page():   ... incapsula hcaptcha
elif self._on_a_datadome_slider_page():       ... datadome slider
elif self._on_a_friendly_captcha_page():      ... friendly captcha
```

**Mechanism:** `gui_click_captcha()` issues OS-level mouse events through PyAutoGUI, outside the browser process. `solve_captcha()` / `click_captcha()` run the same dispatcher with `use_cdp=True`, which sends the click as a CDP `click_with_offset()` instead (`sb_cdp.py:2752-2761`); the Incapsula hCaptcha branch always uses the CDP click (`sb_cdp.py:2653-2700`), and the DataDome slider branch always uses a PyAutoGUI drag (`gui_drag_drop_points`) after reading the slider geometry from the captcha iframe URL opened in a new tab (`sb_cdp.py:2623-2651`). The Turnstile branch first rewrites `center` / `right` alignment in page `class` and `style` attributes to `left` through `page.evaluate()` so that the click offset is predictable (`sb_cdp.py:2839-2920`). Note: these are **click/slide solvers** for the "prove you're human" checkbox/slider widgets — they are not image-recognition solvers. The PyAutoGUI paths, including the DataDome slider, need a real or virtual display (see limitations); the CDP-click paths contain no PyAutoGUI call.

---

## Architecture

```
SeleniumBase Stealth Stack (v4.60.x):
┌─────────────────────────────────────────────┐
│  Your Code                                   │
│  SB(uc=True) / sb_cdp.Chrome() / sb.cdp.*    │
├─────────────────────────────────────────────┤
│  UC Mode Layer  (browser_launcher.py)        │
│  - ChromeDriver binary patching (cdc_ blank) │
│  - Browser-first launch                      │
│  - disconnect / reconnect / connect          │
├─────────────────────────────────────────────┤
│  CDP Mode Layer  (undetected/cdp_driver/,    │
│                   core/sb_cdp.py)            │
│  - CDP-native driver, based on NoDriver      │
│  - WebDriver fully disconnected              │
│  - asyncio event loop over DevTools Protocol │
│  ├─ Stealthy Playwright Mode                 │
│  │  (Playwright connect_over_cdp)            │
├─────────────────────────────────────────────┤
│  PyAutoGUI Layer (non-Linux extra)           │
│  - OS-level mouse/keyboard for CAPTCHAs      │
│  - Turnstile / reCAPTCHA / DataDome slider / │
│    Friendly Captcha / Incapsula hCaptcha     │
├─────────────────────────────────────────────┤
│  Patched ChromeDriver (UC entry only)        │
│  - cdc_ injection blanked out                │
├─────────────────────────────────────────────┤
│  Chrome / Chromium (also Brave, Edge, Opera) │
│  - Launched independently, connected after   │
└─────────────────────────────────────────────┘
```

---

## Key Methods Reference

### UC Mode Methods (WebDriver, `browser_launcher.py`)
```python
sb.uc_open_with_reconnect(url, reconnect_time=4)   # open + reconnect after N sec
sb.uc_open_with_disconnect(url, timeout)           # open + stay disconnected
sb.uc_click(selector)                              # click while disconnected
sb.uc_gui_click_captcha()                          # PyAutoGUI click (auto-detect)
sb.uc_gui_click_cf()  /  sb.uc_gui_click_rc()      # Turnstile / reCAPTCHA
sb.uc_gui_handle_captcha()                         # auto-detect CF vs reCAPTCHA
sb.disconnect(); sb.connect(); sb.reconnect(timeout)
```

### CDP Mode Methods (`sb_cdp.py`, 277 methods in `CDPMethods`, 217 public)
```python
sb.activate_cdp_mode(url)          # switch from UC/WebDriver into CDP Mode
sb.cdp.open(url)
sb.cdp.click(selector)
sb.cdp.type(selector, text)
sb.cdp.get_text(selector)
sb.cdp.gui_click_element(selector) # OS-level click
sb.cdp.solve_captcha()             # click-solve (alias: click_captcha)
sb.cdp.gui_click_captcha()         # click-solve via PyAutoGUI
sb.cdp.get_endpoint_url()          # for Stealthy Playwright attach
```

---

## Targets the project ships examples for

> **This is not a list of confirmed bypasses.** It is a list of protected sites the
> project ships runnable example scripts against — which is a stronger form of evidence
> than a ✅ grid (the file paths are verifiable, and you can run them yourself) but
> weaker than a benchmark. Whether any given script still passes today depends on the
> site's current configuration and your IP. Nothing here was executed. **Tier B.**

Most stealth examples live under `examples/cdp_mode/` (Pure CDP Mode; 200 `.py` files including the subdirectory) and `examples/cdp_mode/playwright/` (Stealthy Playwright; 37 `.py` files). Protection labels follow the project's own example headings (`examples/cdp_mode/ReadMe.md:182, 227, 278, 326`; for Walmart the heading reads Akamai with PerimeterX):

| Service | Protection Type | Example File (verified present) |
|---------|-----------------|---------------------------------|
| Cloudflare (WAF + Turnstile) | WAF + Turnstile | `examples/verify_undetected.py`, `examples/cdp_mode/raw_cdp_turnstile.py`, `raw_cdp_gitlab.py`, `raw_planetmc.py`, `raw_cdp_planetmc.py`, `raw_cdp_cloudflare.py` (Cloudflare sign-up page, prints the `cf_clearance` cookie; added in 4.56.2) |
| Imperva/Incapsula | WAF + invisible reCAPTCHA (per the project heading) | `examples/cdp_mode/raw_pokemon.py` |
| DataDome | Behavioral + slider CAPTCHA | `examples/cdp_mode/raw_bestwestern.py`, `raw_antibot.py` |
| Kasada | Advanced bot management | `examples/cdp_mode/raw_hyatt.py`, `raw_cdp_hyatt.py` |
| PerimeterX / general anti-bot | Behavioral / AI detection | `examples/cdp_mode/raw_walmart.py`, `raw_cdp_walmart.py` |
| Google reCAPTCHA | Invisible / checkbox challenges | `examples/cdp_mode/raw_cdp_recaptcha.py` |
| Bing CAPTCHA | Challenge page | `examples/cdp_mode/raw_cdp_bing_cap.py` (added in 4.55.0) |
| Fingerprint / bot-detection probes | Fingerprint & automation checks | `examples/cdp_mode/raw_browserscan.py`, `raw_cdp_sannysoft.py`, `raw_cdp_fingerprint.py`, `raw_cdp_pixelscan.py`, `raw_cdp_clearcote.py` and `raw_clearcote.py` (Clearcote audit page; the UC + CDP variant added in 4.58.0), `playwright/raw_stealth_sync.py` (BrowserScan, Sannysoft and a Turnstile in one Stealthy Playwright script; added in 4.56.2); added since 4.58.2: `raw_cdp_creepjs.py`, `raw_cdp_device_scan.py`, `raw_cdp_fp_scan.py`, `raw_cdp_webrtc.py`, `raw_client_hints.py` |

**Real-world sites demonstrated (current examples):** GitLab, Planet Minecraft, LinkedIn, Bing, Pokemon.com, Hyatt.com, BestWestern.com, Walmart.com, Nike, Nordstrom, SeatGeek, Indeed, Idealista, Reddit, Amazon, Petco, Yelp, NET-A-PORTER, Ticketmaster (`raw_ticketmaster.py`, added in 4.56.3), Rastreator (`raw_cdp_rastreator.py`, added in 4.58.0), and, added since 4.58.2, eBay, Adidas, United, Rightmove and Trader Joe's, plus dedicated fingerprint/bot-detection test-site scripts (BrowserScan, Sannysoft, Pixelscan). *(Note: the older top-level `raw_bing.py` referenced in prior docs is no longer present; Bing CAPTCHA examples live under `examples/cdp_mode/playwright/raw_bing_cap_*.py` and, since 4.55.0, `examples/cdp_mode/raw_cdp_bing_cap.py`.)*

---

## Usage Examples

### Basic UC Mode
```python
from seleniumbase import SB

with SB(uc=True, test=True) as sb:
    sb.uc_open_with_reconnect("https://cloudflare-protected-site.com", 4)
    sb.uc_gui_click_captcha()  # click-solves Turnstile / reCAPTCHA checkbox
    sb.assert_text("Success")
```

### Pure CDP Mode (recommended for maximum stealth)
```python
from seleniumbase import sb_cdp

sb = sb_cdp.Chrome("https://heavily-protected-site.com")
sb.sleep(2)
sb.solve_captcha()            # click-solve if a challenge appears
sb.click("button.submit")
sb.type("input#email", "user@example.com")
```

### UC → CDP hybrid
```python
from seleniumbase import SB

with SB(uc=True, test=True) as sb:
    sb.activate_cdp_mode("https://site.com")   # enter CDP Mode with the URL
    sb.sleep(2)
    sb.cdp.click("#login")
    sb.cdp.type("#email", "test@example.com")
```

### Stealthy Playwright Mode
```python
from playwright.sync_api import sync_playwright
from seleniumbase import sb_cdp

sb = sb_cdp.Chrome()
endpoint_url = sb.get_endpoint_url()
with sync_playwright() as p:
    browser = p.chromium.connect_over_cdp(endpoint_url)
    page = browser.contexts[0].pages[0]
    page.goto("https://site.com")     # Playwright API, SeleniumBase stealth
```

### UC Mode with Proxy
```python
with SB(uc=True, proxy="user:pass@host:port", incognito=True) as sb:
    sb.uc_open_with_reconnect("https://target.com", 4)
```
*(`socks5h://` proxies are also supported, without auth, so DNS resolves through the proxy.)*

---

## Important Limitations

### 1. UC Mode + Headless = Detectable
The UC Mode guide says UC Mode "may be detectable in headless mode" (`help_docs/uc_mode.md:224`, **Tier B**). The headless changes in 4.59.0 to 4.60.5 are in the CDP driver (see Overview), not in UC Mode's chromedriver path. On Linux the guide recommends a virtual display instead:
```python
# DON'T — detectable
with SB(uc=True, headless=True) as sb: ...

# DO (Linux) — xvfb virtual display (SB() turns it on by default for UC Mode when headed/headless are unset: plugins/sb_manager.py:834-844; its default size is 1920x1080 since 4.59.0, was 1366x768)
with SB(uc=True, xvfb=True) as sb: ...
```
`xvfb=True` is also **required for PyAutoGUI** CAPTCHA methods on headless Linux, since PyAutoGUI needs a display.

### 2. Reconnect Overhead
Each reconnect adds latency (chromedriver service stop/start plus the reconnect wait window). The framework's default `reconnect_time` is `constants.UC.RECONNECT_TIME = 2` seconds (`fixtures/constants.py:369`; 2.4 s before 4.55.1); the examples above pass `4` to let detection scripts finish. Each CDP-Mode `open()` of a non-`about:`/`data:`/`chrome:` URL sleeps `CDP_MODE_OPEN_WAIT = 0.6` s, plus `EXTRA_WINDOWS_WAIT = 0.2` s on Windows (`:370-371`; 0.9 s and 0.3 s before 4.55.1), unless Fast Mode is set.
```
Standard Selenium: Baseline (1x speed)
UC Mode:  slower  (reconnect / disconnect wait windows)
CDP Mode: adds asyncio/CDP round-trip overhead
```
*(Exact slowdown factors are workload-dependent and not benchmarked here — treat "2–5x" style figures as unverified rough guidance, not a measured claim.)*

### 3. PyAutoGUI Requirement (extra, or Linux dependency)
Click-based CAPTCHA handling that uses PyAutoGUI requires the package plus a real display:
```bash
pip install seleniumbase[pyautogui]     # extra on Windows/macOS; already in install_requires on Linux
# + display server on Linux (xvfb)
```

### 4. Chromium-only stealth
UC Mode / CDP Mode stealth targets Chromium-family browsers (Chrome, Chromium, Chrome for Testing, Brave, Edge, Opera, Comet; `cdp_driver/cdp_util.py:655-685`; Comet is not supported on Linux, `core/detect_b_ver.py:224`). There is no Firefox stealth path. Edge is routed to Pure CDP Mode: `activate_cdp_mode()` from a non-UC Edge driver raises and points to `sb_cdp.Chrome(url, browser="edge")` (`fixtures/base_case.py:5161-5170`).

### 5. These are click-solvers, not image solvers
`solve_captcha()` / `uc_gui_click_captcha()` click checkboxes or slide sliders to pass challenges that only require "prove you're human." They do not recognize images or read distorted text; hard interactive challenges (image grids) are not solved.

---

## Pros and Cons

### Advantages

| Advantage | Details |
|-----------|---------|
| **Anti-bot example scripts** | Runnable examples against named protected sites (project-labelled; outcomes not measured here, **Tier B**) |
| **Multiple Stealth Modes** | UC Mode, CDP Mode (NoDriver-based), Stealthy Playwright Mode |
| **Built-in CAPTCHA click-solving** | Turnstile, reCAPTCHA, DataDome slider, Friendly Captcha, Incapsula hCaptcha |
| **Complete Testing Framework** | pytest / unittest / behave (BDD) integration, Recorder, Dashboard |
| **Example scripts** | 455 `.py` files under `examples/`, 200 of them under `examples/cdp_mode/` (**Tier A** counts) |
| **Release cadence** | v4.60.5 (2026-12-24); 11 releases between 2026-11-21 and 2026-12-24 |
| **MCP server** | `seleniumbase-mcp` exposes Pure CDP Mode as 24 tools (`mcp_servers/`) |
| **Deployment support** | CI/CD integrations, `Dockerfile`, S3 logging plugin, proxy (incl. socks5h) support. The bundled Selenium Grid commands and Selenium IDE converter were removed in 4.60.0 |
| **MIT licensed** | Fully open source |

### Limitations

| Limitation | Details |
|------------|---------|
| **Complexity** | Large learning curve due to feature breadth |
| **Performance** | UC/CDP Mode slower than plain Selenium (reconnect + CDP overhead) |
| **Headless Limitation** | UC Mode may be detectable in headless mode, per its guide; use xvfb on Linux |
| **No Chromium sandbox on Linux** | UC Mode and, since 4.60.4, CDP Mode always pass `--no-sandbox` on Linux (`cdp_driver/config.py:367-368`) |
| **Heavy Dependencies** | 58 distinct packages in `install_requires` (`selenium==4.55.0` at `setup.py:207`, trio, websockets, pytest, …); Python >=3.10 (`setup.py:166`) |
| **PyAutoGUI + display** | PyAutoGUI-based CAPTCHA clicking needs the package and a real/virtual display |
| **Chromium-Focused** | Stealth is Chromium-only; no Firefox stealth |

---

## Comparison with Alternatives

| Property | SeleniumBase | Patchright | Botasaurus | CloakBrowser |
|---|---|---|---|---|
| **Automation transports** | 2 (UC Mode, CDP Mode) | 1 (patched Playwright driver) | 1 (raw CDP) | 1 (patched Chromium + Playwright API) |
| **`Runtime.enable` tell** | Tier D — not located in source | isolated contexts, Console API disabled | no send in driver source (untested) | Tier D — not in wrapper README |
| **CAPTCHA click-solving** | Turnstile, reCAPTCHA, DataDome slider, Friendly Captcha, Incapsula hCaptcha | none | Cloudflare challenge only | none |
| **Mouse-motion model** | none (single eased move or CDP click, randomised pauses) | none | Bézier + Gaussian noise | `humanize` (Tier B) |
| **Engine-level fingerprint control** | none | none | none | C++ patches (Tier B) |
| **Test-framework integration** | pytest, unittest | none | none | none |
| **Languages** | Python | Python, Node, .NET | Python, Node | Python, Node, .NET |

---

## When to Use SeleniumBase

### Best For:
- Complex Chromium sites with **multiple anti-bot layers**
- Need **click/slide CAPTCHA handling** (Turnstile, reCAPTCHA, DataDome slider)
- Want a **complete testing framework** (pytest/behave, Recorder, Dashboard)
- Python preference with a large set of runnable example scripts (455 `.py` files under `examples/`)
- Want **Playwright's API with SeleniumBase stealth** (Stealthy Playwright Mode)
- Projects requiring **CI/CD integration**

### Not Ideal For:
- High-speed automation (millions of requests) — HTTP-tier tools are faster
- Simple scraping (overkill)
- When you need **true headless UC Mode** (detectable)
- Non-Python environments
- Firefox-based stealth (use a Firefox tool instead)

---

## Performance Characteristics

| Mode | WebDriver attached | Mechanism | Project's own description (Tier B) |
|---|---|---|---|
| Standard Selenium | yes | unmodified chromedriver | no stealth measures |
| UC Mode | yes, with disconnect/reconnect | `cdc_` markers overwritten in the chromedriver binary; browser-first launch | the earlier path; `help_docs/uc_mode.md:7` points to CDP Mode as its successor |
| CDP Mode (NoDriver-based) | **no** | driven over CDP with no WebDriver in the loop | "can bypass bot-detection, handle CAPTCHAs" (`README.md:62`); recommended "for maximum stealth" in `SKILLS.md:139` |
| Stealthy Playwright | **no** | CDP Mode stealth behind the Playwright API | "makes Playwright stealthy" (`README.md:62`) |

*(Relative speed here is qualitative; SeleniumBase publishes no hard throughput benchmarks and none are asserted in this analysis.)*

---

## Key Files (for source reading)

| Path | What it contains |
|------|------------------|
| `seleniumbase/__version__.py` | Version string (currently `4.60.5`) |
| `seleniumbase/undetected/patcher.py` | ChromeDriver `cdc_` binary patching |
| `seleniumbase/undetected/__init__.py` | `reconnect` / `disconnect` / `connect` primitives |
| `seleniumbase/core/browser_launcher.py` | `uc_open_with_reconnect`, `uc_open_with_disconnect`, `uc_click`, `uc_gui_click_*` |
| `seleniumbase/undetected/cdp_driver/` | CDP-native driver, "based on NoDriver" (`config.py`: Chrome launch arguments; `connection.py`: Client Hints metadata; `browser.py`: headless screen setup, automatic CAPTCHA check) |
| `seleniumbase/core/sb_cdp.py` | CDP Mode wrapper + `solve_captcha` dispatcher (277 methods in `CDPMethods`); Fast Mode checks |
| `seleniumbase/fixtures/base_case.py` | `activate_cdp_mode` and the SB API surface |
| `examples/cdp_mode/` | Pure CDP Mode example scripts (many `raw_*` scripts) |
| `examples/cdp_mode/playwright/` | Stealthy Playwright Mode examples |
| `mcp_servers/server.py` | MCP server over Pure CDP Mode (24 tools; `seleniumbase-mcp`) |

---

## Bottom Line

SeleniumBase covers a wider feature surface than any other tool compared here: two automation transports, a test framework, and CAPTCHA handling in one package. The 4.5x and 4.60 releases re-centred on **CDP Mode** (NoDriver-derived, WebDriver-free) as the project's documented stealth path, added **Stealthy Playwright Mode**, extended click-solving to Turnstile, reCAPTCHA, DataDome slider, Friendly Captcha, and Incapsula hCaptcha, and (from 4.53.0) added an in-tree MCP server over Pure CDP Mode. 4.58.0 trimmed two launch switches the project's own comments call detectable (`--test-type` without a proxy, `--disable-ipc-flooding-protection` outside Fast Mode) and added Shift key events to CDP typing on Windows and macOS. 4.59.0 to 4.60.5 reworked headless CDP Mode (user agent, Client Hints, virtual screen), made CDP Mode try its CAPTCHA solver automatically on titles with an ellipsis, and turned the Chromium sandbox off for CDP Mode on Linux.

**Applicability:** Chromium targets requiring interactive CAPTCHA handling, or projects that need automation and pytest/unittest integration in one dependency — the only one of the ten tracked tools providing the latter.

**Constraints:** Chromium only for stealth features. No engine-level fingerprint spoofing (Layer 2) and no TLS impersonation (Layer 4). No mouse-motion model: pointer input is a single move plus a click, dispatched over CDP or through PyAutoGUI, with randomised pauses. `Runtime.enable` handling is Tier D — not located in source. IP reputation remains outside the tool's control.

**Layers addressed:** 1 (driver markers), 3 (click timing), plus CAPTCHA handling · **Engine:** Chromium only · **Not addressed:** Layer 2 fingerprinting, Layer 4 TLS

---

## Resources

- [GitHub Repository](https://github.com/seleniumbase/SeleniumBase)
- [Documentation](https://seleniumbase.io/)
- [UC Mode Guide](https://github.com/seleniumbase/SeleniumBase/blob/master/help_docs/uc_mode.md)
- [CDP Mode Guide](https://github.com/seleniumbase/SeleniumBase/blob/master/examples/cdp_mode/ReadMe.md)
- [Stealthy Playwright Mode Guide](https://github.com/seleniumbase/SeleniumBase/blob/master/examples/cdp_mode/playwright/ReadMe.md)
- [CDP Mode Methods (Stealth API)](https://github.com/seleniumbase/SeleniumBase/blob/master/help_docs/cdp_mode_methods.md)
- [Discord Community](https://discord.gg/Edhgd7X)

*(Analysis verified against SeleniumBase v4.60.5, commit `3b7e6dd`, 2026-12-27, read from a clone inside the network-severed sandbox described in [METHODOLOGY.md](METHODOLOGY.md#source-handling).)*
