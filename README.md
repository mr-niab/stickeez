[README.md](https://github.com/user-attachments/files/28756776/README.md)
# Stickeez

> Freeform sticky notes board for iPad Pro + Apple Pencil.  
> Write naturally → convert to structured text → export to FigJam.

## Deploy to Netlify
1. Push this folder to GitHub (`mr-niab/stickeez`)
2. Netlify → Add new site → Import from Git
3. Build command: *(blank)* | Publish directory: `.`
4. Deploy

## Install as PWA on iPad
1. Open deployed URL in Safari on iPad
2. Tap Share → Add to Home Screen
3. Launch from Home Screen for full-screen mode

## File Structure
```
stickeez/
├── index.html          # Main app
├── sw.js               # Service worker (offline)
├── netlify.toml        # Netlify config
├── README.md
├── CONTEXT.md          # Full product context
├── public/
│   ├── manifest.json   # PWA manifest
│   └── icons/          # icon-192.png, icon-512.png
└── docs/
    └── arch.md
```

## Next Steps
- Add `icon-192.png` and `icon-512.png` to `public/icons/`
- Copy `stickeez_udpate.html` into this folder and rename to `index.html`
