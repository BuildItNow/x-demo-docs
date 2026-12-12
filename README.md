# x-demo-docs

Documentation and demo site for the x-demo projects: Markdown reference pages under `docs/`,
standalone interactive pages under `demos/`, and the frames/GIFs both of them include under
`assets/`.

The docs and the index are written by hand and render as-is on GitHub. The one exception is
`demos/rehome/`, which is a **built bundle** copied from `x-demo/packages/apps/rehome/dist` (see
below). The site is served by GitHub Pages from this branch; the landing page is this README,
rendered at the site root.

> **Status: one live demo, rest placeholder.** Rehome is published and working. Everything still
> marked `placeholder` is not yet real — do not fill a placeholder by inventing an example; run the
> thing first.

## Layout

| Path | Nature |
|---|---|
| `docs/<topic>/<page>.md` | Markdown reference pages; one subject per file. GitHub renders them in place |
| `demos/index.html` | The demo index — lists each standalone page |
| `demos/<name>.html` | Standalone interactive pages, no build step, openable straight from the file system |
| `demos/rehome/` | Built bundle (Vite) of the Rehome marketplace demo: `index.html` + hashed `assets/`. Not hand-written — regenerate by building the source and copying `dist/` in |
| `assets/<demo>/` | One directory per demo: frames named `<NN>-<slug>.jpg` in call order, plus the assembled GIF |
| `scripts/make-gif.mjs` | Composes a captioned GIF from a `steps.json`; the only script kept |
| `.agents/AGENTS.md` | Conventions for AI agents working here; not user-facing documentation |

## Publishing the Rehome bundle

Rehome is a React app, so unlike the hand-written pages it must be built and copied in — and it must
be built with a **relative** base, or its asset URLs resolve to the site root instead of
`/x-demo-docs/demos/rehome/`:

```bash
cd ../x-demo/packages/apps/rehome
pnpm exec vite build --base=./            # absolute /assets/ would 404 under Pages
cd -
mkdir -p demos/rehome/assets
cp ../x-demo/packages/apps/rehome/dist/index.html demos/rehome/
cp ../x-demo/packages/apps/rehome/dist/assets/*  demos/rehome/assets/
```

It is served over HTTP only: the bundle uses `<script type="module">`, and browsers refuse ES modules
under the `file://` origin. GitHub Pages is HTTP, so this does not affect the live site — but it means
the "openable straight from the file system" property of the hand-written pages does **not** apply to
this one.

## Viewing

The site is live at <https://builditnow.github.io/x-demo-docs/>. The demo index is at
[`demos/index.html`](demos/index.html).

Live demos:

- [Rehome — used items, delivered at one honest price](demos/rehome/index.html) — enter a ZIP and every
  card re-prices to a single delivered total.

A page that is not linked from the index or this README stays unreachable — GitHub Pages only serves
what it can find, so link every new page.

Walkthrough video (recorded from the live demo; captions burned in):

- [Rehome walkthrough — buyer & seller, one honest price](demos/rehome/assets/rehome-walkthrough-full.mp4)
  — 3:31, MP4. A [2× cut](demos/rehome/assets/rehome-walkthrough-full-2x.mp4) (1:46) is included for a
  quick pass.

## License

MIT — see [LICENSE](LICENSE).
