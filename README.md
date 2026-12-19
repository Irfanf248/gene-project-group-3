# IIUM Block TAU (E0) · Level 3 Navigator

A shareable, mobile-friendly interactive floorplan web app for IIUM Kulliyyah of Engineering (Block E0, Level 3), featuring:
- High-visibility architectural floorplan (zoom, pan, fire escape routes, room codes)
- Searchable directory of labs, classrooms, facilities, and **named lecturer offices**
- Click any room to view its **real front-door photo** (with tap-to-zoom lightbox)
- **Deep-link sharing** (`?room=lec-3-204`, `?room=gpcl`, etc.) with one-click Copy Link & WhatsApp Share

## How to Share Online for Free (30 Seconds)

### Option 1: Netlify Drop (Fastest — No Account Needed to Preview)
1. Go to https://app.netlify.com/drop
2. Drag and drop this entire **`e0-level3-app`** folder onto the page.
3. Copy the instant HTTPS link (e.g., `https://your-site.netlify.app`) and share it on WhatsApp/Telegram with your friends and juniors!

### Option 2: GitHub Pages (Permanent Free Link)
1. Create a free GitHub repository and upload the contents of `e0-level3-app` (`index.html`, `manifest.json`, and `photos/`).
2. Go to **Settings → Pages → Deploy from branch (`main` / root)**.
3. Share your permanent `https://<username>.github.io/<repo>/` URL!

### Option 3: Vercel
1. Run `npx vercel` inside `e0-level3-app` (or import the folder via Vercel dashboard).
