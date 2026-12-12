# x-demo-docs

Documentation and demo site for the x-demo projects: Markdown reference pages under `docs/`,
standalone interactive pages under `demos/`, and the frames/GIFs both of them include under
`assets/`.

Nothing here is a build output — every page is written by hand and renders as-is on GitHub. The site
is served by GitHub Pages from this branch; the landing page is this README, rendered at the site
root.

> **Status: skeleton.** The layout, scripts and conventions are in place; the demo content is
> placeholder. Every screenshot or GIF that eventually lands here must come from a real run — no
> mockups, no fixtures.

## Layout

| Path | Nature |
|---|---|
| `docs/<topic>/<page>.md` | Markdown reference pages; one subject per file. GitHub renders them in place |
| `demos/index.html` | The demo index — lists each standalone page |
| `demos/<name>.html` | Standalone interactive pages, no build step, openable straight from the file system |
| `assets/<demo>/` | One directory per demo: frames named `<NN>-<slug>.jpg` in call order, plus the assembled GIF |
| `scripts/make-gif.mjs` | Composes a captioned GIF from a `steps.json`; the only script kept |
| `.agents/AGENTS.md` | Conventions for AI agents working here; not user-facing documentation |

## Viewing

The site is live at <https://builditnow.github.io/x-demo-docs/>. The demo index is at
[`demos/index.html`](demos/index.html).

A page that is not linked from the index or this README stays unreachable — GitHub Pages only serves
what it can find, so link every new page.

## License

MIT — see [LICENSE](LICENSE).
