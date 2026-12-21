# Knightfall Legacy Authorization Gap

**Status: identified; migration required before Theme Engine cutover.**

The Theme Engine governance contract now defines the target model:
- Lord Vader: the one and only God-mode authority, mapped to the canonical active Knightfall GOD identity.
- Inquisitor: an explicitly assigned collaborator who can edit shared CSS/themes and create isolated previews, but cannot publish production.
- Members: may select approved themes and adjust only their own allow-listed profile preferences.

## Verified legacy behavior in Knightfall main

At the inspected Knightfall main snapshot `7457a7fa938b663d67a1cb85db2c27efee555b20`:

- `backend/src/staff-capabilities.js` sets `can_theme_forge` and `can_publish_theme` to `god || isis`.
- `backend/src/theme-crew.js` allows either the GOD/Eye-of-Horus identity or the server-verified accepted Isis partner to access Theme Crew status and mutation endpoints.
- `backend/src/theme-crew.test.mjs`, `backend/src/staff-capabilities.test.mjs`, and `scripts/role-visibility.test.mjs` explicitly encode that former delegated access.
- `public/theme-crew.html` and `docs/THEME-CREW-RUNBOOK.md` describe the old Osiris/Isis access model.
- Theme Crew currently publishes allow-listed presets and global interface options into Knightfall's existing D1 `site_settings` records. It is not yet the standalone Theme Engine package.

This means the target Lord Vader/Inquisitor policy is **not yet enforced end-to-end by the legacy Knightfall Theme Crew**. Do not treat the new repository's documentation as proof that the live Worker has already changed.

## Required migration

1. Implement a dedicated Theme Engine collaborator assignment record, keyed by immutable Knightfall user ID, with active/revoked status, explicit scopes, grantor ID, timestamps, and audit history.
2. Resolve Lord Vader only from the authenticated active canonical GOD account. Never infer it from a username, public title, old Isis flag, or client payload.
3. Resolve Inquisitor only from an active explicit assignment. Do not inherit it from admin, moderator, creator, accepted-partner, or GitHub access.
4. Split shared-theme authoring/preview capabilities from production approval/publish/rollback. Inquisitor may author and preview; Lord Vader alone approves and publishes production.
5. Keep ordinary profile preference writes on a separate endpoint and schema. Derive the target member ID from the authenticated session. Validate values against approved theme IDs and allow-listed tokens. Never accept raw CSS or selectors.
6. Update backend API checks before UI labels. Then update Theme Crew UI, navigation visibility, docs, tests, and audit events.
7. Add negative tests for former Isis partner, ordinary admin, moderator, creator, suspended user, forged public title, unassigned collaborator, revoked Inquisitor, and member attempts to edit another profile.
8. Deploy only after the database migration is explicitly reviewed/applied, Worker tests pass, and QA confirms Lord Vader/Inquisitor/member boundaries.

## Production safety

Do not silently change or apply the production D1 schema as part of CSS extraction. Do not remove the legacy access path until the replacement assignment check is deployed and verified. Until cutover, treat the legacy Theme Crew as a known policy mismatch requiring a controlled authorization migration.
