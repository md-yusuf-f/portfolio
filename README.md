# Portfolio

Personal portfolio site for Mohammed Yusuf.

This is a static single-page site built with plain HTML, inline CSS, and a small amount of inline JavaScript. It is intended for GitHub Pages, Netlify, or any static hosting platform.

Live at https://portfolio.safnetworks.com

## Highlights

- Hero section with a custom visual style
- TCS / American Express work: vulnerability remediation, .NET-to-Spring Boot migration, Java 8 to 21 upgrade
- Personal projects: PatchPilot, Falak
- Resume, GitHub, LinkedIn, and contact links
- Responsive layout for desktop and mobile

## Structure

```text
index.html          main site entry point
Yusuf_Resume.pdf    resume linked from the site
Yusuf_Resume.tex    LaTeX source kept in sync with the PDF
```

## Local preview

You can open `index.html` directly in the browser, or serve it with a simple static server.

```bash
python -m http.server 8080
```

Then open `http://localhost:8080`.

## Deployment

This project is suitable for:

- GitHub Pages
- Netlify
- Vercel static hosting

If you publish on GitHub Pages, keep `index.html` at the repository root.

## Featured repositories

- `falak-ai`
- `falak-finance-monitor`
- `markaz`

## Notes

- External dependencies are loaded from CDNs.
- Keep the site content in line with `Yusuf_Resume.pdf` when either changes.
