# AGENTS.md — simple-tools

Simple, single-purpose web tools. Deployed via GitHub Pages at **https://tools.abrupt.app**.

## Project

- **Repo:** https://github.com/wespackham/simple-tools (branch `main`, HTTPS remote — SSH keys are not set up for GitHub on this machine; use `gh auth setup-git` if it breaks)
- **Hosting:** GitHub Pages, deploy-from-branch (`main` / root), custom domain `tools.abrupt.app` via the `CNAME` file
- **DNS:** `tools.abrupt.app` is a Cloudflare DNS record (CNAME → `wespackham.github.io`, **DNS only / grey cloud** — must not be proxied, or GitHub cannot issue its TLS cert)
- **Stack:** plain HTML/CSS/JS in a single `index.html`. No build step, no dependencies, no framework.

## Layout

- `index.html` — the whole site: styles, markup, and JS in one file
- `CNAME` — custom domain for GitHub Pages (managed by Pages settings; GitHub may commit/delete it automatically when domain settings change — don't delete it)

## Conventions

- Each tool is a self-contained block in `index.html` (currently one: Straighten Punctuation). Keep it that way unless the site grows.
- The punctuation conversion table lives in `CURLY_MAP` in the inline script. Add new mappings there (regex → replacement, applied in order). `buildMatcher()` combines `CURLY_MAP` (plus the space rule when compressing) into a single regex used for both converting and locating changes.
- Formatting must be preserved through any transformation: text is transformed only in text nodes, never in URLs/attributes, and pasted HTML is not otherwise rewritten.
- The input box keeps pasted text as-pasted (curly quotes etc. stay in the left pane); all conversion happens in `convert()` when building the output. The one exception is the defensive marker-free `straightenTree()` pass before copy. Don't reintroduce straightening on the input side — left-pane highlighting of original characters depends on it.
- Space compression ("Compress spaces" toggle, on by default) collapses runs of 2+ plain spaces (U+0020) to one, in text nodes only.
- Change highlighting uses the CSS Custom Highlight API: `convert()` wraps each change in temporary `span.chg-p` / `chg-s` markers in the output, turns them into `Range`s, then unwraps them (they must never survive into copied content — `collectChangeRanges` handles this). Left-pane highlights are computed directly over input text nodes without touching the DOM. Colors: amber `::highlight(chg-punct)`, blue `::highlight(chg-space)`.
- Highlight API usage must stay guarded (`typeof CSS === 'undefined' || !CSS.highlights || typeof Highlight === 'undefined'`) — jsdom has no `CSS` global at all, and older browsers lack the API.
- No external assets, trackers, or build tooling. Vanilla DOM APIs only.

## Workflow

- Commit messages: short imperative summaries (existing history is a good reference).
- After pushing to `main`, GitHub Pages rebuilds automatically (check: `gh api repos/wespackham/simple-tools/pages/builds/latest --jq .status`). Hard-refresh (Cmd+Shift+R) when verifying — browsers cache aggressively.
- Never commit secrets; there are none in this repo and none should ever be needed.

## Testing

No formal test suite. To verify changes, the established ad-hoc approach:

1. **DOM logic** — Node + `jsdom` in a scratch dir; extract the inline `<script>`, run it via `new JSDOM(html, { runScripts: 'dangerously' })` with the exposed-internals trick appended (`script.replace(/\}\)\(\);\s*$/, 'globalThis.__api = {...};\n})();')` — note: use `window.__api`, not `window.eval`, and it needs the trailing-newline source; see the working example under `/var/folders/9c/2173n7v57_lf3ppw1wrwc5x00000gn/T/opencode/spaces-test/test.js`). jsdom has no `CSS` global, so the guards matter here.
2. **End-to-end in real Chrome** — Node + `puppeteer-core` pointed at `/Applications/Google Chrome.app/Contents/MacOS/Google Chrome`, serve the folder with `python3 -m http.server`, simulate a `ClipboardEvent('paste')` with `DataTransfer` containing rich HTML, click Copy, read `navigator.clipboard.read()`, and assert no curly characters (`\u2018\u2019\u201C\u201D\u2026`) survive and no `chg-` markers leak (en dashes `\u2013` and em dashes `\u2014` are deliberately retained, not converted). Grant `clipboard-read`/`clipboard-write` permissions via the browser context. In a real Chrome also assert `CSS.highlights` contains registered `chg-punct`/`chg-space` ranges (see the e2e example in the same scratch dir).

Known browser notes: the straightening pipeline was verified in headless Chrome; Safari may need the TreeWalker to be created from `root.ownerDocument` (already done — keep it that way). Space compression only applies to plain spaces (U+0020); NBSP and tabs are deliberately untouched.

## Do not

- Do not commit unless asked.
- Do not reintroduce a dark theme: pasted word-processor content often hardcodes `color:#000000` and becomes unreadable on dark backgrounds. The UI is intentionally light-only.
