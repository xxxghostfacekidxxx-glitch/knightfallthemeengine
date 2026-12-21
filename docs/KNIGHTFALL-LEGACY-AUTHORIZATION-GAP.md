# Knightfall Inquisitor Authorization Compatibility

**Status: existing delegated access retained; public naming and capability rank updated.**

The agreed authority model is:
- Lord Vader: the one and only God-mode authority, mapped to the canonical active Knightfall GOD account.
- Inquisitor: the former accepted Isis partner rank under its new display name. It retains the complete former delegated permission set, including Theme Crew authoring, publishing, and rollback.
- Members: may select approved themes and update only their own allow-listed profile preferences.

## Verified Knightfall implementation

At the inspected Knightfall main snapshot and subsequent role-label commits:

- `backend/src/staff-capabilities.js` now exposes `rank_name: "Lord Vader"` / `rank_code: "lord_vader"` for the active GOD account.
- The accepted partner with active administrator status now receives `rank_name: "Inquisitor"` / `rank_code: "inquisitor"`.
- The Inquisitor retains the former delegated capabilities: development lead, shared handoff/task access, QA account management, approved Eye of Chaos workflows, Theme Crew authoring, publishing, and rollback.
- `backend/src/theme-crew.js` authorizes the canonical active GOD identity or the server-verified accepted admin partner. The Inquisitor can publish and roll back; this is intentional and matches the former Isis permission set.
- `public/nav.js`, Theme Crew, Admin, Miss Chaos private-workspace labels, leadership ticker labels, and current role documentation now display Lord Vader and Inquisitor.
- The canonical GOD checks remain separate. The Inquisitor cannot access GOD-only Eye of Horus, private vault, owner mailbox, owner master controls, or Inquisitor assignment governance.

## Compatibility details

The current D1 relationship table remains `ai_handoff_partner`. The API's derived account projection still includes the legacy `is_isis` boolean for compatibility with existing routes and clients. It is not a public role label or a user-editable database column. The new public rank metadata is `rank_name` and `rank_code`.

The old `ticker_osiris` and `ticker_isis` setting keys are also retained as internal storage keys while their visible labels are Lord Vader and Inquisitor.

Do not rename these storage keys or the relationship table with a blind text replacement. If a future cleanup changes them, use an additive, reviewed migration and preserve accepted-partner records, account IDs, sessions, and historical audit entries.

## Future expansion

The existing partner table is a single accepted-partner slot and correctly represents the current one-Inquisitor model. A separate multi-Inquisitor assignment table is not required for this current arrangement. If Knightfall later supports multiple Inquisitors, introduce explicit per-user assignments with scope, grantor, active/revoked status, timestamps, and append-only audit history.

## Production verification

The role-label/backend update was committed to Knightfall main. The production API deployment workflow completed successfully, and the Cloudflare Pages production deployment for main completed successfully. Focused smoke/regression and Theme Crew checks are being tracked separately; do not treat this document as a substitute for their final results.
