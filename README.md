# TypeMint

**Type less everywhere. Never send a keystroke to the cloud.**
100% local-first text expander and snippet manager for Chrome, Edge, and Firefox. What other expanders track, we never collect: no login, no cloud snippet storage, no monthly subscription.

**[Install for Chrome & Edge](https://chromewebstore.google.com/detail/typemint/pcpggfppkdbainjbjmjpkngibbmcfpci)** · **[Install for Firefox](https://addons.mozilla.org/addon/typemint/)** · **[Official Website & Live Demo](https://gettypemint.com)** · **[Community Templates](./templates/)** · **[Changelog](./CHANGELOG.md)** · **[Issues](../../issues)**

![TypeMint Demo](./assets/typemint-demo.gif)

---

## Why TypeMint?

Most browser text expanders force you into two things: creating a cloud account that stores everything you type on someone else's servers, and paying $36-$84/year forever just to expand local shortcuts.

TypeMint takes the opposite approach:

- **100% local-first privacy**: All snippets, folders, and dynamic form evaluations run locally in your browser. On the free tier, TypeMint makes zero outbound network requests.
- **Closed Shadow DOM isolation**: Both the `//` quick launcher and dynamic fill-in forms render inside a Closed Shadow DOM so host website scripts can't inspect what you type. Password and OTP inputs are automatically skipped.
- **Fits your existing muscle memory**:
  - Instant `/shortcut` expansion (Text Blaze style)
  - Confirm with `Tab` (Briskine / IDE style, zero accidental misfires)
  - Space / punctuation delimiter mode (Espanso / TextExpander style)
  - Raycast-style `//` split-pane quick launcher (`Alt+Shift+Space`)
  - 1-keystroke `Backspace` undo if you expand by mistake
- **Interactive dynamic templates**: Fill-in forms, dropdowns, checkboxes, multi-select pills, date pickers (`{date+5b}`), live math (`{calc:...}`), conditional blocks (`{if}` / `{elseif}` / `{else}`), email `{subject:...}` auto-fill, `{tab}` multi-field flows, and local recipient `{first_name}` detection.
- **1-click migration & zero lock-in**: Import existing libraries from Text Blaze JSON, Briskine JSON, Magical CSV/JSON, Espanso YAML, or generic CSV. Export plain JSON or AES-256-GCM encrypted vaults anytime.

---

## Free Community Template Packs (`templates/`)

Every pack below is a clean, plain-text TypeMint JSON file. To install any pack:

1. Open any `.json` file in [`templates/`](./templates/) and click **Copy raw file** (or download it).
2. Open **TypeMint Studio -> Import / Export**.
3. Paste or drop the file and click **Import**. (TypeMint saves an automatic local rollback snapshot before every import.)

| Pack | File | What's Inside |
| :--- | :--- | :--- |
| **Freelance Quotes & Invoices** | [`freelance-quotes-invoices.json`](./templates/freelance-quotes-invoices.json) | Live `{calc}` quote calculator (`/quote-pro`), polite scope-creep pushback (`/scope`), friendly invoice nudge (`/inv-nudge`) |
| **Warm Greeting Cards & Notes** | [`warm-greeting-cards.json`](./templates/warm-greeting-cards.json) | Personalized birthday card (`/bday`), warm thank-you note (`/thankyou-card`), holiday wishes (`/holiday`) |
| **Developer PR & Bug Triage** | [`developer-pr-bug-triage.json`](./templates/developer-pr-bug-triage.json) | Structured PR review (`/pr-review`), reproducible bug report (`/bug-report`), incident status update (`/incident`) |
| **Customer Support Empathy** | [`customer-support-empathy.json`](./templates/customer-support-empathy.json) | Honest delay update (`/delay`), refund confirmation with business-day ETA (`/refund-ok`), feature request logged (`/feat-logged`) |

Have a template pack you use every day? PRs adding clean, non-spammy community packs to `templates/` are very welcome.

---

## Pricing

- **Free Forever ($0)**: Includes a 7-day full Pro trial on install, then stays free forever for up to 25 active snippets, 3 folders, and 2 permanent Power Snippets (forms, rich HTML, `{if}`, `{calc}`), plus the `//` launcher and local import/export.
- **Pro Lifetime ($19 one-time, $29 regular)**: Unlimited snippets, folders, and Power Snippets for TypeMint v1.x (up to 5 personal devices), optional opt-in browser-profile native sync, regex triggers, 1-click Fill Last Used form memory, and AES-256 encrypted vaults. 14-day refund guarantee.
- **Team Pack ($79 one-time, $119 regular)**: 5 seats (up to 25 devices) for v1.x, plus offline ECDSA P-256 `TMINT1-` keys on request.

---

## Feedback, Bug Reports & Roadmap

This repository is the public home for TypeMint documentation, community template packs, changelog, and issue tracking (the extension source itself is private).

- Found a website editor quirk (Gmail, Slack, Notion, Linear, Zendesk, etc.)? [Open a Bug Report](../../issues/new?template=bug_report.md).
- Want a new variable, trigger behavior, or template pack? [Open a Feature Request](../../issues/new?template=feature_request.md).
- Need license help or direct support? Email **support@gettypemint.com**.
