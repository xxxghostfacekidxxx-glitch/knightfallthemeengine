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

## Governance and authority

**Lord Vader is the one and only God-mode authority.** In Theme Engine, Lord Vader maps to the single canonical Knightfall GOD owner identity. No other account, including a former partner/admin identity, receives God-mode powers by display label, legacy rank, or implication.

- Lord Vader alone holds God-mode governance, manages Inquisitor assignments, and retains all owner-only Knightfall powers. Inquisitors retain the former Isis delegated Theme Crew rights, including production theme publishing and rollback.
- Inquisitor is the replacement for the former Isis delegated role and retains its full shared-theme authority: edit shared CSS, theme packs and layout profiles; preview; publish; and roll back shared theme releases. Inquisitors do not receive God mode or owner-only controls.
- Existing account identities, credentials, sessions, and audit principals remain distinct. Never merge people, credentials, sessions, or audit history to implement display titles.
- Inquisitor is the existing accepted partner plus active administrator, resolved server-side, logged, and revocable. It is not an alias for Lord Vader and does not grant God mode, owner-only controls, Cloudflare/GitHub administration, or unrestricted private member-data access.
- Ordinary members may choose from the themes and layout profiles made available to them and personalize their own profile using constrained, approved controls. Personal settings affect only that member's profile and never write shared CSS, theme source, global defaults, or another member's settings.
- No arbitrary member-authored CSS, scripts, or HTML. Personal appearance settings use validated tokens and allow-listed options.
- All authorization is enforced server-side and audited. Hiding controls in the UI is not security.

## Integration contract

Knightfall consumes versioned, reviewed Theme Engine assets and manifests. The engine supports realm/layout compatibility, safe runtime selection, preview isolation, fallback, publish, rollback, and audit metadata.

Do not bulk-delete or replace live Knightfall CSS until extraction, build, integration, and route-by-route desktop/mobile visual regression pass.

## Current state

This private repository was empty when connected. Architecture and governance are being established before source extraction. No production styling has been moved and no Knightfall deployment has been changed.

See docs/ARCHITECTURE.md, docs/ACCESS-CONTROL.md, docs/EXTRACTION-PLAN.md, docs/THEME-SCHEMA.md, and docs/CSS-OWNERSHIP.md.
