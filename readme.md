# SONIQ STUDIO — Installable App

This folder is a **Progressive Web App (PWA)**. Users can install it on iPhone, Android, and desktop like a native app.

## Run locally

Any static server works. From this folder:

```bash
npx --yes serve -p 3000
```

or:

```bash
python3 -m http.server 8080
```

Open the URL in the browser (not as a raw file:// link) so the service worker and install prompt work.

## Install on a phone

1. Deploy this folder to HTTPS (required for install).
2. Open the site in Safari (iPhone) or Chrome (Android).
3. **iPhone:** Share → Add to Home Screen  
4. **Android:** Menu → Install app / Add to Home screen  

## Publish (free options)

### Netlify
1. Go to https://app.netlify.com/drop  
2. Drag this whole `soniq-app` folder  
3. Get a live HTTPS link instantly  

### Vercel
```bash
npx vercel --yes
```

### GitHub Pages
1. Create a repo, upload these files  
2. Settings → Pages → deploy from main branch  

## App Store / Play Store

A PWA is not automatically on the App Store. Options:
- **PWABuilder** (https://www.pwabuilder.com) — wrap this site into store packages  
- **Capacitor / Cordova** — wrap in a native shell for full store submission  

Real Google/Apple login still needs your OAuth client IDs on a backend.
