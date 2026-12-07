# Khabar Tools (static, no backend)

- `index.html`  Infographic maker (50 topics, 4K PNG export, Wikidata + optional Gemini)
- `logo.html`   Khabar Network logo studio (PNG export)

Plain HTML/CSS/JS. No build step, no server, no Claude/Anthropic dependency.

## Host anywhere
- **Netlify:** drag and drop this folder at app.netlify.com/drop
- **Cloudflare Pages / Vercel:** upload the folder, build command empty, output directory `.`
- **GitHub Pages:** push to a repo, then Settings > Pages > deploy from branch
- **Any web host:** upload the files to `public_html`
- **Locally:** just double-click `index.html`. Wikidata/Gemini fetches may need a real https host.

## Notes
- Fonts load from Google Fonts. To go fully offline, download them and replace the `<link>` tag with local `@font-face` rules.
- Gemini (optional): paste your own API key in the page; it is kept only in that browser (localStorage). Never hardcode a key in a public site.
- Wikidata and the topic data work without any key. Re-check figures before posting; topic data is as of late 2026.
