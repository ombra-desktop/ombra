<p align="center">
<img src="assets/logo.svg" width="72" height="72" alt="Ombra">
</p>

<h1 align="center">Ombra</h1>

<p align="center">
<a href="#install"><strong>Install</strong></a> ·
<a href="#quickstart">Quickstart</a> ·
<a href="#comparison">Comparison</a>
</p>

---

<h3 align="center">Fully open-source stealth Chromium with C++ source-level fingerprint controls and native humanized input.</h3>

<table><tr><td>
Not a bundle of launch flags and not JavaScript injection on top of the page. A real, fully open-source Chromium browser (<code>AGPL-3.0-only</code>) with fingerprint patches compiled into C++ source and humanized input running inside the browser process. Drop-in launch replacement for official Playwright and Puppeteer over local CDP — no license keys, no accounts, no session limits.
</td></tr></table>

- **Fully open source (`AGPL-3.0-only`)** — engine source, native input simulation, and SDKs are completely open with no sign-up, license keys, or session limits (optional Commercial License for closed-source products).
- **Source-level Chromium patches** — canvas, WebGL, WebGPU, audio, fonts, GPU, screen, CSS media queries, WebRTC without STUN leaks, TLS ClientHello, timezone, locale, and automation signal removal (`navigator.webdriver`, `Runtime.enable`, headless markers).
- **Native humanized input (`humanize=True`)** — pointer trajectories, aimed clicks, typing cadence with self-correction, and scroll physics run inside Chromium. The SDK returns a plain native `Browser` with no proxy wrappers.
- **Automatic install and verification** — SDK downloads a compatible build from GitHub Releases on first launch and verifies its Ed25519 signature and SHA-256 checksum.
- **Persistent profiles and safe proxy relay** — named profiles persist cookies, storage, and `seed` with cross-process locking; authenticated HTTP/HTTPS/SOCKS5 proxies run through a local loopback relay so credentials never appear in CLI arguments.

## Install

[View all releases](../../releases)

| Platform | Download | Run |
|----------|----------|-----|
| **Windows x64** | [Ombra-x64.7z](../../releases) | Run installer → launch Ombra |
| **Linux x64** | [Ombra-Linux-x64.run](../../releases) | `chmod +x` → run installer |
| **macOS Apple Silicon** | [Ombra-macOS-arm64.dmg](../../releases) | Open DMG → drag to Applications |

## Quickstart

**Python (Playwright):**

```python
from ombrabrowser import launch

browser = launch()
page = browser.new_page()
page.goto("https://example.com")
print(page.title())
browser.close()
```

**Node.js / TypeScript (Playwright or Puppeteer):**

```ts
import { launch } from "@ombralabs/sdk"; // or "@ombralabs/sdk/puppeteer"

const browser = await launch();
const page = await browser.newPage();
await page.goto("https://example.com");
console.log(await page.title());
await browser.close();
```

**For sites with anti-bot protection** (persistent profile + residential proxy + native humanize):

```python
from ombrabrowser import launch_persistent_context

context = launch_persistent_context(
    profile="pricing-eu",
    proxy="socks5://user:pass@residential-proxy:1080",
    fingerprint={"timezone": "auto", "locale": "auto"},
    headless=False,
    humanize=True,
)
page = context.new_page()
page.goto("https://example.com")
context.close()
```

## Comparison

| | **Ombra** | CloakBrowser | Camoufox | Patchright | playwright-stealth |
|---|:---:|:---:|:---:|:---:|:---:|
| **Engine** | **Chromium** | Chromium | Firefox | Chromium | Chromium |
| **C++ source patches** | ✅ | ✅ | ✅ | ❌ CDP | ❌ JS |
| **100% open source** | ✅ AGPL | ❌ Closed | ✅ MPL | ✅ Apache | ✅ MIT |
| **No keys or limits** | ✅ | ❌ | ✅ | ✅ | ✅ |
| **Playwright & Puppeteer** | ✅ | ✅ | ⚠️ Firefox | ❌ Fork | ⚠️ Playwright |
| **Coherent seed** | ✅ | ✅ | ✅ | ❌ | ❌ |
| **In-browser humanize** | ✅ Native | ⚠️ Wrapper | ⚠️ Helper | ❌ | ❌ |
| **Proxy auth relay** | ✅ | ⚠️ Partial | ❌ | ❌ | ❌ |
| **GUI profile manager** | ✅ | ✅ | ❌ | ❌ | ❌ |

## FAQ

- **Is this a Playwright fork?** No — the SDK connects official Playwright or Puppeteer to Ombra Chromium over local CDP; all locators, waits, and types stay standard.
- **Is Ombra free, and do I need a license key?** Yes — Ombra is fully open source under `AGPL-3.0-only` with no accounts, license keys, or session limits. A Commercial License is available for closed-source products (`admin@ombrabrowser.dev`).
- **Do I need Ombra Desktop?** No — the SDK spawns the engine directly (ideal for scripts, containers, and CI); Ombra Desktop is an optional offline GUI manager.
- **Does Ombra guarantee passing every bot check?** No — detection depends on IP reputation, region, profile history, and target setup.
- **What is Ombra built for?** Authorized automation, QA testing, monitoring, research, and isolated profile management. Unauthorized access and abuse are not supported.

## License

Dual-licensed under `AGPL-3.0-only` and an optional Commercial License. See NOTICE for third-party attributions.
