# CSS Ownership Contract

## Rule

All styling authored for Knightfall production experiences is owned by the Knightfall Theme Engine repository.

Knightfall application source must not add new standalone CSS files, inline style blocks for visual presentation, inline visual declarations, runtime-injected visual CSS outside the engine, or page-specific visual overrides that bypass the theme/layout manifest.

## Allowed exceptions

- Semantic HTML attributes required for accessibility or behavior.
- Runtime state attributes/classes consumed by Theme Engine selectors.
- Temporary legacy stylesheets explicitly listed in the migration inventory with an owner and removal gate.
- Third-party vendor CSS only when registered, pinned, reviewed, and loaded through the Theme Engine build.

## Enforcement

CI must scan CSS files/imports, HTML style blocks and attributes, JavaScript style assignments and CSS injection APIs, CSS-in-JS, dynamically generated style tags, fonts, remote stylesheet imports, and PWA/offline caches.

Classify findings rather than blindly failing on legitimate dynamic geometry, canvas measurements, or registered vendor assets. Distinguish functional measurements from visual styling and route them through review.

The goal is one auditable styling system, not a fragile ban that breaks charts, canvas geometry, or accessibility.
