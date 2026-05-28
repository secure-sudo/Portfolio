# Gopi Krishna K — Portfolio Website

A modern, production-ready personal portfolio website for a Cybersecurity Professional, built with React + Vite + TypeScript + Tailwind CSS + Framer Motion.

## 🔗 Live Demo

Deploy it → [Vercel](https://vercel.com) | [GitHub Pages](https://pages.github.com)

---

## ✨ Features

- **Dark/Light mode toggle** — persisted in localStorage
- **Scroll progress indicator** — top bar shows reading progress
- **Scroll-to-top button** — appears after scrolling 400px
- **Loading animation** — cinematic intro loader
- **Type animation** — animated role titles in hero
- **Animated timelines** — collapsible experience cards
- **Responsive design** — mobile-first, works on all screens
- **SEO optimized** — meta tags, Open Graph, Twitter Card
- **Framer Motion animations** — staggered reveals, hover effects
- **Contact form** — with toast notifications (connect Formspree/EmailJS)

---

## 🗂️ Project Structure

```
portfolio/
├── public/
│   └── favicon.svg
├── src/
│   ├── components/
│   │   ├── Navbar.tsx         # Sticky nav with active section highlight
│   │   ├── Hero.tsx           # Animated hero with typing effect
│   │   ├── About.tsx          # Bio, education, expertise
│   │   ├── Skills.tsx         # Skill categories + proficiency bars
│   │   ├── Experience.tsx     # Collapsible timeline cards
│   │   ├── Certifications.tsx # Cert cards + frameworks
│   │   ├── Contact.tsx        # Contact form + info
│   │   ├── Footer.tsx         # Links and copyright
│   │   ├── Loader.tsx         # Intro loading screen
│   │   └── ScrollToTop.tsx    # Floating scroll-to-top button
│   ├── data/
│   │   └── index.ts           # All portfolio content — edit here
│   ├── hooks/
│   │   ├── useTheme.ts        # Dark/light mode hook
│   │   └── useScrollProgress.ts
│   ├── App.tsx
│   ├── main.tsx
│   └── index.css              # Global styles + Tailwind
├── index.html                 # SEO meta tags + fonts
├── vite.config.ts
├── tailwind.config.js
├── tsconfig.json
└── package.json
```

---

## 🚀 Getting Started

### Prerequisites
- Node.js 18+ 
- npm or yarn

### Installation

```bash
# Clone the repo
git clone https://github.com/your-username/portfolio.git
cd portfolio

# Install dependencies
npm install

# Start dev server
npm run dev
```

Open [http://localhost:5173](http://localhost:5173)

### Build for Production

```bash
npm run build
npm run preview  # preview the build locally
```

---

## 📝 Customization

**All portfolio content is in one file:** `src/data/index.ts`

Edit these exports:
- `personalInfo` — name, email, LinkedIn, GitHub, bio
- `skills` — skill categories and items
- `experience` — work history with responsibilities
- `certifications` — certs with org and year
- `education` — degrees with GPA
- `stats` — hero stats (years, tools, certs)

**Colors & Fonts:** `tailwind.config.js` and `src/index.css`

---

## 🌐 Deployment

### Vercel (Recommended — 1 click)

1. Push to GitHub
2. Go to [vercel.com](https://vercel.com) → Import project
3. Framework: **Vite** (auto-detected)
4. Deploy ✅

### GitHub Pages

```bash
# Install gh-pages
npm install -D gh-pages

# Add to package.json scripts:
"predeploy": "npm run build",
"deploy": "gh-pages -d dist"

# Add to vite.config.ts:
base: '/your-repo-name/'

# Deploy
npm run deploy
```

---

## 📬 Contact Form Setup

### Option A: Formspree (Free, no backend)

1. Create account at [formspree.io](https://formspree.io)
2. Create a form, get your endpoint URL
3. In `Contact.tsx`, replace the `handleSubmit` function:

```typescript
const response = await fetch('https://formspree.io/f/YOUR_FORM_ID', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify(form),
});
if (response.ok) setStatus('success');
else setStatus('error');
```

### Option B: EmailJS

1. Create account at [emailjs.com](https://emailjs.com)
2. `npm install @emailjs/browser`
3. Follow EmailJS React integration docs

---

## 🎨 Tech Stack

| Technology | Purpose |
|---|---|
| React 18 | UI framework |
| Vite 5 | Build tool |
| TypeScript | Type safety |
| Tailwind CSS 3 | Styling |
| Framer Motion | Animations |
| react-type-animation | Typing effect |
| react-intersection-observer | Scroll animations |

---

## 📄 License

MIT — free to use and customize for your own portfolio.

---

## 🤝 Credits

Designed and built for **Gopi Krishna K** — Cybersecurity Professional | CEH | ECSA
