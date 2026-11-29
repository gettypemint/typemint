# TypeMint Changelog

All notable releases of TypeMint are documented here.

## v1.0.3 (2026-11)

- **Clearer Extension UI & Store Copy**: Rewrote Chrome/Firefox store summaries and Studio labels in plain, jargon-free English, added cross-browser `Browser Profile Sync` messaging for Firefox/Edge users, and removed platform-specific `Ctrl+V` hints on macOS.
- **Smoother Free-to-Pro Navigation**: Clicking an upgrade prompt after reaching a Free quota now opens **Home & Upgrade** directly instead of Settings.
- **Empty-State Polish**: Fixed the toolbar popup empty state so a library with zero snippets displays a helpful prompt instead of `No snippets match ""`.

## v1.0.2 (2026-11)

- **Tab-to-Expand Mode (Briskine / IDE style)**: Added a new `Confirm with Tab` trigger mode globally and per-snippet. Pressing `Tab` after a matching shortcut expands in-place without jumping focus; unmatched `Tab` behaves natively.
- **1-Click Competitor Muscle-Memory Presets**: Quickly switch between TypeMint/Text Blaze, Briskine/IDE (`Tab`), Espanso/TextExpander (`Space` + `:`), and Magical (`//`) presets in Settings or right after importing.
- **Smart Prefix Memory**: New snippets automatically remember your preferred shortcut prefix (`/`, `:`, `;`, or plain words in `Tab` mode).
- **Real-World Editor Compatibility**: Improved shortcut boundary detection around zero-width spaces (`\u200B`/`\uFEFF`), smart curly quotes, and CJK full-width punctuation; hardened paste fallback for Lexical/Draft.js/ProseMirror editors and multi-compose webmail subject targeting.
- **Form Modal Fix**: Prevented double-insertion when pressing `Ctrl+Enter` inside single-line dynamic form inputs.
- **Dual-Format Clipboard**: Copying rich snippets now writes both `text/html` and `text/plain` so formatting stays intact across web editors and plain-text apps.

## v1.0.1 (2026-11)

- Added Firefox Add-ons (AMO) MV3 package support with clean reproducible build and browser-native sync compatibility.
- Hardened offline ECDSA P-256 license verification and 14-day soft revalidation resilience.

## v1.0.0 (2026-11)

- Initial release of TypeMint: 100% local-first text expander with `//` split-pane launcher, Closed Shadow DOM dynamic forms, `{if}` / `{calc}` / `{date}` / `{subject}` / `{tab}` directives, Backspace undo, 5-competitor 1-click importer, and AES-256-GCM encrypted local vaults.
