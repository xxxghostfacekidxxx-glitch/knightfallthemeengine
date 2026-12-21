# CSS Ownership Contract

## Shared styling rule

All styling authored for Knightfall production experiences is owned by the Knightfall Theme Engine repository.

Knightfall application source must not add new standalone CSS files, inline style blocks for visual presentation, inline visual declarations, runtime-injected visual CSS outside the engine, or page-specific visual overrides that bypass the theme/layout manifest.

Only Lord Vader and the accepted, server-verified Inquisitor may change shared site CSS, theme packs, design tokens, layout profiles, or shared manifests. Inquisitor retains the former Isis shared-theme publishing and rollback capabilities. Lord Vader alone manages Inquisitor assignments and God-mode governance.

## Member personalization rule

Every member may select an available theme/layout and adjust the profile appearance controls the site exposes. These controls are profile-scoped, stored as member preferences, and resolved as safe token overrides.

Members must not be given a raw CSS editor. Never persist member input as stylesheet text, CSS selectors, arbitrary property names, URLs, markup, or executable code. Profile preference writes must be scoped to the authenticated member ID on the server, not an ID supplied by the client.

## Allowed exceptions

- Semantic HTML attributes required for accessibility or behavior.
- Runtime state attributes/classes consumed by Theme Engine selectors.
- Temporary legacy stylesheets explicitly listed in the migration inventory with an owner and removal gate.
- Third-party vendor CSS only when registered, pinned, reviewed, and loaded through the Theme Engine build.
- Functional geometry values used for canvas/chart positioning when they do not encode visual design; these must be documented and reviewed.

## Enforcement

CI must scan CSS files/imports, HTML style blocks and attributes, JavaScript style assignments and CSS injection APIs, CSS-in-JS, dynamically generated style tags, font imports, remote stylesheet imports, and PWA/offline caches.

Classify findings rather than blindly failing on legitimate dynamic geometry, canvas measurements, or registered vendor assets. Distinguish functional measurements from visual styling and route them through review.

The goal is one auditable styling system, not a fragile ban that breaks charts, canvas geometry, or accessibility.
