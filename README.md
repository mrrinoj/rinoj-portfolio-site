# Rinoj Portfolio Site (React + Vite + Tailwind)

This is a ready-to-deploy single-page website. No coding experience needed.

## 1) Deploy to Netlify (free)
1. Create a GitHub account at https://github.com (if you don't have one).
2. Create a new repository (e.g., `klmnko-inspired-site`).
3. Upload all files from this folder to the repository (drag & drop in GitHub → Add file → Upload files → Commit).
4. Go to https://netlify.com → Sign Up → "Add new site" → "Import from Git".
5. Connect your GitHub and select your repo.
6. Build settings (auto-detected, but use if asked):
   - **Build command:** `npm run build`
   - **Publish directory:** `dist`
7. Click **Deploy site**. After a minute, you'll get a live URL like `https://yourname.netlify.app`.
8. Change site name under **Site settings → Domain management**.

## 2) Deploy to Vercel (free)
1. Go to https://vercel.com → Sign in with GitHub.
2. Click **New Project** → import your GitHub repo.
3. Use defaults; Vercel detects Vite.
4. Click **Deploy**. Done.

## 3) Local preview (optional)
If you want to preview locally (optional):
- Install Node.js LTS from https://nodejs.org
- Open terminal in the project folder, then run:
```
npm install
npm run dev
```
Open the shown URL in your browser.

## Customize
- Change the brand name, text, and WhatsApp/email in `src/App.jsx`.
- Replace project videos by setting the `data-src` of each `<video>`.
- Tailwind styles are in `src/index.css`.
