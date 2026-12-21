> **Expanded audit checkpoint (2026-12-21):** The Knightfall Theme Crew CI ran a whole-repository CSS inventory and passed. It detected **209 CSS files**. The audit artifact is GitHub Actions artifact `17454235440` from workflow run `50836542924`. The file inventory below is the earlier hand-curated starter list only; it is not complete. Merge the full artifact inventory before extraction, preserve route and realm mappings, and do not bulk-delete legacy CSS.

# Initial Knightfall Source Inventory

Inventory checkpoint: 2026-12-21. Source repository: xxxghostfacekidxxx-glitch/Knightfall, default branch main, inspected at commit 7457a7fa938b663d67a1cb85db2c27efee555b20.

This is a verified starting inventory, not yet an exhaustive repository-wide manifest. The existing read-only Theme Crew audit is the source for the broader CSS scan; this inventory records high-priority engine and Celestial sources that were individually read back.

## Existing shared engine / foundations

| Source | Bytes | Blob SHA | Initial disposition |
| --- | ---: | --- | --- |
| public/theme.css | 18,377 | c4f5fdf5c2c4cecef9331b7823f588dae213f624 | Extract canonical loader/foundation contract; do not move blindly |
| public/realm-theme-engine.css | 30,773 | d1d36fdd77fb49c6b80d758ac2040646478d881b | Primary engine source to extract |
| public/theme-crew.css | 8,714 | fa459541e9b4b749a122a08ad63beb38089d446b | Extract preset presentation rules |
| public/theme-crew-dashboard.css | 8,041 | e49c62bed0b44ca40aed8f1a8e90db1d8eba1c4e | Extract control-plane UI skin |
| public/global-design-controls.css | 4,723 | 83471ff2b64f5fadd276d84360356a1802a9f282 | Extract shared global tokens/control styling |

## Celestial Sanctum family

| Source | Bytes | Blob SHA | Initial disposition |
| --- | ---: | --- | --- |
| public/celestial-sanctum.css | 9,886 | 28a733476e02b171a245584ca54ce92bac0f2592 | Celestial Sanctum theme/layout source |
| public/celestial-sanctum-theme.css | 32,071 | c260a32d6365ef3c894c31fa729baf09e210613e | Main Sanctum visual package source |
| public/moonology.css | 8,585 | 4d3c2dddedf6d2753db14c8e850d10c33cbd138a | Moonology full theme/layout source |
| public/shadow-work.css | 1,083 | dd91c8ef89b5a6e2bd7ec60f7527ced0cc60571e | Shadow Work theme/layout source |
| public/realm-hubs.css | 9,777 | 7d98fb48f9049cc72326532be1a0b8a13d125897 | Shared realm hub presentation; classify selectors/dependencies |

## Other realm-specific styling found

| Source | Bytes | Blob SHA | Initial disposition |
| --- | ---: | --- | --- |
| public/force-realms.css | 3,479 | d921c53963a56db9ac1204512dc840a81c311a8a | Force realms theme/layout source |
| public/chaosphere-realm.css | 535 | 01d08fe6e38b15fda4bb07bf7402c8088f6f02e0 | Chaospheres source; inspect imported layers |

## Current Theme Forge / authorization observations

- Existing backend preset allowlist is in backend/src/theme-crew.js.
- Existing theme authorization is derived from server-side staff capabilities; backend/src/staff-capabilities.js currently keeps GOD and accepted Isis partner as distinct internal principals.
- Existing runtime is public/theme-crew-runtime.js; existing control UI is public/theme-crew-ui.js.
- Existing Theme Forge documentation says the runtime supports per-realm theme state and global design controls, but the actual CSS is still distributed across Knightfall's public directory.
- The Celestial Sanctum, Moonology, and Shadow Work pages still link their own CSS files. These are direct examples of the split styling ownership that this project is meant to eliminate.
- Theme Engine must retain the old preset IDs and API compatibility during the first extraction. Any new manifest/runtime protocol must be integrated with an explicit compatibility layer.

## Required next inventory pass

1. Run and preserve the complete Theme Crew CSS inventory artifact from Knightfall main.
2. Enumerate every HTML stylesheet link and CSS @import.
3. Scan inline style blocks, style attributes, CSS-in-JS, runtime style mutations, and third-party stylesheet URLs.
4. Map each stylesheet to every consuming route and PWA cache/preload entry.
5. Classify visual CSS versus functional geometry/measurement styles before moving.
6. Capture desktop/mobile screenshots for every affected realm before extraction.

No source CSS has been removed or moved yet. This is deliberate: the live Knightfall site remains unchanged until the replacement engine is built and verified.
