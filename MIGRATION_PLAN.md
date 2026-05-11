# Migration Plan: Blog-TR → Turtle Stack

## Overview
Migrate blog-tr from Bootstrap + Svelte 3 + GitHub Pages to the modern turtle stack (Svelte 5 + Tailwind 4 + DaisyUI + Vercel).

**Source Template**: `/home/harun/workspace/turtle/turtledev.io`
**Target Project**: `/home/harun/workspace/blog-tr`

---

## Current vs Target Stack

| Component | Current (blog-tr) | Target (turtle) |
|-----------|------------------|-----------------|
| Svelte | 3.54 | **5.0** |
| SvelteKit | 1.x | **2.22** |
| Styling | Bootstrap 5 | **Tailwind 4 + DaisyUI 5** |
| Code Highlight | Prism | **Shiki** |
| Adapter | adapter-static | **adapter-static** (later: adapter-vercel) |
| Deployment | GitHub Pages | **Vercel** |
| Analytics | None | **@vercel/analytics** |
| Icons | FontAwesome | **SVG inline** |

---

## Key Files to Copy/Reference from Turtle

### Configuration Files
1. ✅ `package.json` - dependencies (Svelte 5, Tailwind 4, DaisyUI, etc.)
2. ✅ `svelte.config.js` - mdsvex with Shiki, adapter config
3. ✅ `vite.config.ts` - Tailwind 4 Vite plugin
4. ✅ `src/app.css` - Tailwind 4 imports, DaisyUI theme config, prose styles

### Component Structure
5. ✅ `src/routes/+layout.svelte` - Svelte 5 syntax, theme store, SEO meta tags
6. ✅ `src/lib/components/Header.svelte` - Modern navbar with theme toggle
7. ✅ `src/lib/components/Footer.svelte` - Footer with SVG social icons
8. ✅ `src/lib/components/ThemeToggle.svelte` - Dark/light mode toggle
9. ✅ `src/lib/utils/theme.svelte` - Theme state management
10. ✅ `src/lib/config.ts` - Site configuration

---

## Migration Steps

### Phase 1: Backup & Preparation
**Time: 15 min**

- [ ] Commit current state to git
  ```bash
  cd /home/harun/workspace/blog-tr
  git add .
  git commit -m "Backup before migration to Svelte 5 + Tailwind"
  ```
- [ ] Create migration branch
  ```bash
  git checkout -b svelte5-tailwind-migration
  ```
- [ ] Backup package.json
  ```bash
  cp package.json package.json.backup
  ```

---

### Phase 2: Update Dependencies
**Time: 30 min**

- [ ] Copy dependencies from turtle's package.json
  ```json
  {
    "devDependencies": {
      "@sveltejs/adapter-static": "^3.0.9",
      "@sveltejs/kit": "^2.22.0",
      "@sveltejs/vite-plugin-svelte": "^6.0.0",
      "@tailwindcss/typography": "^0.5.15",
      "@tailwindcss/vite": "^4.1.13",
      "mdsvex": "^0.12.3",
      "prettier": "^3.4.2",
      "prettier-plugin-svelte": "^3.3.3",
      "prettier-plugin-tailwindcss": "^0.6.11",
      "shiki": "^3.13.0",
      "svelte": "^5.0.0",
      "svelte-check": "^4.0.0",
      "tailwindcss": "^4.1.13",
      "vite": "^7.0.4"
    },
    "dependencies": {
      "@vercel/analytics": "^1.5.0",
      "daisyui": "^5.1.25"
    }
  }
  ```

- [ ] Remove old dependencies
  ```bash
  npm uninstall @sveltejs/adapter-auto gh-pages svelte-preprocess
  ```

- [ ] Install new dependencies
  ```bash
  npm install
  ```

---

### Phase 3: Configuration Files
**Time: 30 min**

- [ ] **Copy vite.config.ts from turtle**
  ```typescript
  import tailwindcss from '@tailwindcss/vite';
  import { sveltekit } from '@sveltejs/kit/vite';
  import { defineConfig } from 'vite';

  export default defineConfig({
    plugins: [tailwindcss(), sveltekit()]
  });
  ```

- [ ] **Update svelte.config.js with Shiki highlighting**
  - Copy the mdsvex config from turtle
  - Use Shiki instead of Prism
  - Keep adapter-static initially

