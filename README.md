# Kerno EPUB Reader — Local-First EPUB, PDF, FB2, MOBI & CBZ Reader

> **Live Web App (Offline PWA — iPhone, Android, Mac, Windows, Linux):** https://readkerno.com/
> **Microsoft Edge Add-ons (LIVE):** https://microsoftedge.microsoft.com/addons/detail/mndokgkaeggpjckjogcekgbfbgnplnbg
> **Mozilla Firefox Add-ons / AMO (LIVE):** https://addons.mozilla.org/en-US/firefox/addon/kerno-epub-reader/
> **Opera Add-ons & Safari (macOS App Store):** In review
> **Free Public-Domain Classics Library (103 books):** https://readkerno.com/library/

This repository hosts public documentation, release notes, Manifest V3 permissions & E2E sync privacy disclosures, and the community issue tracker for **Kerno EPUB Reader**. (Application source code is proprietary.)

---

## Privacy Guarantee

**Your books never leave your device. No account. Sync is optional and end-to-end encrypted.**

- Every `.epub`, `.pdf` (web app), `.fb2`, `.mobi`, and `.cbz` file is parsed client-side and stored inside local browser `IndexedDB`.
- **Optional Pro Sync:** Disabled by default. When enabled, a 28-character sync code generated on your device derives an auth token and a non-extractable **AES-GCM-256** key via `HKDF-SHA-256`. Only encrypted reading positions, highlights, notes, and saved vocabulary sync through EU-jurisdiction storage—book files are never uploaded or synced.
- **Zero telemetry inside extensions:** The Firefox and Microsoft Edge extensions send zero analytics. (`readkerno.com` uses cookieless, anonymous page/event analytics; see our Privacy Policy.)

---

## Key Features

- **Multi-Format Local Engine (`foliate-js` + `pdf.js`):** DRM-free EPUB 2/3, PDF (web app), FB2, MOBI/AZW3, and CBZ with Latin, Cyrillic, CJK, and RTL script support.
- **4 Calibrated Themes:** Paper Light (`#FFFDF9`), Warm Sepia (`#F3E5C8`), Slate Dark (`#14161A`), and **Pure OLED Black (`#000000`)** with styled dark scrollbars inside Shadow DOM.
- **Free Forever Core:** Up to 5 of your own books on the shelf (+ 103 free public-domain classics that don't count toward the limit), all 4 themes, nested TOC, full-text search, 4-color highlights & margin notes, **Kindle `My Clippings.txt` import**, offline **OpenDyslexic** font, **16-language inline word translation** with vocabulary saving, reading stats & daily goals, JSON notes backup, 3 Web-to-EPUB clips, and sentence-chunked **Read Aloud TTS** (fixes Chromium's 15-second cutoff).
- **Optional Kerno Pro ($3.99/mo, $19/yr, or $29 once · 7-day free trial, no card):**
  - 1-click **Obsidian Markdown Export** (YAML frontmatter + chapter headings + 4-color `> [!quote]` callouts)
  - **Anki CSV Export** (UTF-8 BOM with exact sentence context) + built-in **FSRS spaced-repetition word review**
  - Optional **end-to-end encrypted cross-device sync** (no account)
  - Reversible **Bionic Reading** mode, custom fonts, Read Aloud sleep timer, unlimited shelf slots, and unlimited Web-to-EPUB clips

---

## Browser Extension Permissions Audit (MV3)

Kerno extensions are built around **strict minimal permissions**:

| Permission | Why It Is Requested |
| :--- | :--- |
| `storage` / `unlimitedStorage` | Stores books, reading progress (CFI), highlights, bookmarks, and preferences locally on your device. |
| `activeTab` + `scripting` | Invoked **only on explicit user click** when you choose **Save Page as EPUB** to extract the current article locally. |
| `<all_urls>` / `host_permissions` | **NOT requested (Zero).** Kerno never runs background scripts on websites you visit. |
| `tabs` / `history` / `cookies` / `webRequest` | **NOT requested (Zero).** |

Full Privacy Policy: https://readkerno.com/privacy/

---

## Guides & Platform Pages

- [EPUB Reader for Firefox (AMO)](https://readkerno.com/epub-reader-firefox/)
- [EPUB Reader for Microsoft Edge](https://readkerno.com/epub-reader-edge/)
- [EPUB Reader for Mac](https://readkerno.com/epub-reader-mac/) & [Safari on Mac](https://readkerno.com/epub-reader-safari-mac/)
- [EPUB Reader for Windows](https://readkerno.com/epub-reader-windows/)
- [Export EPUB Highlights to Obsidian](https://readkerno.com/epub-highlights-to-obsidian/)
- [Bionic Reading & OpenDyslexic EPUB Reader](https://readkerno.com/bionic-reading-epub/)
- [Free Classics Library (103 Books)](https://readkerno.com/library/)

---

## Report a Bug or Tricky EPUB

Found a book that renders oddly, an RTL/CJK edge case, or have a feature request?
[Open an Issue](https://github.com/pavelbelov92/readkerno-docs/issues) — include your browser/OS and format (`.epub`, `.pdf`, `.fb2`, `.mobi`, `.cbz`).

---

## Changelog

### December 2026
- **Firefox Add-ons (AMO):** Approved and live (`v1.0.1`) at https://addons.mozilla.org/en-US/firefox/addon/kerno-epub-reader/.
- **Microsoft Edge Add-ons:** Live (`v1.0.1`) at https://microsoftedge.microsoft.com/addons/detail/mndokgkaeggpjckjogcekgbfbgnplnbg.
- **Opera Add-ons & Safari (macOS App Store):** Submitted and awaiting review.
- **Web PWA updates:** Added local PDF reader support, Kindle `My Clippings.txt` import, FSRS spaced-repetition vocabulary review, reading stats/streaks, optional E2E-encrypted cross-device sync (no account, HKDF-SHA-256 + AES-GCM-256), custom fonts, and a 103-book public-domain classics library.
