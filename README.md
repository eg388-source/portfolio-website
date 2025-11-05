# Personal Portfolio Website

A clean, responsive, accessible portfolio built with **HTML, CSS, and vanilla JavaScript**.  
Includes a mobile nav, simple carousel, and client-side form validation.

## Pages

- `index.html` — Home
- `about.html` — About Me
- `projects.html` — Projects (carousel + cards)
- `skills.html` — Skills
- `contact.html` — Contact (form validation)

## Run Locally

1. Download/extract the ZIP.
2. Open `index.html` directly in a browser **or** use a simple server:
   - Python 3: `python -m http.server 3000` then visit `http://localhost:3000`

## Deploy

### GitHub (Repo)
1. Create a new repository (e.g., `portfolio-website`) on GitHub.
2. Commit and push all files (HTML/CSS/JS + assets).

### GitHub Pages (Static Hosting)
1. In the repo: **Settings → Pages**.
2. **Source:** Deploy from a branch → select `main` and `/ (root)` then **Save**.
3. You’ll get a URL like `https://<username>.github.io/portfolio-website/`.

> If your site appears without styles/scripts on GitHub Pages, switch links to **relative** paths (e.g., `href="css/style.css"` and `src="js/main.js"`) or set your repo to serve from root. This template uses absolute-from-root (`/css/...`) for Vercel convenience; update to relative if needed for GitHub Pages root/subpath.

### Vercel
1. Go to Vercel, sign in with GitHub.
2. **New Project → Import** your portfolio repo.
3. Framework preset: **Other** (static).
4. Root directory: `/` (default). No build step required.
5. Deploy → you’ll get `https://your-project-name.vercel.app`.

## Customize

- Replace placeholder SVGs in `assets/img` with your screenshots.
- Update text content across pages.
- Add real project links.
- Tweak colors in `css/style.css` (`:root` variables).

## Accessibility & Best Practices

- Semantic HTML5 (`header`, `nav`, `main`, `section`, `footer`)
- Alt text on images, skip-to-content link, focus styles
- Mobile-first responsive CSS with media queries
- `prefers-reduced-motion` respected
- Keyboard-friendly nav & controls

## Acknowledgments
- Built as a template starting point. Replace names, links, and media with your own.
