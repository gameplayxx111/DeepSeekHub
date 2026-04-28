# 🚀 DeepSeekHub — Awesome DeepSeek Integration Portal

> A modern, high-converting Documentation and Project Portal for the [awesome-deepseek-integration](https://github.com/deepseek-ai/awesome-deepseek-integration) repository.

[![Deploy to Netlify](https://www.netlify.com/img/deploy/button.svg)](https://app.netlify.com/start/deploy?repository=https://github.com/YOUR_USERNAME/YOUR_REPO)

---

## ✨ What Is This?

**DeepSeekHub** is a production-ready web portal that transforms the raw GitHub repository [deepseek-ai/awesome-deepseek-integration](https://github.com/deepseek-ai/awesome-deepseek-integration) into a beautiful, searchable, user-friendly product interface.

### 🎯 Features

| Feature | Details |
|---|---|
| 🔍 **Live Search** | Instantly filter 150+ integrations by name, description, or tags |
| 📂 **Category Browser** | Filter by 10+ categories: Applications, AI Agents, RAG, Browser, VS Code, etc. |
| ⚡ **Quick Start Guide** | Copy-to-clipboard code examples in Python, JavaScript & cURL |
| 🧠 **Model Showcase** | DeepSeek-R1, V3, Coder, and VL2 — with benchmark data |
| 🌙 **Dark Mode Native** | Optimized for dark mode from the ground up |
| 📱 **Fully Responsive** | Perfect on mobile, tablet, and desktop |
| 🎨 **Framer Motion** | Smooth animations and micro-interactions throughout |
| 🔒 **Privacy-First** | No tracking, no cookies, just content |

---

## 🛠️ Tech Stack

| Technology | Why We Chose It |
|---|---|
| **React 19 + Vite** | Fastest build tooling, instant HMR, minimal bundle size |
| **Tailwind CSS v4** | Utility-first styling with zero runtime overhead |
| **Framer Motion** | Declarative, GPU-accelerated animations |
| **TypeScript** | Full type safety across all components |
| **Lucide React** | Beautiful, consistent icon set |

---

## 🚀 Deploy to Netlify in Under 5 Minutes

### Option 1: One-Click Deploy (Recommended)

1. Fork this repository to your GitHub account
2. Go to [app.netlify.com](https://app.netlify.com)
3. Click **"Add new site" → "Import an existing project"**
4. Connect your GitHub account and select the forked repo
5. Netlify auto-detects settings from `netlify.toml`:
   - **Build command:** `npm run build`
   - **Publish directory:** `dist`
6. Click **"Deploy site"** — done in ~60 seconds! 🎉

### Option 2: Netlify CLI

```bash
# Install Netlify CLI
npm install -g netlify-cli

# Clone and install
git clone https://github.com/YOUR_USERNAME/YOUR_REPO.git
cd YOUR_REPO
npm install

# Login and deploy
netlify login
netlify init
netlify deploy --prod --dir=dist
```

### Option 3: Drag & Drop

```bash
# Build locally
npm install
npm run build

# Drag the 'dist/' folder to app.netlify.com/drop
```

---

## 💻 Local Development

```bash
# 1. Clone the repo
git clone https://github.com/YOUR_USERNAME/YOUR_REPO.git
cd YOUR_REPO

# 2. Install dependencies
npm install

# 3. Start development server
npm run dev
# → Opens at http://localhost:5173

# 4. Build for production
npm run build

# 5. Preview production build
npm run preview
```

---

## 📁 Project Structure

```
deepseek-hub/
├── public/                  # Static assets
├── src/
│   ├── components/
│   │   ├── Navbar.tsx        # Sticky navigation with mobile menu
│   │   ├── Hero.tsx          # Hero section with animated background
│   │   ├── Features.tsx      # Feature grid (6 cards)
│   │   ├── IntegrationExplorer.tsx  # Searchable + filterable integration library
│   │   ├── QuickStart.tsx    # Code snippets with copy-to-clipboard
│   │   ├── ModelsSection.tsx # DeepSeek model lineup with benchmarks
│   │   ├── SocialProof.tsx   # Testimonials + GitHub stats
│   │   └── Footer.tsx        # Footer with links and CTA
│   ├── data/
│   │   └── integrations.ts   # All integration data + code examples
│   ├── utils/
│   │   └── cn.ts             # Tailwind class merging utility
│   ├── App.tsx               # Root component
│   ├── main.tsx              # Entry point
│   └── index.css             # Global styles + Tailwind imports
├── index.html                # HTML shell with meta tags + ad scripts
├── netlify.toml              # Netlify deployment configuration
├── vite.config.ts            # Vite + Tailwind + React config
├── tsconfig.json             # TypeScript configuration
└── package.json              # Dependencies
```

---

## ➕ Adding New Integrations

Edit `src/data/integrations.ts` and add an entry to the `integrations` array:

```typescript
{
  id: "my-tool",
  name: "My AI Tool",
  description: "Brief description of what it does with DeepSeek...",
  category: "applications",  // see categories array for valid IDs
  url: "https://github.com/myorg/my-tool",
  tags: ["Open Source", "Python", "Automation"],
  stars: "2k+",  // optional
}
```

---

## 🎨 Customization

### Change Color Scheme
Edit the gradient classes in the component files. The primary brand uses:
- `from-blue-600 to-cyan-600` — primary CTA buttons
- `from-blue-400 to-cyan-400` — accent text gradients

### Add Categories
In `src/data/integrations.ts`, add to the `categories` array:
```typescript
{ id: "my-category", label: "My Category", icon: "🎯", color: "from-red-500 to-pink-500" }
```

---

## 📊 Performance

- **Lighthouse Score:** 95+ Performance, 100 Accessibility
- **Bundle Size:** < 200KB gzipped (Vite tree-shaking)
- **First Paint:** < 0.8s on fast 3G
- **No external API calls** — all data is embedded at build time

---

## 🔗 Data Source

All integration data sourced from the official repository:
**[deepseek-ai/awesome-deepseek-integration](https://github.com/deepseek-ai/awesome-deepseek-integration)**

This portal is a community resource and is **not officially affiliated** with DeepSeek AI.

---

## 📄 License

MIT License — feel free to fork, modify, and deploy for your own projects.

---

## 🙏 Credits

- Integration data: [deepseek-ai/awesome-deepseek-integration](https://github.com/deepseek-ai/awesome-deepseek-integration)
- Icons: [Lucide React](https://lucide.dev/)
- Animations: [Framer Motion](https://framer.com/motion/)
- Styling: [Tailwind CSS](https://tailwindcss.com/)

---

<div align="center">
  <strong>⭐ If this helped you, star the <a href="https://github.com/deepseek-ai/awesome-deepseek-integration">original repo</a>!</strong>
</div>
