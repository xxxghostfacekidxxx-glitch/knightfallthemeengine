# Access Control and Role Governance

## Authority model

**Lord Vader is the one and only God-mode authority.** This title maps to the single canonical, active Knightfall GOD account. No alternate account, former partner, administrator, collaborator, display name, or legacy flag can become Lord Vader or inherit God mode.

**Inquisitor replaces the former Isis delegated partner rank.** The accepted Inquisitor retains the complete former Isis delegated permission set. This includes the existing delegated development-lead and project powers, shared task/notes workflows, QA account operations, approved admin and Eye of Chaos workflows, and Theme Crew authoring, preview, publish, and rollback. It does not include God mode or owner-only controls.

Internal account IDs, credentials, sessions, accepted-partner records, and audit principals remain separate and immutable. Renaming a displayed rank must never merge identities or rewrite historical audit events.

## Lord Vader

Lord Vader has the sole GOD authority:
- Full Theme Engine source, CSS, theme packs, tokens, layout profiles, manifests, and integration settings.
- Grant, scope, suspend, and revoke Inquisitor access.
- Owner-level Knightfall controls, private vault, owner mailbox, Eye of Horus, and other explicitly GOD-only capabilities.
- Full production theme publishing and rollback authority.
- Review all audit and security events.

Resolve Lord Vader only from the authenticated, active canonical Knightfall GOD account. Never authorize by client-supplied title, username, email, public profile label, or a legacy Osiris string.

## Inquisitor

Inquisitor is the only delegated collaborator rank. It replaces the accepted Isis rank and retains its full existing delegated permissions.

In Theme Engine, Inquisitors may:
- Read and change shared Theme Engine source, CSS, design tokens, theme packs, layout profiles, and manifests.
- Create commits and proposed changes.
- Build and publish previews.
- Publish shared production theme releases and roll them back.
- Use the former Isis delegated Theme Crew and approved project workflows.

Inquisitors do not:
- Receive GOD mode, owner identity, or owner-only controls.
- Grant/revoke other Inquisitors or change the canonical GOD account.
- Transfer ownership, change root-role governance, or access owner-only vault/mailbox controls.
- Gain Cloudflare or GitHub organization administration, production secrets, or unrestricted private member data solely from the Inquisitor title.

The existing accepted partnership record plus active administrator status remains the source of the delegated Inquisitor grant during this compatibility phase. It is resolved server-side; a public title or client-provided flag is never sufficient.

## Member profile customization

All ordinary members may select any theme and layout profile made available to them and adjust approved profile appearance preferences, including supported accent palette, contrast, density, and layout options.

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
| Build/publish previews | Yes | Yes | No |
| Publish shared production theme release | Yes | Yes | No |
| Roll back shared production theme release | Yes | Yes | No |
| Grant/revoke Inquisitors | Yes | No | No |
| Change GOD-mode governance/owner controls | Yes | No | No |

## Enforcement requirements

- Enforce every capability in server-side API/service handlers and release pipelines.
- Deny by default when identity, accepted partnership, scope, or account status is missing or ambiguous.
- Resolve Lord Vader from the canonical active GOD identity, never a UI string.
- Resolve Inquisitor from the server-verified accepted partner record plus active administrator status.
- Separate profile-preference endpoints from shared-theme authoring endpoints.
- Validate profile values against a strict schema and token allow-list.
- Record actor ID, action, target, scope, before/after version, result, and timestamp in an append-only audit trail.
- Test negative cases: ordinary admin, moderator, creator, unaccepted invite, revoked partner, suspended user, forged title, and member attempts to edit another profile must all fail shared-theme write checks.
- Test that ordinary members can update only their own profile preferences and cannot affect any other profile or shared asset.

## Current Knightfall integration status

Knightfall's existing Theme Crew already grants the accepted, server-verified Inquisitor the complete former Isis delegated permission set, including shared-theme publishing and rollback. This is the intended current policy, not an authorization gap. The canonical active GOD account remains the only Lord Vader identity.

The current database and API retain internal compatibility identifiers such as `ai_handoff_partner`, `is_isis`, `ticker_osiris`, and `ticker_isis`. These are not user-facing role labels. Do not rename them with blind text replacement; any future cleanup must preserve accepted-partner records, account IDs, sessions, and historical audit events. The existing single accepted-partner slot is sufficient for the current one-Inquisitor arrangement; a multi-Inquisitor system would need a separate explicit assignment model. Current live status: one active GOD account, zero active Inquisitors, and the retained accepted-partner account is a standard Member. Its delegated access remains suspended until Lord Vader explicitly restores Administrator status.
