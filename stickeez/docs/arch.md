# Architecture

## Delivery
Single-file PWA. No build toolchain. Deployed to Netlify as static.

## Storage
`localStorage` per sticky, serialised as JSON:
```json
{
  "id": "uuid",
  "title": "FigJam export flow",
  "body": "• Paste-ready text format\n• One sticky → clipboard",
  "color": "yellow",
  "x": 120,
  "y": 80,
  "label": "UX"
}
```

## Structure Parsing Rules
| Input | Output |
|---|---|
| `-` or `•` prefix | Bullet `•` |
| `1.` prefix | Numbered list |
| `>` or `→` prefix | Action line `→` |
| `[ ]` or `☐` | Checkbox `- [ ]` |

## PWA
- `manifest.json` enables Add to Home Screen on iOS Safari
- `sw.js` caches all assets for offline use
- No push notifications or background sync in v1

## PWA vs Native Decision Point
Test ink fidelity on real iPad Pro after v1. If Apple Pencil stroke
capture is insufficient in PWA, escalate to SwiftUI native wrapper.
