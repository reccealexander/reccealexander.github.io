# Alexander Recce — Personal Site

Source code for [reccealexander.github.io](https://reccealexander.github.io/),
Alexander Recce’s personal website. It introduces my physics research and
computational interests, alongside running, guitar recordings, and drawing.

The homepage places my introduction in an interactive 3D landscape, with
selectable biomes and times of day, a groundhog, and a hanging CD player for
listening to guitar recordings. It is built with React, TypeScript, Three.js,
React Three Fiber, Tailwind CSS, and Vite.

## Local development

Use Node.js 22, matching the GitHub Pages workflow.

```bash
npm ci
npm run dev
```

Vite prints the local development URL. Other commands:

```bash
npm run build       # Check GLSL, type-check TypeScript, and build into dist/
npm run preview     # Serve the production build locally
npm run lint        # Run Oxlint
npm run check:glsl  # Check shader source
```

## Project structure

- `src/lib/copy.ts` — biography, contact links, guitar recordings, and drawing metadata.
- `src/lib/` — shared scene settings, routing, scroll behavior, and interaction helpers.
- `src/ui/` — page content, media players, menus, and scene controls.
- `src/three/` — the 3D landscape, plants, animals, and visual effects.
- `public/` — static assets, including audio and images.
- `scripts/` — shader checks and scene inspection utilities.
- `.github/workflows/` — GitHub Pages build and deployment workflow.

The current homepage uses the opening field scene. Earlier versions are
preserved in the `with-journey` and `with-bowling` Git tags.

## Deployment

Pushes to `main` trigger the GitHub Actions workflow, which installs dependencies,
builds the site, and deploys `dist/` to GitHub Pages. The workflow also copies
`index.html` to `404.html` so the client-side router can handle direct visits
to paths such as `/experience/…`.
