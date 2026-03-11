# AI Knowledge Sync System — Publicity & Deployment Plan

> Deploy `ai-knowledge-plan.html` as a public GitHub Pages site with a custom subdomain, optimized for all devices, and ready for sharing.

---

## 1. GitHub Pages Deployment

### 1.1 — Repository Setup

```bash
# Ensure the repo is public (required for free GitHub Pages)
# Go to: GitHub → Settings → General → Danger Zone → Change visibility → Public
```

**Rename the file to `index.html`** so GitHub Pages serves it as the homepage:

```bash
cp ai-knowledge-plan.html index.html
git add index.html
git commit -m "Add index.html for GitHub Pages"
git push origin main
```

### 1.2 — Enable GitHub Pages

1. Go to **GitHub repo → Settings → Pages**
2. Under **Source**, select:
   - **Branch**: `main`
   - **Folder**: `/ (root)`
3. Click **Save**
4. Wait 1–2 minutes. The site will be live at:
   ```
   https://<username>.github.io/<repo-name>/
   ```

### 1.3 — Custom Subdomain Setup

**Recommended subdomain**: `knowledge.yourdomain.com` or `ai-sync.yourdomain.com`

#### Step A — DNS Configuration

Go to your domain registrar (Cloudflare, Namecheap, GoDaddy, etc.) and add a **CNAME** record:

| Type | Name | Value | TTL |
|------|------|-------|-----|
| CNAME | `knowledge` | `<username>.github.io` | Auto / 3600 |

> [!NOTE]
> If using Cloudflare, set proxy status to **DNS only** (grey cloud) initially to avoid SSL conflicts. You can enable proxying later once it works.

#### Step B — GitHub Pages Custom Domain

1. Go to **GitHub repo → Settings → Pages**
2. In **Custom domain**, enter: `knowledge.yourdomain.com`
3. Click **Save**
4. Check **Enforce HTTPS** (wait for the certificate to provision — can take up to 24 hours)

#### Step C — Add CNAME File

Create a `CNAME` file in the repo root:

```bash
echo "knowledge.yourdomain.com" > CNAME
git add CNAME
git commit -m "Add custom domain CNAME"
git push
```

#### Step D — Verify

```bash
# Check DNS propagation
dig knowledge.yourdomain.com CNAME

# Expected output should show:
# knowledge.yourdomain.com. IN CNAME <username>.github.io.

# Test HTTPS
curl -I https://knowledge.yourdomain.com
```

---

## 2. UI Improvements for Public Release

The current HTML is solid but needs polish for a public-facing audience. Here's what to improve:

### 2.1 — Mobile Responsiveness (Priority: HIGH)

The current `@media (max-width: 700px)` breakpoint covers basic layout changes, but several elements need improvement:

**Fixes needed:**

```css
/* Add a smaller breakpoint for phones */
@media (max-width: 480px) {
  .container {
    padding: 32px 16px;
  }

  h1 {
    font-size: 28px;
  }

  .stats {
    grid-template-columns: 1fr 1fr;
    gap: 1px;
  }

  .stat {
    padding: 16px;
  }

  .stat-num {
    font-size: 22px;
  }

  .arch-diagram {
    padding: 20px 16px;
  }

  .arch-node {
    min-width: unset;
    width: 100%;
    font-size: 11px;
    padding: 10px 14px;
  }

  .arch-arrow {
    transform: rotate(90deg);
    font-size: 14px;
  }

  .phase-content {
    padding: 20px 16px;
  }

  .phase-meta {
    padding: 20px 16px;
  }

  .start-section {
    padding: 24px 20px;
  }

  /* Make table horizontally scrollable */
  .decision-section {
    overflow-x: auto;
    -webkit-overflow-scrolling: touch;
  }

  table {
    min-width: 600px;
  }

  .footer {
    flex-direction: column;
    gap: 8px;
    text-align: center;
  }
}
```

**Also fix the existing 700px breakpoint** — the architecture flow arrows should rotate when stacked vertically:

```css
@media (max-width: 700px) {
  /* existing rules... */
  .arch-arrow {
    transform: rotate(90deg);
  }
}
```

### 2.2 — SEO & Social Sharing Meta Tags (Priority: HIGH)

Add to `<head>` for proper link previews on Twitter, LinkedIn, Slack, etc.:

```html
<!-- Primary Meta Tags -->
<meta name="title" content="AI Knowledge Sync System — Development Plan">
<meta name="description" content="A strategy to keep AI contextually aware of code changes using AST parsing, commit hooks, structured KNOWLEDGE.md, and MCP serving.">
<meta name="author" content="YOUR NAME">
<meta name="keywords" content="AI, knowledge management, code sync, AST, MCP, Claude, developer tools">

<!-- Open Graph / Facebook / LinkedIn / Slack -->
<meta property="og:type" content="website">
<meta property="og:url" content="https://knowledge.yourdomain.com/">
<meta property="og:title" content="AI Knowledge Sync System — Development Plan">
<meta property="og:description" content="Keep AI contextually aware of code changes across large monorepos and multi-repo environments.">
<meta property="og:image" content="https://knowledge.yourdomain.com/og-image.png">

<!-- Twitter -->
<meta property="twitter:card" content="summary_large_image">
<meta property="twitter:url" content="https://knowledge.yourdomain.com/">
<meta property="twitter:title" content="AI Knowledge Sync System">
<meta property="twitter:description" content="AST parsing + LLM summaries + MCP serving = AI that always knows your codebase.">
<meta property="twitter:image" content="https://knowledge.yourdomain.com/og-image.png">
```

