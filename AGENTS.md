# Preview deployment instructions

- Purpose: host a separate customer review copy on GitHub Pages. Success means all three pages and two policy PDFs work at the project URL.
- Stack: plain HTML, CSS, and JavaScript at the repository root. No dependencies or build step.
- Serve: `python3 -m http.server 4319 --bind 127.0.0.1`.
- JavaScript check: `node --check site.js` after deployment files are added. Lint and automated tests are not configured.
- Routes: `/`, `lectures/`, and `fees/`. Public assets are under `assets/` and policy PDFs under `documents/`.
- Retain draft labels, noindex, robots exclusion, and relative links.
- Import only the approved public-file allowlist. Never add source documents, email, internal notes, unused photos, credentials, or .env files.
- Preserve production separately. Do not modify or deploy the production repository from this checkout.
- After the initial scaffold, use feature branches and pull requests with Conventional Commit messages.
- Verify page links, images, mobile navigation, mobile layout, PDFs, and the deployed URL before reporting completion.
