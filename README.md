# Thread & Family — Raksha Bandhan Site

A one-page Raksha Bandhan site built around your three family photos, with a
"rakhi thread" that scrolls through the memories and a small interactive
"tie a rakhi wish" moment.

## Files
```
rakhi-site/
├── index.html      ← the whole site (HTML + CSS + JS in one file)
├── vercel.json      ← minimal Vercel config
├── images/
│   ├── p1.jpeg       (graduation photo)
│   ├── p2.jpeg       (balcony photo)
│   └── p3.jpeg       (family mall selfie)
└── README.md
```

No build step, no dependencies — it's plain HTML/CSS/JS, so it deploys as a
static site.

## Deploy to Vercel (pick one)

**Option A — Vercel CLI (fastest)**
```bash
npm i -g vercel        # if you don't have it already
cd rakhi-site
vercel                 # follow the prompts, accept defaults
vercel --prod           # promote to your production URL
```

**Option B — Drag and drop**
1. Go to https://vercel.com/new
2. Drag the whole `rakhi-site` folder onto the page
3. Deploy — no settings need to change (it's a static project)

**Option C — GitHub**
1. Push this folder to a new GitHub repo
2. In Vercel, "Add New Project" → import that repo
3. Framework preset: "Other" / static — leave build command empty
4. Deploy

## Customizing
- Swap in more photos: drop them in `images/` and reference them in `index.html`.
- Edit the captions in the "Thread of Memories" section (search for `memory-copy`).
- Colors live at the top of the `<style>` block under `:root` — change the
  hex values there to retheme the whole site at once.