### 2.3 — OG Image (Priority: HIGH)

Create an `og-image.png` (1200×630px) for social sharing previews. It should show:
- The project title "AI Knowledge Sync System"
- The architecture flow diagram (simplified)
- Dark background matching the site design
- Your brand / GitHub handle

### 2.4 — Favicon (Priority: MEDIUM)

Add a favicon. Minimal approach using an SVG emoji:

```html
<link rel="icon" href="data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><text y='.9em' font-size='90'>🧠</text></svg>">
```

Or create a proper `favicon.ico` and `apple-touch-icon.png` from your brand.

### 2.5 — Smooth Scroll & Anchor Links (Priority: MEDIUM)

Add `id` attributes to each section and a sticky navigation for quick jumping:

```html
<style>
  html { scroll-behavior: smooth; }
</style>

<!-- Add a minimal nav bar -->
<nav class="nav">
  <a href="#architecture">Architecture</a>
  <a href="#roadmap">Roadmap</a>
  <a href="#tech">Tech Stack</a>
  <a href="#risks">Risks</a>
  <a href="#start">Get Started</a>
</nav>
```

```css
.nav {
  position: sticky;
  top: 0;
  z-index: 100;
  background: rgba(10, 10, 15, 0.9);
  backdrop-filter: blur(12px);
  border-bottom: 1px solid var(--border);
  padding: 12px 32px;
  display: flex;
  gap: 24px;
  font-family: 'Space Mono', monospace;
  font-size: 11px;
  text-transform: uppercase;
  letter-spacing: 1px;
}

.nav a {
  color: var(--muted);
  text-decoration: none;
  transition: color 0.2s;
}

.nav a:hover {
  color: var(--accent);
}

/* Mobile hamburger at 700px */
@media (max-width: 700px) {
  .nav {
    overflow-x: auto;
    white-space: nowrap;
    -webkit-overflow-scrolling: touch;
    padding: 10px 16px;
    gap: 16px;
    font-size: 10px;
  }
}
```

### 2.6 — Dark/Light Mode Toggle (Priority: LOW)

Optional but impressive for a dev audience. Add a toggle button that swaps CSS variables:

```css
:root.light {
  --bg: #f8f8fc;
  --surface: #ffffff;
  --border: #e0e0e8;
  --text: #1a1a2e;
  --muted: #6b6b8a;
}
```

### 2.7 — Performance & Accessibility (Priority: MEDIUM)

```html
<!-- Preload fonts -->
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>

<!-- Add lang and a11y attributes -->
<html lang="en">
<meta name="theme-color" content="#0a0a0f">

<!-- Add ARIA labels to interactive elements -->
<div class="phase" role="article" aria-label="Phase 1: Foundation">
```

Also add `alt` text equivalents for the ASCII architecture diagram (use `aria-label` on the container).

### 2.8 — Analytics (Priority: LOW)

Add privacy-friendly analytics to track visitors:

**Option A — Plausible** (privacy-first, no cookies):
```html
<script defer data-domain="knowledge.yourdomain.com" src="https://plausible.io/js/script.js"></script>
```

**Option B — Simple page view counter** (no third-party):
Use GitHub API to track unique clones/visitors via repo insights.

---

## 3. File Structure for GitHub Pages

After implementing the above, the repo should look like:

```
research/
├── CNAME                              # Custom domain config
├── index.html                         # Main page (renamed from ai-knowledge-plan.html)
├── ai-knowledge-plan.html             # Original (keep as reference)
├── og-image.png                       # Social sharing image (1200×630)
├── favicon.ico                        # Browser tab icon (optional)
├── AI-KNOWLEDGE-SYNC-EXECUTION-PLAN.md
├── PUBLICITY_PLAN.md                  # This file
└── README.md                          # Repo description (also shown on GitHub)
```

---

## 4. Publicity & Sharing Strategy

### 4.1 — README.md for GitHub

Create a `README.md` that makes the repo attractive when people land on GitHub:

```markdown
# 🧠 AI Knowledge Sync System

> Keep AI assistants contextually aware of your entire codebase — automatically.

**[→ View the Plan](https://knowledge.yourdomain.com)**

## What is this?

A system that automatically extracts code structure via AST parsing, 
generates LLM-powered summaries of changes, and serves knowledge to 
AI assistants via MCP — so they always understand your codebase.

## Architecture

Git Commit → CI Hook → AST Parser → LLM Summary → KNOWLEDGE.md → MCP Server → AI

## Status

🟢 Plan phase — [See the full development plan](https://knowledge.yourdomain.com)
```

