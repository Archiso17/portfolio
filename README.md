# portfolio

Personal portfolio of **Bikash Kunwar** — every section of the page is generated inside `portfolio.wasm` by a program written in [Blood](https://blood-lang.org) 0.0.22, then mounted into a tiny static shell.

- **Live:** https://kunwarbikash.com.np/
- **Deployed from:** this repository (`main`) → Vercel project `kunwarbikash-blood`
- **Wasm:** ~55 KB (15 KB gzipped), zero imports, `wasm32-unknown-unknown`

## The "Bloodwork" theme

Not a clone of blood-lang.org — the Blood idea turned into a lab report on warm, easy-on-the-eyes paper:

- Aged-paper ground (`#d8cdbb`), ink, blood red (`#c4112c`); Bricolage Grotesque display over Space Mono
- A live canvas field of blood cells drifting behind the page — move the pointer and they scatter
- "SPECIMEN / 001" card with blood type **B+**, Rh **WASM**, build **Blood 0.0.22**, size **55 KB**, and an animated EKG trace
- Rotating "WRITTEN IN BLOOD · COMPILED TO WASM" seal, dark result ticker, ink-grain overlay
- Lab-report details: case numbers on projects, red-highlighted stats, red callout panel
- Short copy: the specimen card, ticker and EKG replace paragraphs of explanation

## How it works

| File | Role |
| --- | --- |
| `content.blood` | Portfolio data: nav items, stats, skills, projects, approach steps |
| `markup.blood` | Functions that emit each HTML section into a `std.bytes.Bytes` buffer |
| `page.blood` | `build_page()` composes the body; `@export("render")` copies the bytes into caller-owned memory |
| `index.html` | Static shell: metadata, boot styles, loader JS, reveal + scroll-spy, blood-cell canvas |
| `styles.css` | Hand-written stylesheet for the Bloodwork theme |
| `portfolio.wasm` | Built artifact committed so the repo is self-contained; exports `memory`, `blood_alloc`, `blood_free`, `render` |
| `vercel.json` | Serves `/portfolio.wasm` as `application/wasm` |

The loader calls `render(ptr, cap)` with a buffer from `blood_alloc`. The wasm builds the full body HTML there and returns the byte count, or `-1` when the buffer is too small (the loader doubles it and retries). JavaScript decodes the UTF-8 bytes and sets `#app.innerHTML`.

## Build and test

Requires Blood 0.0.22+ on `PATH` and LLVM's `wasm-ld` for the link step.

```powershell
./build.ps1
```

Or run the steps directly:

```powershell
blood test
blood check
blood lint
blood build --target wasm32-unknown-unknown --emit cdylib --opt s -o portfolio.wasm
```

`portfolio.wasm` is committed, so `build.ps1` doesn't need to run on Vercel — the project is a plain static deploy with no build step.

## Preview locally

```powershell
python -m http.server 8793
# open http://127.0.0.1:8793/
```

## Deploy

Vercel project `kunwarbikash-blood` is connected to this GitHub repo; every push to `main` deploys to production at https://kunwarbikash.com.np/ (and www).

```powershell
git push origin main
```

Manual deploy from a checkout:

```powershell
vercel deploy --prod --project kunwarbikash-blood
```
