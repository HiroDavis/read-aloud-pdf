# Read Aloud PDF (Kokoro)
Chrome MV3 extension (Vite + TypeScript, pdf.js + kokoro-js) that reads PDFs aloud with a fully local Kokoro voice. Published **unlisted** on the Chrome Web Store. See README for architecture and build quirks.

## Commands
```bash
npm install                  # postinstall copies the ONNX runtime WASM into public/ort/ (gitignored)
npm run dev                  # open /viewer.html?file=<pdf-url>
npm run build                # typecheck + vite build → dist/ (load unpacked in chrome://extensions)
npm run zip                  # dist/ → read-aloud-pdf-<version>.zip for the store
```
Store release: bump `version` in BOTH `package.json` and `public/manifest.json` (the store compares the manifest version; the zip name uses package.json), build + zip, then Tosh uploads it in the Developer Dashboard (Package → Upload new package → Submit for review). Never submit without Tosh's OK.

## Invariants & gotchas
- Permissions stay minimal: install-time only `contextMenus`; remote PDFs request an optional host permission for **that PDF's site only** (`src/viewer/remoteUrl.ts`), never `<all_urls>`. Adding permissions slows store review and is a deliberate no.
- MV3 forbids remote code: ORT WASM ships from `public/ort/`, and `phonemizer` stays external (`public/phonemizer.js`) — rollup bundling breaks its embedded espeak data ("Invalid language identifier").
- Playback timing was tuned by ear (v0.2.1–0.2.3): Kokoro's padded silence is trimmed to `HEAD_PAD_S`/`TAIL_PAD_S` (0.03 s / 0.15 s) in `tts.ts`; one persistent `AudioContext` in `reader.ts` keeps Bluetooth output warm between clips (a fresh sink per clip re-primes AirPods and adds a pause per sentence); `LOOKAHEAD = 8` sentences. Don't change these without Tosh listening.
- No DRM bypass (FileOpen PDFs) — deliberate. Scanned PDFs (no text layer) are unsupported.
