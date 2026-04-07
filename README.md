# Pranav Patil — Portfolio v2.0

A futuristic, cyberpunk-HUD style personal portfolio website.

---

## ⚡ Tech Stack

| Layer | Technology | Why |
|---|---|---|
| Markup | HTML5 (semantic) | Structure & accessibility |
| Styling | CSS3 (custom properties, animations, clip-path, backdrop-filter) | All visual effects, zero libraries |
| Logic | Vanilla JavaScript (ES6+) | Interactions, canvas, scroll |
| Graphics | Canvas API (2D) | Animated particle network background |
| Fonts | Google Fonts (Orbitron, Rajdhani, Share Tech Mono) | Futuristic HUD aesthetic |
| Icons | Inline SVG | No icon library needed |
| Resume | Native PDF embed via `<iframe>` | View + download in one |

**Zero frameworks. Zero build tools. Zero dependencies.**
Everything runs from a single `index.html` file.

---

## 🚀 Run Locally

### Option 1 — Just open it (simplest)
```bash
# Download the folder, then just double-click index.html
# OR right-click → Open with → Browser
```
> Note: PDF preview may not work with file:// in some browsers (Chrome blocks it). Use Option 2 for full functionality.

### Option 2 — Local server (recommended, 1 command)
```bash
# If you have Python (comes pre-installed on Mac/Linux):
cd pranav-portfolio-v2
python3 -m http.server 3000

# Then open: http://localhost:3000
```

### Option 3 — Node.js
```bash
cd pranav-portfolio-v2
npx serve .

# Then open: http://localhost:3000
```

### Option 4 — VS Code Live Server
1. Install the **Live Server** extension in VS Code
2. Right-click `index.html` → **Open with Live Server**

---

## 📁 File Structure

```
pranav-portfolio-v2/
├── index.html              ← Entire website (HTML + CSS + JS)
├── Pranav_Patil_Resume.pdf ← Resume file (embedded + downloadable)
└── README.md               ← This file
```

---

## 🌐 Deploy for Free

### GitHub Pages (recommended)
```bash
git init
git add .
git commit -m "init portfolio"
git remote add origin https://github.com/YOUR_USERNAME/portfolio.git
git push -u origin main
# Then: GitHub repo → Settings → Pages → Deploy from branch: main
# Live at: https://YOUR_USERNAME.github.io/portfolio
```

### Netlify (drag & drop)
1. Go to https://app.netlify.com/drop
2. Drag the entire `pranav-portfolio-v2` folder onto the page
3. Live in 30 seconds ✅

### Vercel
```bash
npx vercel
# Follow prompts — live in under 1 minute
```

---

## ✏️ Customisation

All content is in `index.html`. Search for these to update:

| What to change | Search for |
|---|---|
| LinkedIn URL | `linkedin.com/in/pranav-patil` |
| GitHub URL | `github.com/pra9patill` |
| Email | `patilpranav3656@gmail.com` |
| Phone | `77986 83656` |
| Resume file | Replace `Pranav_Patil_Resume.pdf` |

---

## 🎨 Design Features

- **Cyberpunk HUD aesthetic** — Orbitron font, cyan/orange/lime palette
- **Canvas particle network** — mouse-reactive, animated connections
- **Custom cursor** — smooth lagging ring + dot
- **Scanline overlay** — CRT monitor effect
- **Clip-path shapes** — angular futuristic card corners
- **Glitch animation** — hero name subtle glitch on interval
- **Radar ping** — animated timeline node effect
- **Scroll reveal** — Intersection Observer API
- **Counter animation** — KPI numbers count up on scroll
- **Active nav highlight** — updates on scroll position
- **Responsive** — works on mobile too

---

Built with ❤️ — Pure HTML/CSS/JS, no frameworks needed.
