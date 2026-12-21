# Extraction Plan

## Phase 0: Governance and tooling
- [x] Create private repository and verify GitHub admin/read/write access.
- [x] Establish ownership and role contracts.
- [ ] Establish CI, package tooling, and preview build.
- [ ] Capture source commit SHAs and full styling inventory from Knightfall main.

## Phase 1: Inventory every styling source

Inventory CSS files, imports, inline style blocks, style attributes, CSS-in-JS, runtime style mutations, font imports, theme assets, and visual token definitions.

For each source record path, consuming routes, realm, ownership, duplicate/conflicting selectors, dependencies, and extraction destination.

Audit global foundations; existing Realm Theme Engine and Theme Crew; Celestial Sanctum, Moonology, Shadow Work, and realm hubs; Madhouse, Chaos Cartridge, Chaosphere, Creator Foundry; profile/auth/admin; standalone and embedded shells; PWA/offline asset lists.

## Phase 2: Build engine package

Implement manifest schema, strict validation, tokens, theme packs, layout profiles, realm compatibility, build output, immutable versioning, preview harness, CSS ownership lint, accessibility and visual regression checks, preview/publish/rollback contracts, and audit events.

## Phase 3: Celestial Sanctum complete theme families

Extract and unify Celestial Sanctum, Moonology, Shadow Work, and shared Celestial foundations. Preserve each distinct identity. Each must be selectable as a complete theme and compatible layout profile. Deduplicate shared tokens and components without flattening unique composition.

## Phase 4: Integrate every Knightfall realm

Every realm receives selectable theme and layout options through the same engine. Realm information architecture stays in Knightfall; visual presentation comes from Theme Engine.

## Phase 5: Cutover and enforcement

Integrate a pinned release. Run route, role, accessibility, responsive, offline, and visual regression tests. Verify production deployment and rollback. Remove legacy styling only after replacement is proven. Enforce: new CSS outside Theme Engine fails CI.

## Safety

Do not bulk-delete live CSS during inventory. Do not change production defaults before visual approval. Do not deploy unreviewed builds. Keep Knightfall production deployable throughout extraction.