- [ ] **Create src/app.css**
  ```css
  @import 'tailwindcss';
  @plugin '@tailwindcss/typography';
  @plugin "daisyui" {
    themes: light --default, dark --prefersdark;
  }

  /* Custom prose styling */
  .prose {
    @apply text-base-content;
    max-width: none;
  }
  /* ... copy rest from turtle */
  ```

- [ ] **Remove old CSS**
  ```bash
  rm static/css/styles.css
  ```

---

### Phase 4: Create Config & Utils
**Time: 30 min**

- [ ] **Create src/lib/config.ts**
  ```typescript
  export const siteConfig = {
    name: 'Harun Reşit Zafer',
    title: 'Harun Reşit Zafer - Blog',
    motto: 'Bâki kalan bu kubbede bir hoş sadâ imiş',
    description: 'Personal blog',
    url: 'https://hrzafer.com',
    author: 'Harun Reşit Zafer',
    socials: {
      github: 'https://github.com/harunzafer',
      linkedin: 'https://www.linkedin.com/in/hrzafer',
    },
    keywords: 'blog, software, engineering'
  };
  ```

- [ ] **Create src/lib/utils/theme.svelte.ts**
  - Copy from turtle project
  - Manages dark/light theme state

---

### Phase 5: Migrate Components to Svelte 5
**Time: 2-3 hours**

#### 5.1 Root Layout (30 min)
- [ ] Update `src/routes/+layout.svelte`
  - Change to Svelte 5 syntax: `let { children } = $props();`
  - Import `../app.css`
  - Use `{@render children?.()}`
  - Add theme initialization
  - Add SEO meta tags from turtle

#### 5.2 Header Component (45 min)
- [ ] Rewrite `src/lib/components/Header.svelte`
  - Use Svelte 5: `$state`, `$derived`
  - Replace Bootstrap navbar with Tailwind/DaisyUI
  - Add mobile menu with toggle
  - Replace FontAwesome with inline SVG
  - Add ThemeToggle component
  - Update links: Anasayfa → /, Hakkında → /hakkinda, İletişim → /iletisim

#### 5.3 Footer Component (30 min)
- [ ] Rewrite `src/lib/components/Footer.svelte`
  - Replace Bootstrap grid with Tailwind flexbox
  - Replace FontAwesome with inline SVG icons
  - Keep LinkedIn and GitHub links
  - Use `siteConfig` for author name

#### 5.4 Theme Toggle (15 min)
- [ ] Create `src/lib/components/ThemeToggle.svelte`
  - Copy from turtle
  - Light/dark mode toggle button

#### 5.5 Home Page (30 min)
- [ ] Update `src/routes/+page.svelte`
  - Change `export let data` → `let { data } = $props()`
  - Replace Bootstrap classes with Tailwind
  - Style blog post list with cards or simple layout
  - Use DaisyUI components if desired

#### 5.6 Blog Post Page (30 min)
- [ ] Update `src/routes/[slug]/+page.svelte`
  - Update to Svelte 5 props syntax
  - Wrap content in prose class: `<article class="prose lg:prose-xl">`
  - Ensure Shiki code highlighting works

#### 5.7 FastSvelteAd (15 min)
- [ ] Review `src/lib/components/FastSvelteAd.svelte`
  - Should work as-is (no props/reactivity)
  - Optionally update to use Tailwind classes

---

### Phase 6: Remove Bootstrap
**Time: 30 min**

- [ ] Remove Bootstrap CSS file
  ```bash
  rm static/css/styles.css
  ```

- [ ] Search for remaining Bootstrap classes
  ```bash
  grep -r "container px-4 px-lg-5" src/
  grep -r "navbar navbar-" src/
  grep -r "col-md" src/
  ```

- [ ] Replace with Tailwind equivalents
  - `container px-4 px-lg-5` → `container mx-auto px-4 lg:px-5`
  - `row gx-4` → `flex gap-4`
  - `col-md-10` → `w-full md:w-10/12`

- [ ] Remove FontAwesome if no longer needed
- [ ] Update app.html to remove Bootstrap CDN links

---

### Phase 7: Update Package Scripts
**Time: 15 min**

- [ ] Update `package.json` scripts
  ```json
  {
    "scripts": {
      "dev": "vite dev",
      "build": "vite build",
      "preview": "vite preview",
      "format": "prettier --write .",
      "lint": "prettier --check ."
    }
  }
  ```

