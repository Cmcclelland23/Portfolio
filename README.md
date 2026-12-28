# camdenm.com

Plain HTML site hosted on Netlify. No build step is needed to publish.

- `index.html` is the home page. To add an app, copy one `<article class="card app-card">` block in the Apps section, then copy a file in `apps/` for its details page and add it to `sitemap.xml`.
- `styles.css` is generated. Change styles in `css/input.css`, or add new Tailwind classes to a page, then run:

```
npx tailwindcss@3 -i css/input.css -o styles.css --minify
```
