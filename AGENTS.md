# Cyber Compass (Cybersecurity-drafter-page) — Project Agent Guide

Personal cybersecurity web app built with **Drafter v2** (Python compiled to browser Pyodide via `.github/workflows/deploy.yml`), plus `style.css`, `theme.js`, and `private-tools.js`.

## Commands & Verification
- **Run Bakery tests without launching a server:**
  - Cross-shell: `python -c "import os, runpy; os.environ['DRAFTER_SKIP']='true'; runpy.run_path('main.py', run_name='__main__')"`
- **Run local dev server:** `python main.py` (serves on `http://127.0.0.1:8001`; note `start_server` hardcodes `port=8001` and `open_browser=True`, so it opens a desktop browser tab and collides across worktrees on port `8001`).
- **JS syntax check:** `node --check theme.js` and `node --check private-tools.js`.

## Drafter v2 & Pyodide Gotchas
- **Never put literal `</script>` inside Python strings:** Drafter embeds `main.py` inside `<script type="text/python">`; a literal closing tag breaks browser parsing even when CPython tests pass.
- **Guard top-level Bakery assertions in Pyodide:** Keep test execution guarded (`sys.platform != "emscripten"`) so visitor browsers do not fire 404s on startup.
- **Static JS caching:** Drafter's `add_website_js_file` loads JS post-boot (immune to hard reload in Brave) and rejects `?v=` query strings; use the `BOOT_SCRIPT` fingerprint/timestamp loader pattern already in `main.py`.
- **Drafter 960px container cap:** Override Drafter's container width explicitly when adjusting large-screen layouts, and visually verify compiled HTML/CSS via the `playwright` MCP at `1440px`, `820px`, and `360px` (never rely on mock HTML snippets or CPython tests alone).
- **Local vs CI version drift:** Check `drafter` version against `.github/workflows/deploy.yml` (CI installs `drafter>=2,<3` unpinned alongside `mypy`/`pylint`/coverage, whereas local Python may lag behind). Note `deploy.yml` triggers via `workflow_dispatch` unless `push:` is enabled.
- **External API & browser quirks:** XposedOrNot enforces a 25/hr per-IP cap and returns 429s without CORS headers—avoid hammering live lookups in test loops. Keep `<meta name="darkreader-lock">` in `BOOT_SCRIPT` so Brave + Dark Reader does not invert custom themes.
- **Large generated files:** Do not read minified `drafter.pyodide.js` or compiled `_site/index.html` in full; grep targeted snippets only.
