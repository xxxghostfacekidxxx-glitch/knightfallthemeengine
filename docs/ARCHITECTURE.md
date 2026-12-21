# Architecture

## Ownership boundaries

Theme Engine owns all CSS; design tokens; typography; colors; spacing; surfaces; backgrounds; borders; shadows; motion; focus, hover, active, and disabled states; responsive behavior; theme packs; layout profiles; realm-specific visual presentation; theme manifests; compatibility rules; versioning; preview; publish; rollback; and visual regression fixtures.

Knightfall owns routes, page semantics, feature behavior, application state, forms, data fetching, member identity, permissions, and business logic. Semantic markup and component structure remain with the feature owner. Visual presentation is supplied by Theme Engine.

## Runtime model

1. Theme Engine builds immutable, versioned assets and a manifest.
2. Knightfall loads a pinned, approved theme version and layout profile.
3. Runtime resolves the member's realm and selected theme/layout combination.
4. Compatibility is validated before applying presentation.
5. Failed theme loads fall back to the last known-good release.
6. Theme selection and publishing events are audited with actor, scope, version, and timestamp.

No arbitrary user CSS, unsanitized HTML, or executable theme scripts are accepted.

## Three independent dimensions

A theme describes visual language. A layout profile describes presentation structure and density. A realm defines feature information architecture.

Realm + Theme + Layout Profile = Rendered Experience.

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

This is a target structure, not a claim that extraction is complete.

## Deployment

Releases are versioned artifacts. Knightfall consumes a pinned release. Production must not load unreviewed repository head. Rollback restores the last known-good asset manifest without changing member data or feature APIs.
