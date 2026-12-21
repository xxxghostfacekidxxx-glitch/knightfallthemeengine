# Architecture

## Ownership boundaries

Theme Engine owns all CSS; design tokens; typography; colors; spacing; surfaces; backgrounds; borders; shadows; motion; focus, hover, active, and disabled states; responsive behavior; theme packs; layout profiles; realm-specific visual presentation; theme manifests; compatibility rules; versioning; preview; publish; rollback; and visual regression fixtures.

Knightfall owns routes, page semantics, feature behavior, application state, forms, data fetching, member identity, permissions, and business logic. Semantic markup and component structure remain with the feature owner. Visual presentation is supplied by Theme Engine.

## Runtime model

1. Theme Engine builds immutable, versioned assets and a manifest.
2. Knightfall loads a pinned, Lord-Vader-approved theme version and layout profile.
3. Runtime resolves the member's realm and selected theme/layout combination.
4. Compatibility is validated before applying presentation.
5. A member's approved profile preferences are layered over the selected theme as validated, allow-listed tokens only.
6. Failed theme loads fall back to the last known-good release.
7. Theme selection, profile preference changes, authoring, preview, and publishing events are audited with actor, scope, version, and timestamp.

No arbitrary user CSS, unsanitized HTML, remote stylesheet URL, or executable theme script is accepted.

## Three independent dimensions

A theme describes visual language. A layout profile describes presentation structure and density. A realm defines feature information architecture.

Realm + Theme + Layout Profile = Rendered Experience.

Member profile preferences are a fourth, restricted personalization layer. They may adjust only approved tokens and options for the authenticated member's own profile. They cannot alter the shared theme, shared layout definitions, global defaults, or another member's view.

## Authorization boundary

- Lord Vader is the sole God-mode authority and maps to the canonical active Knightfall GOD identity.
- Inquisitor is the accepted delegated partner rank and retains former Isis capabilities, including shared CSS/theme/layout editing, preview, production publishing, and rollback.
- Lord Vader alone holds God mode and manages Inquisitor assignments. Inquisitors retain former Isis shared-theme publishing and rollback capabilities.
- All other members are read/select users for shared themes and write only their own constrained profile preferences.
- Role checks are server-side. UI visibility is never treated as authorization.

## Proposed package structure

src/
  core/          tokens, manifest schema, validation
  runtime/       theme resolution, loading, fallback
  themes/        complete theme packs
  layouts/       sanctuary, journal, workspace, dashboard, editorial
  realms/        realm compatibility metadata
  components/    reusable visual-only components
  governance/    capability and audit contracts
tests/
  schema/
  css-ownership/
  accessibility/
  visual/
  governance/
  profile-preferences/

This is a target structure, not a claim that extraction is complete.

## Deployment

Releases are versioned artifacts. Knightfall consumes a pinned release. Production must not load unreviewed repository head. Rollback restores the last known-good asset manifest without changing member data or feature APIs.
