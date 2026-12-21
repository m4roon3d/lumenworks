# lumenworks

Free, browser-based multi-track video editor (Premiere-style feature set, original name and design). Single file: `index.html` (vanilla JS, Canvas 2D, WebGL2 for LUTs, Web Audio, MediaRecorder export). No build step.

- Keep it one self-contained `index.html`; external loads only from Google Fonts.
- On-device storage is IndexedDB `lumenworks` (it copies data from the old `cutroom` database once). Never rename stores or keys without a migration.
- The same file is also published as the Claude artifact "lumenworks video editor"; keep both in step.
- Roadmap lives in the claude.ai project doc `claude/lumenworks-roadmap.md`.

## Ship
target: github-pages
merge: direct-to-main
checks: python3 -c "import re;s=open('index.html').read();open('/tmp/app.js','w').write(re.findall(r'<script>(.*?)</script>',s,re.S)[-1])" && node --check /tmp/app.js
release:
preview: GitHub Pages site after the "Deploy to GitHub Pages" workflow finishes
