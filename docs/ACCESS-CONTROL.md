# Access Control and Role Governance

## Lord Vader

Lord Vader is the only privileged Theme Engine maintainer role. It can access the control plane, grant/revoke Inquisitor, change governance, approve and publish production releases, roll back releases, and change integration settings.

The former Osiris and Isis labels are replaced in Theme Engine UI. Existing account identities, credentials, sessions, and audit principals must remain distinct internally. A display-role rename must never merge two people or histories.

## Inquisitor

Inquisitor is a selectable, assignable collaborator role for trusted project collaborators.

Default capabilities:
- Read theme source and documentation.
- Review previews and compatibility reports.
- Submit comments and proposed changes.

Separately granted capabilities:
- theme.edit: edit theme source and manifests.
- theme.preview.publish: publish to isolated preview.
- theme.audit: view audit and validation reports.
- theme.release.request: request production release review.

Inquisitor does not receive production publishing, rollback, role management, secrets, Cloudflare administration, Knightfall owner powers, or access to private member data and Miss Chaos memories by default.

Every assignment is per account, scoped, logged, and revocable. Only Lord Vader can grant/revoke assignments and approve production publishing. All authorization is enforced server-side, never by hidden UI alone.

## Migration compatibility

Any Knightfall-wide role rename must be separately reviewed against server capability checks, QA identities, staff UI, API policies, task permissions, and historical audit data. Preserve identity, authorization, and audit semantics.
