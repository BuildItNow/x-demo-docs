# AGENTS.md — @x-demo/github-docs

This file is for **AI agents working in this repository**. It records what the repo is, its
conventions and the pitfalls that make its output wrong.

This file is the **single source of truth** for maintaining this repository — there is no
`README.md`. The human-facing landing page is `demos/index.html`, served by GitHub Pages; everything
an agent needs to know about structure, conventions and pitfalls is here.

> **Status: skeleton.** The directories, scripts and conventions are in place; the demo content is
> placeholder. Do not fill a placeholder by inventing an example — run the thing first.

---

## 1. What this repository is

A hand-written documentation site: Markdown reference pages plus standalone HTML pages, with **no
build pipeline and no test suite**. GitHub renders the Markdown directly and serves the HTML as-is,
so whatever is committed is what a reader sees.

There is deliberately **no second maintenance doc**: this file is the only one for agents, while
`README.md` is the user-facing landing page (GitHub auto-builds Pages from a branch only when a root
README exists, so it must stay). The two have different audiences — keep agent conventions here and
reader-facing prose there, and do not fork an explanation into both.

| Path | Nature |
|---|---|
| `.agents/AGENTS.md` | This file — the only maintenance doc for agents |
| `README.md` | User-facing landing page; required for GitHub Pages detection |
| `docs/<topic>/<page>.md` | Reference pages, one subject per file |
| `demos/index.html` | Human-facing demo index (the landing page); links each demo page |
| `demos/<name>.html` | Standalone interactive pages; must work from `file://` **and** from GitHub Pages |
| `demos/rehome/` | **Exception**: a built Vite bundle (React app), not a hand-written page — see §2a |
| `demos/rehome/assets/` | The bundle's hashed JS/CSS, **plus the walkthrough videos** (`rehome-walkthrough-full.mp4`, `…-2x.mp4`) — the only files here that are authored rather than built; linked from `demos/index.html` |
| `assets/<demo>/` | One directory per demo: `<NN>-<slug>.jpg` frames in call order, plus the assembled GIF |
| `scripts/make-gif.mjs` | Composes a captioned GIF from a `steps.json`. The only script kept |

`docs/` and `assets/` are empty in the skeleton and hold a `.gitkeep` so the layout is visible; drop
the `.gitkeep` once real content lands in that directory.

---

## 2a. The one built artifact: `demos/rehome/`

Rehome is a React app living in `../x-demo/packages/apps/rehome`. It cannot be hand-written here, so
this directory holds the output of its Vite build. Two rules follow from that, and both are load-
bearing:

- **Build with `--base=./`.** Vite's default emits absolute `/assets/…`, which resolves to the site
  root and 404s under the Pages subpath `/x-demo-docs/demos/rehome/`. Verify after copying that
  `index.html` references `./assets/…`.
- **It is HTTP-only, and that is acceptable here.** `<script type="module">` is blocked by browsers on
  the `file://` origin, so this page cannot satisfy the "works from `file://`" rule that governs the
  hand-written pages. Do not chase a config fix — no Vite setting changes module-origin policy. GitHub
  Pages serves it over HTTP, which is the target.

Do not hand-edit anything inside `demos/rehome/assets/`: it is minified output with hashed names, so
every change is lost on the next build. Change the source app and re-copy.

This repository holds **no implementation source** — only documentation plus scripts that drive the
published artifacts, so every asset can be regenerated.

---

## 2. Non-negotiable rules

### Every claim comes from a real run

Any screenshot, GIF, command output or measurement in this repo must come from an actual run of the
tool being documented. When writing an example, use a value a tool actually returned. If a number is
illustrative rather than measured, say so in the sentence.

### Judge from tool returns, not from claims

When documenting what happened, cite the return value that proves it — a summary line, a file
listing, an error message. A sentence saying "it worked" with no quoted evidence is not acceptable
here.

### Keep one subject in one file

Per-tool detail belongs to that tool's page; `demos/index.html` keeps the overview and the links. Do
not fork a second copy of an explanation — cross-reference instead, and refer to tools by their **full
name**.

---

## 3. Asset conventions

```
assets/<demo>/
├── <NN>-<slug>.jpg    Frames, named in call order so alphabetical == chronological
├── steps.json         The tool behind each frame
└── <demo>.gif         Assembled from the frames by scripts/make-gif.mjs   (acting demos only)
```

- **`steps.json` `image` fields are bare filenames**, resolved relative to the steps file itself —
  not repo-root paths. Keep it that way so the directory stays movable.
- Frames are written **by the tool call they show**: pass the output path in that same call, so the
  image and the tool log cannot disagree. There is no separate screen recorder.
- The caption strip names the **tool only**. Arguments are long and belong in prose; a solid opaque
  bar hid the page content underneath it, which is why the strip is translucent (`BAR_HEIGHT=48`, a
  three-stop gradient at `.15 → .45 → .72`, plus text-shadow). Verify legibility by comparing the
  composited raw YAVG against the frame's, rather than trusting a screenshot.
