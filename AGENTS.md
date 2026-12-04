## Cursor Cloud specific instructions

This is a static personal landing page (single `index.html` with inline CSS/SVG). No build tools, package managers, or external dependencies.

### Running locally

```
python3 -m http.server 8080 --directory /workspace
```

Then open `http://localhost:8080/` in a browser.

### Notes

- No linting, testing frameworks, or build steps exist in this repo.
- The site is served by the Cloudflare Worker `emanuelg-dev` (static assets, config in `wrangler.jsonc`) on emanuelg.dev and www; every push to `main` deploys via GitHub Actions.
- Any static HTTP server works for local development (Python, Node `npx serve`, etc.).
