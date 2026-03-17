# notion-calendar
Customizable Notion Calendar
# 📅 Notion Calendar Widget

A beautiful, minimal calendar widget you can embed directly into Notion via GitHub Pages. Zero dependencies, fully customizable, events stored in browser localStorage.

![Preview](https://img.shields.io/badge/notion-embeddable-black?style=flat-square) ![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square) ![Size](https://img.shields.io/badge/size-single%20file-green?style=flat-square)

---

## ✨ Features

- **5 themes** — Light, Dark, Notion, Rose, Sage
- **7 accent colors** — click to switch instantly
- **Event management** — add & delete events per day, saved to localStorage
- **Week options** — start on Sunday or Monday, show/hide week numbers
- **Notion-ready** — paste the GitHub Pages URL as an `/embed` block
- **Zero dependencies** — single HTML file, no npm, no build step

---

## 🚀 Deploy to GitHub Pages (5 minutes)

### Step 1 — Fork or create the repo

```bash
git clone https://github.com/your-username/notion-calendar.git
cd notion-calendar
```

### Step 2 — Add the file

Drop `index.html` into the root of your repo.

```
notion-calendar/
└── index.html
```

### Step 3 — Push to GitHub

```bash
git add .
git commit -m "initial: notion calendar widget"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/notion-calendar.git
git push -u origin main
```

### Step 4 — Enable GitHub Pages

1. Go to your repo → **Settings** → **Pages**
2. Under **Source**, select `main` branch, `/ (root)` folder
3. Click **Save**
4. URL: `https://YOUR-USERNAME.github.io/notion-calendar/`

---

## 📎 Embed in Notion

1. Open any Notion page
2. Type `/embed` → select **Embed**
3. Paste: `https://YOUR-USERNAME.github.io/notion-calendar/`
4. Resize the block (~420px wide, ~600px tall recommended)

---

## 🎨 Customization

| Option | Description |
|---|---|
| Theme | Light / Dark / Notion / Rose / Sage |
| Accent color | 7 preset colors |
| Week numbers | Show ISO week number column |
| Start on Monday | ISO week start |
| Events panel | Show/hide events section |

All preferences persist via `localStorage`.

---

## 🛠️ Modify the code

Edit CSS variables in `index.html` to create your own theme:

```css
:root {
  --accent: #e8552a;
  --today-bg: #1a1917;
  --radius: 12px;
}
```

---

## 📄 License

MIT
