# Knightfall Theme Engine

One visual system. Every realm. One place to govern it.

The Theme Engine is the single source of truth for all Knightfall styling, layout presentation, theme presets, visual tokens, and realm-specific visual systems. Knightfall remains the host platform and consumes versioned Theme Engine releases.

## Non-negotiable ownership rule

All Knightfall CSS and visual theme/layout styling must live in this repository. No realm, feature, or page may introduce a competing local stylesheet or inline visual skin. Knightfall pages retain semantic markup, feature behavior, data rendering, and business logic; visual presentation belongs to this engine.

This includes the full Celestial Sanctum family: Celestial Sanctum, Moonology, Shadow Work, and related sub-experiences. Their distinct visual identities become complete selectable themes, not scattered CSS overrides.

## Product goals

- Complete selectable theme packs, not just color swaps.
- Separate theme, layout profile, and realm dimensions.
- Full typography, surfaces, borders, backgrounds, ornament, interactions, responsive rules, and accessibility behavior.
- Realm-aware compatibility and validation before publishing.
- Preview, version history, release, and rollback.
- Existing Knightfall appearance remains the production fallback until integration is verified.

## Initial Celestial theme families

1. Celestial Sanctum: cathedral, celestial, sacred geometry, stained glass, gold and stone ornament.
2. Moonology: lunar phases, moonlit gradients, astrology/zodiac visual language, reflective journal layouts.
3. Shadow Work: introspective darker editorial surfaces and guided-workspace layouts.
4. Celestial Unified: shared visual grammar with selectable Sanctum, Moonology, and Shadow Work layout variants.

## Governance

- Lord Vader is the only privileged Theme Engine maintainer role. It alone can manage access, change governance, approve production releases, publish, and roll back.
- Former Osiris and Isis labels are replaced in Theme Engine UI by Lord Vader. Existing distinct account identities and audit principals must remain separate internally; never merge people, credentials, sessions, or audit history.
- Inquisitor is a selectable collaborator role. It is scoped, individually assigned, logged, and revocable. It is not an alias for Lord Vader.
- Inquisitor defaults to read/review access. Editing, preview publishing, and production release are separate capabilities.
- Only Lord Vader can grant/revoke Inquisitor assignments and approve production publishing.
- Every privileged action is enforced server-side and audited.

## Integration contract

Knightfall consumes versioned, reviewed Theme Engine assets and manifests. The engine supports realm/layout compatibility, safe runtime selection, preview isolation, fallback, publish, rollback, and audit metadata.

Do not bulk-delete or replace live Knightfall CSS until extraction, build, integration, and route-by-route desktop/mobile visual regression pass.

## Current state

This private repository was empty when connected. Architecture and governance are being established before source extraction. No production styling has been moved and no Knightfall deployment has been changed.

See docs/ARCHITECTURE.md, docs/ACCESS-CONTROL.md, docs/EXTRACTION-PLAN.md, docs/THEME-SCHEMA.md, and docs/CSS-OWNERSHIP.md.