- [ ] Remove `deploy` script (will use Vercel)
- [ ] Remove `.nojekyll` and `CNAME` from build

---

### Phase 8: Testing
**Time: 1 hour**

- [ ] Run dev server
  ```bash
  npm run dev
  ```

- [ ] Test all pages:
  - [ ] Home page loads with blog posts
  - [ ] Blog post pages render correctly
  - [ ] Code blocks have syntax highlighting (Shiki)
  - [ ] Navigation works (all links)
  - [ ] Mobile menu toggle works
  - [ ] Theme toggle works (light/dark)
  - [ ] FastSvelteAd displays correctly

- [ ] Test responsive design:
  - [ ] Mobile (< 768px)
  - [ ] Tablet (768px - 1024px)
  - [ ] Desktop (> 1024px)

- [ ] Build for production
  ```bash
  npm run build
  npm run preview
  ```

- [ ] Check for console errors
- [ ] Verify no broken links or 404s

---

### Phase 9: Vercel Deployment
**Time: 45 min**

#### 9.1 Vercel Analytics (15 min)
- [ ] Add analytics to `src/routes/+layout.svelte`
  ```typescript
  import { inject } from '@vercel/analytics';
  inject();
  ```

#### 9.2 Deploy to Vercel (30 min)
- [ ] Install Vercel CLI
  ```bash
  npm install -g vercel
  ```

- [ ] Login and deploy
  ```bash
  vercel login
  vercel
  ```

- [ ] Or connect via Vercel Dashboard:
  - Go to vercel.com
  - Import from GitHub
  - Select blog-tr repo
  - Deploy

- [ ] Configure custom domain:
  - Add `hrzafer.com` in Vercel dashboard
  - Update DNS records:
    - A Record: `@` → `76.76.21.21`
    - CNAME: `www` → `cname.vercel-dns.com`

- [ ] Test deployment:
  - Visit deployed URL
  - Check all pages work
  - Verify analytics tracking

---

### Phase 10: Documentation
**Time: 30 min**

- [ ] Update README.md
  - Document new tech stack
  - Update development instructions
  - Update deployment info

- [ ] Create CHANGELOG.md (optional)
  - List major changes
  - Note migration to Svelte 5 + Tailwind

- [ ] Commit all changes
  ```bash
  git add .
  git commit -m "Migrate to Svelte 5 + Tailwind 4 + DaisyUI + Vercel"
  ```

- [ ] Merge to main
  ```bash
  git checkout main
  git merge svelte5-tailwind-migration
  git push origin main
  ```

---

## Total Estimated Time: 7-8 hours

### Breakdown:
- Phase 1: Backup (15 min)
- Phase 2: Dependencies (30 min)
- Phase 3: Config files (30 min)
- Phase 4: Config & utils (30 min)
- Phase 5: Components (3 hours)
- Phase 6: Bootstrap removal (30 min)
- Phase 7: Scripts (15 min)
- Phase 8: Testing (1 hour)
- Phase 9: Vercel (45 min)
- Phase 10: Docs (30 min)

---

## Success Criteria

✅ All pages render correctly
✅ Svelte 5 runes working
✅ Tailwind 4 + DaisyUI styling applied
✅ Code syntax highlighting with Shiki
✅ Theme toggle functional
✅ Mobile responsive
✅ Deployed to Vercel
✅ Custom domain working
✅ Analytics tracking
✅ No console errors
✅ Fast page loads

---

## Rollback Plan

If something goes wrong:
```bash
git checkout main
git branch -D svelte5-tailwind-migration
```

Or cherry-pick specific commits to keep partial progress.

---

## Notes

- **Tailwind 4**: Uses new `@import 'tailwindcss'` syntax in CSS
- **DaisyUI themes**: Configured directly in app.css
- **Shiki**: Better syntax highlighting than Prism, no runtime JS
- **Svelte 5**: New runes system (`$state`, `$derived`, `$props`)
- **Static adapter**: Keep initially, can switch to adapter-vercel later if needed

---

## Ready to Start?

Begin with **Phase 1: Backup & Preparation** and work through each phase sequentially. Each phase can be committed separately for easy rollback if needed.

Good luck! 🚀
