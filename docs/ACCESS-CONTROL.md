# Access Control and Role Governance

## Authority model

Lord Vader is the one and only God-mode authority for Theme Engine. This role maps to the single canonical Knightfall GOD owner identity. No former partner, administrator, collaborator, or alternate account becomes Lord Vader through a display label or legacy permission.

Keep each person's internal account ID, credentials, sessions, role records, and audit principal separate. A display title must never merge identities or histories.

## Lord Vader

Lord Vader has full Theme Engine authority:
- Read and change all engine source, CSS, theme packs, tokens, layout profiles, manifests, and integration settings.
- Grant, scope, suspend, and revoke Inquisitor assignments.
- Publish and roll back production theme releases.
- Roll back production releases and change governance.
- Review all audit and security events.

Only the canonical GOD identity may satisfy Lord Vader authorization. Never authorize by client-supplied title, username, email, public profile label, or a legacy Isis/Osiris flag alone.

## Inquisitor

Inquisitor is the only collaborator role that can change shared Knightfall styling.

Default Inquisitor capabilities:
- Read Theme Engine source and documentation.
- Edit shared CSS, design tokens, theme packs, layout profiles, and manifests.
- Create commits or proposed changes.
- Build and publish isolated previews.
- Review compatibility, accessibility, visual regression, and audit reports.

Inquisitors cannot:
- Approve or publish production releases.
- Roll back production releases.
- Grant/revoke roles or change governance.
- Change Knightfall identity, member permissions, or business logic.
- Access Cloudflare administration, GitHub organization administration, production secrets, private member data, or Miss Chaos memories by virtue of this role.

An Inquisitor assignment is explicit, per account, scoped, logged, revocable, and granted only by Lord Vader. The role must not be automatically inherited from administrator, moderator, creator, former Isis/Osiris rank, or GitHub repository access. GitHub repository permissions are a separate control and must be aligned deliberately.

## Member profile customization

All ordinary members may use the theme and layout options that the site makes available to them, including approved profile-level appearance preferences such as theme selection, accent palette, contrast, density, and supported layout choices.

These preferences:
- Are stored as member-owned profile settings.
- Affect only that member's own profile/personalized view.
- Are validated against an allow-list and safe token schema.
- Cannot write CSS files, theme manifests, global tokens, shared defaults, another member's settings, or production assets.
- Cannot accept arbitrary CSS, JavaScript, HTML, remote stylesheet URLs, or executable content.

A member may select an available complete theme without gaining permission to edit that theme.

## Capability matrix

| Action | Lord Vader | Inquisitor | Member |
|---|---:|---:|---:|
| Select an available theme for own profile | Yes | Yes | Yes |
| Change own approved profile appearance settings | Yes | Yes | Yes |
| Edit shared site CSS and theme source | Yes | Yes | No |
| Edit shared layout profiles and manifests | Yes | Yes | No |
| Build/publish isolated preview | Yes | Yes | No |
| Approve/publish production theme release | Yes | Yes | No |
| Roll back production theme release | Yes | Yes | No |
| Change God-mode governance/owner controls | Yes | No | No |
| Change God-mode governance/owner controls | Yes | No | No |
| Change governance or integration secrets | Yes | No | No |

## Enforcement requirements

- Enforce every capability in server-side API/service handlers and release pipelines.
- Deny by default when identity, assignment, scope, or status is missing or ambiguous.
- Resolve Lord Vader from the canonical active GOD identity, never a UI string.
- Resolve Inquisitor from an explicit active assignment linked to the authenticated account.
- Separate profile-preference endpoints from shared-theme authoring endpoints.
- Validate profile values against a strict schema and token allow-list.
- Record actor ID, action, target, scope, before/after version, result, and timestamp in an append-only audit trail.
- Test negative cases: ordinary admin, moderator, creator, former Isis/Osiris flag, suspended user, forged title, and unassigned collaborator must all fail shared-theme write checks.
- Test that ordinary members can update only their own profile preferences and cannot affect any other profile or shared asset.

## Current Knightfall integration status

The target policy above is documented but is not yet active end-to-end in Knightfall's legacy Theme Crew. Its current main-branch Worker still grants the former accepted Isis partner shared-theme access. See [Knightfall Legacy Authorization Gap](KNIGHTFALL-LEGACY-AUTHORIZATION-GAP.md) for the verified source paths and controlled migration requirements. Do not claim the legacy system is compliant until the assignment-backed Inquisitor checks and negative tests are deployed.

## Migration compatibility

The Theme Engine policy does not silently rename or merge Knightfall's global roles. Any Knightfall-wide role change must be separately reviewed against server capability checks, QA identities, staff UI, API policies, task permissions, and historical audit data. Existing legacy capabilities must not leak into Theme Engine authorization.
