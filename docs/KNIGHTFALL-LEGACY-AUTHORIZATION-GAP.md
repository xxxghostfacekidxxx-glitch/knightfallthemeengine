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

The current D1 relationship table remains `ai_handoff_partner`. The API's derived account projection is now `is_inquisitor`, computed from the accepted partnership record, and `is_lord_vader`, computed from the immutable inviter identity. The old `is_isis` projection is no longer returned or accepted as an authorization grant. Public rank metadata is `rank_name` and `rank_code`.

The old `ticker_osiris` and `ticker_isis` setting keys are also retained as internal storage keys while their visible labels are Lord Vader and Inquisitor.

Do not rename these storage keys or the relationship table with a blind text replacement. If a future cleanup changes them, use an additive, reviewed migration and preserve accepted-partner records, account IDs, sessions, and historical audit entries.

## Future expansion

The existing partner table is a single accepted-partner slot and correctly represents the current one-Inquisitor model. A separate multi-Inquisitor assignment table is not required for this current arrangement. If Knightfall later supports multiple Inquisitors, introduce explicit per-user assignments with scope, grantor, active/revoked status, timestamps, and append-only audit history.

## Current account assignment and suspension

The live D1 check found exactly one active GOD account, one accepted-partner slot, and **zero active Inquisitor accounts**. The accepted partner's account is currently an active standard Member, consistent with the owner's earlier suspension instruction. The accepted partnership record is retained for history, but the account does not receive Inquisitor capabilities while its role is Member.

The capability layer was corrected so accepted partnership alone does not grant shared handoff read/write access after demotion. Inquisitor requires both the accepted partner record and active Administrator status. The member can still use ordinary member features and profile-only theme customization. The account was not promoted or reactivated.

## Production verification

- Production API deployment completed successfully; Cloudflare's deployed Worker architecture reports the new version at 100%.
- Cloudflare Pages production successfully deployed the current Lord Vader/Inquisitor UI labels and handoff instructions.
- Identity QA capability matrix and browser visibility checks passed.
- Pages release guard passed after the Inquisitor developer-review UI update.
- Final focused Miss Chaos tests and the full Knightfall smoke/regression run are still being checked; do not treat this document as a substitute for their final results.