- GIF frame timing lives in `steps.json`; the sibling repos use 2.2 s per frame. Regenerate with
  `npm run gif:example` (`--steps` is required; `--out` defaults to the steps file's directory).
- Scratch output goes to `mkdtempSync(tmpdir())`, never into the repo.

### Video walkthroughs live beside their demo

The Rehome walkthrough MP4s sit in `demos/rehome/assets/` — next to the demo they show, not under the
repo-root `assets/` (which holds frames/GIFs only). They are **authored artifacts**: cut and captioned
outside this repo (see the source project's own notes), then copied in as-is. The 2× file is produced
from the full one with `setpts=0.5*PTS,fps=30` — regenerate it from the full cut rather than editing
either by hand, and keep both in sync when the full version changes.

### Relative paths depend on document depth

Docs live one level below the repo root, so a page in `docs/<topic>/` references `../../assets/...`,
while `demos/index.html` links demos and assets relative to itself. Check both render whenever a file
moves.

---

## 4. Editing conventions

- Markdown style follows the sibling docs sites: `---` between sections, tables over prose for
  comparisons, fenced blocks tagged `bash` / `jsonc` / `js` / `text`.
- Site prose is **English**: `demos/index.html` and the doc pages are written in English, including
  UI labels. Chinese appears only where it is data — a captured page title, a display name, a quoted
  tool return. Keep em dash and `·` usage consistent with neighbouring text.
- No trailing whitespace, no stray blank line at EOF.
- Commit message style: `# <module> - <summary>: <details>`.
- **Convention changes belong here, not in a second doc.** If a convention is worth recording, add it
  to this file; do not start another Markdown file at the root to hold it.

---

## 5. Verification before committing

There is **no CI and no test suite** here; local checks are the only line of defense.

```bash
# every link in README and the doc pages must exist (repo-root base); every href in the demo index
# must exist relative to demos/. Anything neither local nor external is broken.
grep -ohE '\]\([^)]+\)' README.md docs/*/*.md 2>/dev/null | sed -E 's/^\]\(//; s/\)$//' | sort -u | while read -r f; do case "$f" in http*) ;; *) [ -e "$f" ] || echo "MISSING $f";; esac; done
cd demos && grep -ohE 'href="[^"]+"' index.html | sed -E 's/^href="//; s/"$//' | sort -u | while read -r f; do case "$f" in http*) ;; *) [ -e "$f" ] || echo "MISSING $f";; esac; done; cd ..

# code fences must balance — an unbalanced fence silently swallows the rest of a section
grep -cE '^```' .agents/AGENTS.md docs/*/*.md 2>/dev/null   # every count must be even

# HTML pages must not depend on a dev server or an absolute path
grep -n '127\.0\.0\.1\|localhost\|/Users/' demos/*.html   # must report nothing

node --check scripts/make-gif.mjs

git add -A && git diff --cached --check; echo "ws=$?"   # must be ws=0
```

Use plain `grep` plus `[ -e ]` for asset-path checks — a complex `sed` pipeline produces
false-positive broken reports, and a glob written in prose (`assets/...`) is matched as if it were a
real path — filter those out rather than trusting the raw output. If no check covers a change,
**say so** rather than implying it was verified.

---

## 6. Pitfalls

1. **Do not link the deleted-or-not-yet-written page.** Grep for the path before adding a link; an
   unreachable page and a dead link look identical on GitHub until someone clicks it.
2. **No `README.md` means no rendered landing page at the repo root.** Intentional — the entry point is
   the Pages site (`demos/index.html`). Do not re-add a README to "fix" the bare file listing: two
   maintenance docs drift apart, which is why there is only one.
3. **A demo page that only works through a dev server is broken.** Verify with `file://` as well as
   over HTTP, since GitHub Pages serves files without any of the dev-server plumbing.
4. **`.DS_Store` is gitignored**; if one shows up in `git status`, it was tracked before the ignore
   rule and needs `git rm --cached`.
5. **A very long heredoc in one shell call risks a malformed tool-call payload**, and the write is
   then lost outright. Write large files with `filesystem_write_file`, or split into several smaller
   calls. The same applies to `filesystem_edit_file`: an oversized `edits` array gets truncated and
   drops required fields — send several small edits calls instead.
6. **Placeholder text outlives its author.** While this repo is a skeleton, keep the `placeholder`
   markers visible rather than replacing them with plausible-sounding prose — a reader (or a later
   agent) must be able to tell measured from invented.

---

## 7. How changes take effect

This file is discovered at runtime when a directory here is touched, and cached per session. After
editing it (or a subdirectory's `.agents/AGENTS.md`), re-discover with self-domainbox's
`self_session_reload` — discovery dedupes by path within a session, so without a reload the new
content is not visible.
