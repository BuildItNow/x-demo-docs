<h1 align="center">x-demos</h1>

<p align="center">
  Interactive demos and their documentation.<br/>
  Every capture here comes from a real run.
</p>

<p align="center">
  <a href="#demos">demos</a> ·
  <a href="#docs">docs</a> ·
  <a href="#embedding">embedding</a> ·
  <a href="#license">license</a>
</p>

---

<!--
  SKELETON — fill in from a real run, do not invent content.
  The rule this repo inherits from its sibling docs sites: every screenshot, GIF and number
  must come from an actual execution of the thing being documented. If a value is illustrative
  rather than measured, say so in the sentence.
-->

Every screenshot and video in this repository was captured from a **real run** — no mockups, no
fixtures.

Demo documentation lives in `docs/`, one directory per demo — `docs/<topic>/<page>.md`. None is
written yet.

<!--
  Add a row here only once the page exists. An unreachable page and a dead link look identical on
  GitHub until someone clicks it.
-->

---

## Demos

<!--
  One section per demo. Each section: what was done, the GIF or frames, then the caption list
  naming the tool behind each frame. Cite the return value that proves the step worked — a
  sentence saying "it worked" with no quoted evidence is not acceptable here.
-->

### Example demo — replace this heading

<!--
  No demo assets are committed yet, so none is linked here — a dead link and an unreachable page
  look identical on GitHub. When you add the first demo:
    1. create assets/<demo>/ with <NN>-<slug>.jpg frames written by the tool call they show,
       plus steps.json listing the tool behind each frame;
    2. generate the GIF (npm run gif:<demo>) and only then add the
       ![caption](assets/<demo>/<demo>.gif) line here;
    3. list the caption order below, matching steps.json.
-->

Caption order (matches `assets/<demo>/steps.json`):

1. placeholder step
2. placeholder step

---

## Docs

Per-demo detail belongs to that demo's page under `docs/`; this README keeps the overview and the
demos. Do not fork a second copy of an explanation — cross-reference instead.

| Page | Covers |
|---|---|
| _none yet_ | add `docs/<topic>/<page>.md`, then link it here |

---

## Embedding

<!--
  If demos ship as embeddable bundles, document the mount contract here: file names, the global
  they expose, and how to mount. Keep names generic — nothing a client's site loads should carry
  their identity.
-->

```html
<div id="demo-app"></div>
<script src="/path/demo.js"></script>
<link rel="stylesheet" href="/path/demo.css">
<script>Demo.mount(document.getElementById('demo-app'));</script>
```

---

## License

MIT — see [LICENSE](LICENSE).
