# Theme and Layout Manifest Contract

A theme is a complete visual system. A layout profile is a compatible presentation arrangement. A realm is the feature domain and information architecture.

Illustrative manifest:

{
  "schemaVersion": 1,
  "id": "celestial-sanctum",
  "name": "Celestial Sanctum",
  "version": "0.1.0",
  "status": "draft",
  "tokens": "themes/celestial-sanctum/tokens.css",
  "styles": ["themes/celestial-sanctum/theme.css"],
  "layouts": ["sanctuary", "journal", "guided-workspace"],
  "compatibleRealms": ["celestial-sanctum", "knightfall"],
  "accessibility": {
    "reducedMotion": true,
    "contrastReviewed": false
  }
}

This is illustrative, not a production-ready manifest. Implementation must validate paths, IDs, versions, realm/layout compatibility, asset types, and release status.

## Theme pack layers

- Design tokens: color, typography, spacing, radii, elevation, motion, focus.
- Foundations: normalization and shared semantic defaults.
- Surfaces: page, panel, card, navigation, modal, form.
- Realm identity: ornament, motifs, backgrounds, borders, icon treatment.
- Interaction: hover, active, selected, disabled, focus-visible.
- Responsive rules: mobile, tablet, desktop, wide.
- Accessibility: contrast, zoom, reduced motion, focus, forced colors.

## Layout profile layers

- Composition and content width.
- Navigation and sidebar arrangement.
- Density and spacing.
- Content hierarchy and responsive reflow.
- Form, list, card, journal, and workspace arrangements.

Do not encode application behavior or permissions in CSS.
