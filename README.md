# Repo Radio

Repo Radio turns a GitHub user's recent public commits into a short, generative music track with a live canvas visualizer. Enter a username, then press Play to start the audio.

The four example accounts use bundled public snapshots, so their tracks work without GitHub API requests. Other fetched usernames are cached in the browser's local storage for 24 hours.

## Screenshot

![Repo Radio screenshot placeholder](screenshot-placeholder.svg)

## Run locally

Open `index.html` in a modern browser. No build step or server is required.

## Deploy with GitHub Pages

The workflow in `.github/workflows/pages.yml` deploys the static app whenever changes are pushed to `main`. In the repository, open **Settings → Pages**, then set **Build and deployment → Source** to **GitHub Actions**. The first deployment runs after the workflow is on `main`.

Vibe coded with GitHub Copilot Fusion
