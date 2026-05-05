# Shred — Install on Your iPhone

This is your complete, ready-to-deploy fitness app. Pick the path that fits you.

---

## 🔥 EASIEST PATH (no coding, ~5 minutes)

You'll deploy the app to a free URL, then add it to your iPhone home screen. You need a GitHub account and a Vercel account (both free, sign up with email).

### Step 1 — Put the code on GitHub

1. Go to **github.com → New repository**.
2. Name it `shred`, click **Create repository**.
3. On the new repo page, click **uploading an existing file**.
4. Drag every file from this folder (everything inside `shred-app/`) into the upload area.
5. Click **Commit changes**.

### Step 2 — Deploy to Vercel

1. Go to **vercel.com**, sign in with your GitHub account.
2. Click **Add New → Project**.
3. Find your `shred` repo, click **Import**.
4. Leave all defaults. Click **Deploy**.
5. Wait ~60 seconds. You'll get a URL like `https://shred-yourname.vercel.app`.

### Step 3 — Add to iPhone home screen

1. On your iPhone, open **Safari** (not Chrome — must be Safari).
2. Go to your Vercel URL.
3. Tap the **Share** button (square with arrow pointing up, at the bottom of Safari).
4. Scroll down, tap **Add to Home Screen**.
5. Name it "Shred", tap **Add**.

Done. Open it from your home screen — it runs full-screen like a real app, all your data saves automatically, works offline.

---

## 🖥 DEVELOPER PATH (if you have Node.js installed)

```bash
# Inside this folder:
npm install
npm run dev
```

Open the URL it prints. To deploy: `npm run build` produces `/dist` you can drop on Vercel, Netlify, Cloudflare Pages, or any static host.

---

## 📁 What's in this folder

```
shred-app/
├── public/
│   ├── icon-192.png          ← PWA icon
│   ├── icon-512.png          ← PWA icon (high-res)
│   ├── apple-touch-icon.png  ← iOS home-screen icon
│   └── manifest.webmanifest  ← PWA config
├── src/
│   ├── App.jsx               ← the entire app
│   ├── main.jsx              ← React entry point
│   ├── index.css             ← global styles + Tailwind
│   └── lib/storage.js        ← localStorage wrapper
├── index.html
├── package.json
├── vite.config.js            ← Vite + PWA plugin config
├── tailwind.config.js
└── postcss.config.js
```

---

## 🛠 Troubleshooting

**Icon doesn't show on home screen?**
Make sure you opened the site in Safari, not Chrome. Chrome on iOS can't add real PWAs.

**Data disappears?**
The app uses your iPhone's localStorage. It persists between visits but can be cleared if you wipe Safari data. To back up: open the app, take screenshots of your Calendar tab.

**Want to add Supabase sync later?**
The data shape is already JSON-friendly. Drop in a Supabase client, replace the `load`/`save` functions in `src/lib/storage.js` with Supabase calls. Suggested schema is in the SHRED-system.md companion doc.

---

## ⚡ Update the app

Edit anything in `src/`, push the change to GitHub, and Vercel auto-rebuilds. Your iPhone will pick up the new version on next open.