### 4.2 — Where to Share

| Platform | Approach | Timing |
|----------|----------|--------|
| **Twitter/X** | Thread explaining the problem + solution. Lead with a bold claim like *"Your AI assistant forgets your codebase every session. Here's how to fix that."* Include screenshot + link. | Day 1 |
| **Reddit** | Post to `r/programming`, `r/MachineLearning`, `r/ClaudeAI`, `r/LocalLLaMA`. Title: "I'm building a system to auto-sync codebase knowledge to AI assistants" | Day 1–2 |
| **Hacker News** | Submit as "Show HN: AI Knowledge Sync – Auto-update AI context from code changes". Keep title factual. | Day 2 |
| **LinkedIn** | Professional post: "Working on solving a real pain point for dev teams using AI coding assistants..." | Day 1 |
| **Dev.to / Hashnode** | Write a 5-min blog post: "Why AI Coding Assistants Forget Your Codebase (And How I'm Fixing It)". Embed the plan page. | Week 1 |
| **Discord** | Share in AI/developer communities: Claude Discord, Cursor Discord, AI-focused dev servers | Day 1–3 |
| **GitHub Topics** | Tag the repo with: `ai`, `developer-tools`, `mcp`, `code-analysis`, `ast`, `claude`, `knowledge-management` | Day 1 |

### 4.3 — Content Angles

Use these angles to grab attention on different platforms:

1. **The Problem**: *"Every time you start a new AI chat, it knows nothing about your codebase. Pasting README isn't enough."*
2. **The Solution**: *"What if every git commit automatically updated a structured knowledge file that AI reads?"*
3. **The Tech**: *"AST parsing + LLM summaries + MCP server = AI that always knows your code"*
4. **The Scale**: *"Works across multiple repos. Detects cross-repo breaking changes automatically."*
5. **Open Source**: *"The plan is public. Come build it with us."*

### 4.4 — Visual Assets to Create

| Asset | Size | Purpose |
|-------|------|---------|
| `og-image.png` | 1200×630 | Social link previews (Twitter, LinkedIn, Slack) |
| Architecture diagram PNG | 1600×400 | Blog posts, README |
| Phase timeline graphic | 1200×300 | Twitter thread, presentations |
| Mobile screenshot | 390×844 | Show mobile responsiveness |
| Screen recording GIF | 800×600 | Demo of the plan page with animations |

---

## 5. Execution Checklist

### Deployment (Do First)

- [ ] Rename `ai-knowledge-plan.html` → `index.html`
- [ ] Apply mobile CSS fixes (Section 2.1)
- [ ] Add SEO meta tags (Section 2.2)
- [ ] Add favicon (Section 2.4)
- [ ] Add sticky nav (Section 2.5)
- [ ] Create OG image and add to repo (Section 2.3)
- [ ] Create `CNAME` file with subdomain
- [ ] Push to GitHub
- [ ] Enable GitHub Pages (Settings → Pages → main branch)
- [ ] Configure DNS CNAME record at registrar
- [ ] Verify HTTPS is working on custom subdomain
- [ ] Test on mobile devices (Safari iOS, Chrome Android)

### Publicity (Do After Live)

- [ ] Create `README.md` with project intro + link
- [ ] Add GitHub topics/tags
- [ ] Create Twitter thread
- [ ] Post on Reddit (3 subreddits)
- [ ] Submit to Hacker News
- [ ] Post on LinkedIn
- [ ] Write Dev.to blog post
- [ ] Share in Discord communities

### Polish (Ongoing)

- [ ] Add analytics (Plausible or equivalent)
- [ ] Monitor GitHub stars and traffic
- [ ] Respond to comments/issues
- [ ] Iterate on page based on feedback
- [ ] Dark/light mode toggle (optional)

---

## 6. DNS Quick Reference

For the most common registrars:

**Cloudflare:**
1. Dashboard → Select domain → DNS → Add Record
2. Type: `CNAME`, Name: `knowledge`, Target: `<username>.github.io`, Proxy: DNS only

**Namecheap:**
1. Domain List → Manage → Advanced DNS → Add New Record
2. Type: `CNAME`, Host: `knowledge`, Value: `<username>.github.io.`, TTL: Automatic

**GoDaddy:**
1. My Products → DNS → Add → CNAME
2. Name: `knowledge`, Value: `<username>.github.io`, TTL: 1 Hour

> [!IMPORTANT]
> After adding the DNS record, it can take **up to 48 hours** to propagate globally, though most resolve within **15 minutes to 2 hours**. GitHub's HTTPS certificate provisioning can take an additional **few hours** after DNS resolves.

---

*Companion to [AI-KNOWLEDGE-SYNC-EXECUTION-PLAN.md](file:///Users/mac-098183/work/research/AI-KNOWLEDGE-SYNC-EXECUTION-PLAN.md)*
