# Kerno — Local-First EPUB, FB2, MOBI & CBZ Reader

> **Live Web App (Offline PWA — iPhone, Android, Mac, Windows, Linux):** https://readkerno.com/
> **Microsoft Edge Add-ons (Official Store):** https://microsoftedge.microsoft.com/addons/detail/mndokgkaeggpjckjogcekgbfbgnplnbg
> **Firefox Add-ons & Safari (macOS App Store):** In review

This repository hosts public documentation, release notes, MV3 permissions & privacy disclosures, and the community issue tracker for **Kerno**. (Application source code is proprietary.)

---

## Why Kerno?

- **100% Local-First (0 KB Uploaded):** Every `.epub`, `.fb2`, `.mobi`, and `.cbz` file is parsed client-side and stored inside local browser `IndexedDB`. Zero accounts, zero cloud sync required, works in Airplane Mode.
- **4 Calibrated Themes:** Paper Light, Warm Sepia, Slate Dark (`#14161A`), and **Pure OLED Black (`#000000`)** with patched dark scrollbars inside closed Shadow DOM.
- **Accessibility & Focus (Free):** Bundled offline **OpenDyslexic** font, sentence-chunked Read Aloud TTS (fixes Chromium's 15-second `speechSynthesis` cutoff), full-text search, nested TOC, and 4-color highlights.
- **Study & PKM Workflows (Optional Pro — $3.99/mo, $19/yr, or $29 once):**
  - 1-click **Obsidian Markdown Export** (YAML frontmatter + chapter headings + 4-color `> [!quote]` callouts)
  - Inline **16-Language Word Translation → Anki CSV Export** (UTF-8 BOM with exact sentence context)
  - Reversible **Bionic Reading** mode
  - **Web-to-EPUB** (save long Substack/Medium/blog articles as offline EPUBs)
  - Unlimited local shelf slots & JSON backup/restore

---

## Privacy & Browser Extension Permissions Audit

Kerno is built around **strict minimal permissions**:

| Permission | Why It Is Requested |
| :--- | :--- |
| `storage` / `unlimitedStorage` | Stores books, reading progress (CFI), highlights, bookmarks, and preferences locally on your device. |
| `activeTab` + `scripting` | Invoked **only on explicit user click** when you choose **Save Page as EPUB** to extract the current article locally. |
| `<all_urls>` / `host_permissions` | **NOT requested (Zero).** Kerno never runs background scripts on websites you visit. |
| `tabs` / `history` / `cookies` / `webRequest` | **NOT requested (Zero).** |

Full Privacy Policy: https://readkerno.com/privacy/

---

## Report a Bug or Tricky EPUB

Found a book that renders oddly, a RTL/CJK edge case, or have a feature request?
[Open an Issue](https://github.com/pavelbelov92/readkerno-docs/issues) — include the browser/OS and format (`.epub`, `.fb2`, `.mobi`, `.cbz`).

---

## Changelog

### v1.0.1 (December 2026)
- Published **Microsoft Edge Add-ons** official MV3 listing.
- Submitted **Firefox Add-ons (AMO)** and native **Safari macOS App Store** builds.
- Made offline **OpenDyslexic** font free for all users (with Latin `unicode-range` guard for clean Cyrillic/CJK rendering).
- Added 3 free Web-to-EPUB article captures and full 13-language localized error handling.
- Hardened `foliate-js` paginator teardown safety and Pure OLED mobile ergonomics.
