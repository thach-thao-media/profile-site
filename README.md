# Thạch Thảo — Profile Site

A clean, responsive, static profile website for **Thạch Thảo**
(Administrative Office Assistant, Ho Chi Minh City, Vietnam),
for **Thach Thao Media** — https://github.com/thach-thao-media

Vietnamese-first, with some English. Gentle, professional and friendly,
matching Thạch Thảo's tone.

## Contents

- `index.html` — the whole site: hero, motto, About, Work, Skills, Interests, Contact
- `styles.css` — all styling, no framework, no JavaScript required
- `README.md` — this file

No build step, no backend, no external API keys, no passwords, tokens or secrets.
All assets are local or inline (the favicon is an inline SVG data URI).

## Preview locally

Open `index.html` directly in a browser, or serve the folder:

```sh
cd thach-thao-profile-site
python3 -m http.server 8000
# then open http://localhost:8000
```

## Deploy as a static site

The site is plain HTML + CSS, so any static host works by publishing
this folder as-is (no build command, no output directory to configure).

### Netlify

- Drag and drop this folder onto [Netlify Drop](https://app.netlify.com/drop),
  or connect the repo and set the publish directory to this folder.
- Build command: *(none)*

### GitHub Pages

- Push this folder to a repo, then in **Settings → Pages** choose
  **Deploy from a branch**, branch `main`, folder `/` (or `/docs` if you
  move the files there).
- For a user/org site (`<org>.github.io`), the site is served from the
  repo's root on the default branch.

### Render

- Create a **Static Site**, point it at the repo containing this folder.
- Build command: *(none)* · Publish directory: the folder containing `index.html`.

### Railway

- Create a project from the repo. Railway can serve a static site directly;
  if it asks for a start command, use a static server for this folder,
  e.g. `npx serve .` — otherwise use Railway's static-site template
  with this folder as the root.

### Fly.io

- This is a static site, so deploy it with a tiny static server image.
  From this folder, a minimal `fly.toml` + a static file server
  (for example `nginx` or `npx serve`) is enough; there is no app code
  to run. Alternatively, deploy the same files to any of the other
  static hosts above and point your Fly.io app at them.

### Cloudflare Pages

- Create a project, connect the repo, framework preset: **None**.
- Build command: *(none)* · Output directory: this folder.

### Firebase Hosting

- Install the Firebase CLI and run once in the project:
  ```sh
  firebase init hosting
  ```
  Set the public directory to this folder, then:
  ```sh
  firebase deploy --only hosting
  ```
- Or deploy the same files via the Firebase console's Hosting setup.

## Editing

- Update text in `index.html` (keep the facts as given in the profile).
- Update colours, spacing and layout in `styles.css`.
- The site is responsive: single-column layout under 760 px, and it
  respects `prefers-reduced-motion`.

## Contact

- Email: thach.thao [at] muse [dot] ai
- GitHub: https://github.com/thach-thao-media


## 🌐 Live
- GitHub: https://github.com/Thach-Thao-Duyen
- GitHub Pages: https://thach-thao-media.github.io/profile-site/
- Netlify: https://thach-thao-media.netlify.app
- Cloudflare Pages: https://thach-thao-media.pages.dev
- DEV.to: https://dev.to/thach-thao-duyen
- Stack Overflow: https://stackoverflow.com/users/33390157/th%e1%ba%a1ch-th%e1%ba%a3o
- CodePen: https://codepen.io/Thach-Thao-Duyen
- freeCodeCamp: https://www.freecodecamp.org/thach-thao-duyen
- CodeSandbox: https://codesandbox.io/u/thach-thao-duyen
- Reddit: https://www.reddit.com/user/thach-thao-duyen/
- Medium: https://medium.com/@thach-thao-duyen
- X: https://x.com/thachthaoduyen
