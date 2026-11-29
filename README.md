# Douyin Fav Share

A personal tool app for **Android only** that automates fetching your Douyin (TikTok China) favorites and randomly sharing one of them, in three steps:

1. **Automatically obtain the Douyin Cookie**: log in to Douyin inside an embedded WebView (you can scan the QR code with an already-logged-in Douyin app). Once `sessionid` is detected, the login cookie is extracted automatically and saved locally; importing from a PC-side tool is also supported.
2. **Fetch all favorite videos** (favorites, not likes): the WebView opens the "My Favorites" page, injects JS to capture the `listcollection` API response, and auto-scrolls through pages until `has_more = 0`. It also supports **login-free** fetching of someone else's **public favorites**: just paste their profile link / user ID / Douyin ID.
3. **Random share**: randomly pick one item from the favorites list and copy `https://www.douyin.com/video/{id}` to the clipboard.

## Why a WebView approach?

The Douyin web favorites endpoint `https://www.douyin.com/aweme/v1/web/aweme/listcollection/` requires an **`a_bogus` signature**, which is generated at runtime by the page's bundled JS and whose algorithm is not public. Therefore:

- ❌ A pure HTTP request (calling it directly with OkHttp) will always be rejected by risk control
- ✅ The Douyin page itself must send the request; the app only listens for the response and scrolls through pages

The same logic applies to login: Android sandbox isolation prevents external apps from reading the Douyin app's login state, and there is no personal-developer authorization API. The most reliable approach is to scan the QR code to log in inside a WebView and then read the login state from `CookieManager`.

## Project structure

```
app/                          # Android app (Kotlin + ViewBinding + Material 3)
├── MainActivity.kt           # Main screen: login / fetch / random share
├── LoginActivity.kt          # WebView login, auto-extracts Cookie
├── FetchActivity.kt          # WebView favorites fetch (JS hook + auto-scroll pagination)
└── data/                     # Data models and local storage

douyin-tools/                 # PC-side Python tools
├── douyin_cookie_qr.py       # One-click auto-login → capture Cookie → generate QR code (scan in app to import)
├── get_cookie_edge.py        # Extract Cookie from Edge (reference implementation)
├── get_cookie_playwright.py  # Playwright QR-login Cookie extraction (reference implementation)
├── fetch_collections.py      # Fetch favorites (reference implementation; core idea is the same as the app)
└── test_douyin_cookie_qr.py  # Unit tests for douyin_cookie_qr.py (unittest)
```

See [`AGENTS.md`](AGENTS.md) / [`CLAUDE.md`](CLAUDE.md) for detailed design decisions.

## Build

```bash
./gradlew.bat assembleDebug
```

Output: `app/build/outputs/apk/debug/app-debug.apk`

## Usage

0. **(Optional) Generate a Cookie QR code on PC in one step**: run **a single command**; the script automatically handles the full flow — "open Douyin → scan QR code with your phone to log in → capture Cookie → generate QR code" — with no extra steps:

   ```bash
   douyin-tools\.venv\Scripts\python douyin-tools\douyin_cookie_qr.py
   ```

   After running, the script chains two QR scans automatically; just follow the prompts and scan twice:
   1. The **Douyin login QR code** in the browser window → scan it with the logged-in Douyin app to complete login;
   2. After the script captures the Cookie, it automatically generates an **import QR code** (`~/.douyin_cookie_qr.png`) → tap "📷 Scan to get Cookie" in the app and scan it; the login state is imported automatically, no manual copying needed at any point.
1. Install the APK, tap "Log in to Douyin", and scan the page QR code with the logged-in Douyin app to finish login (or import the PC-side Cookie by scanning as described in step 0).
2. Tap "Start fetching favorites" (keep the page visible while fetching):
   - **Fetch my favorites**: requires login; can fetch all of your own favorites.
   - **Fetch others' public favorites**: no login required; paste the other person's profile link / user ID / Douyin ID. Works only if they have enabled "public favorites".
3. Tap "🎲 Randomly pick one and copy link" at any time, and share it to any chat.

## Security notes

The Cookie is sensitive login state. It is stored only in the app's private local storage (`SharedPreferences`); uploading and logging it are prohibited. `allowBackup=false` is set to prevent leakage via backup. Do not share or export this app's data.

## Disclaimer

This project is for personal learning and tool use only. Douyin's page structure and API signature may change at any time; the tool may stop working, which is normal. Do not use it for commercial purposes or in any way that violates Douyin's Terms of Service.
