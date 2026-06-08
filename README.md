# Project Luna — Companion Website

A self-contained static website documenting Project Luna, a thrust vector controlled rocket build. No build step, no dependencies — plain HTML and CSS that works on any static host.

## Files

| File | Purpose |
|------|---------|
| `index.html` | Home: project overview, live phase status, latest updates, about |
| `build-log.html` | Dated engineering log (newest first) — the heart of the documentation |
| `videos.html` | The 12-episode video series with embeds and "tips" |
| `skills.html` | Skills matrix: skill → where shown → proof artifact → video |
| `style.css` | Shared styling for all pages |

## Preview locally

Just open `index.html` in a browser. (Or, from this folder, run `python3 -m http.server` and visit `http://localhost:8000`.)

## Publish on GitHub Pages

1. Create a GitHub repository (e.g., `project-luna`) and push these files to it (they can sit in the repo root or in a `/docs` folder).
2. In the repo, go to **Settings → Pages**.
3. Under **Build and deployment → Source**, choose **Deploy from a branch**.
4. Pick your branch (e.g., `main`) and the folder (`/root` or `/docs` to match where you put the files). Save.
5. After a minute, your site is live at `https://<your-username>.github.io/<repo-name>/`.

Tip: keeping the website in the same repo as your firmware, CAD, and Fritzing files makes the "built in the open" story tighter and gives you one link to share.

## Keeping it updated

- **After each work session**, add a build-log entry. Copy the template block in `build-log.html` (marked with an HTML comment), paste it at the top of the timeline, and fill it in. Honest failures are the most valuable entries.
- **When a video publishes**, replace that card's thumbnail `<div>` in `videos.html` with a YouTube `<iframe>` embed, and update the home-page status badges.
- **Update phase status** on `index.html` by changing the `pill` class on each phase: `done`, `wip`, or `todo`.
- Swap the placeholder copy (marked with *italic author notes*) for real text, photos, and links.

## Customize the look

All colors live in the `:root` block at the top of `style.css`. Change `--accent`, `--blue`, and `--navy` to reskin the whole site at once.
