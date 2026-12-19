# Software library site (forest glass theme)

A one-page site that lists your GitHub projects as cards, each with its latest release, download buttons, OS badges, search, category filters and sorting. The forest background is built into `index.html`.

## Files

- `index.html` is the whole site. This is the only file you must upload.
- `software.json` is optional. It lets you set nicer names, icons, categories, descriptions and screenshots, and pick featured projects.

## Setup

1. **Edit the `CONFIG` block** near the bottom of `index.html`. At minimum, set `owner` to your GitHub username. You can also change `title`, `eyebrow` and `tagline`.
2. **Publish a release** (with files attached) in each repo you want listed: Releases > Draft a new release > attach your installers > Publish.
3. **Upload to GitHub Pages.** Add `index.html` (and `software.json` if you use it) to the root of a repo, then Settings > Pages > Deploy from a branch > `main` / root. A repo named `YOUR-USERNAME.github.io` gives the cleanest URL.

## Choosing which projects appear

By default every public, non-fork, non-archived repo that has a published release is listed. In `CONFIG` you can narrow it:

- `topic: "downloads"` shows only repos tagged with that GitHub topic (add the topic on the repo's main page).
- `include: ["app-one", "app-two"]` shows only those repos.
- `exclude: ["some-repo"]` hides repos.
- `showForks: true` includes forks.

## software.json (optional)

Keys under `apps` are repo names. Every field is optional:

```json
{
  "featured": ["my-app"],
  "apps": {
    "my-app": {
      "name": "My App",
      "icon": "🌲",
      "category": "Utilities",
      "description": "Shown instead of the GitHub description.",
      "screenshot": "screenshots/my-app.png"
    }
  }
}
```

- `featured` projects appear first and span the full width.
- Without a `category`, the repo's main language is used.
- Screenshots are image files you upload next to `index.html`.

## Notes

- Repos need a published (non-draft) release, and must be public.
- The page asks GitHub for one request per repo, then remembers the result in the visitor's browser for 30 minutes. GitHub allows 60 unauthenticated requests per hour per visitor, so keep `maxRepos` reasonable.
- Name release files like `MyApp-windows.exe`, `MyApp-mac.dmg` and `MyApp-linux.AppImage` so the right download is highlighted for each visitor.
