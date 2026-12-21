# lumenworks

Free, browser-based multi-track video editor (Premiere-style feature set, original name and design). Single file: `index.html` (vanilla JS, Canvas 2D, WebGL2 for LUTs, Web Audio, MediaRecorder export). No build step.

- Keep it one self-contained `index.html`; external loads only from Google Fonts.
- On-device storage is IndexedDB `lumenworks` (it copies data from the old `cutroom` database once). Never rename stores or keys without a migration.
- The same file is also published as the Claude artifact "lumenworks video editor"; keep both in step.
- Android app: Capacitor 9 wrapper in `android/` (app id com.m4roon3d.lumenworks). `npm run sync` copies index.html into it. The page detects the native shell (`window.Capacitor`) and saves exports via the Filesystem + Share plugins; KeepAwake keeps the screen on while exporting.
- Signing: CI signs release APKs when repo secrets LW_KEYSTORE_BASE64, LW_KEYSTORE_PASSWORD, LW_KEY_ALIAS, LW_KEY_PASSWORD exist; otherwise it builds a debug APK.
- Roadmap lives in the claude.ai project doc `claude/lumenworks-roadmap.md`.

## Ship
target: github-pages + android-apk
merge: direct-to-main
checks: python3 -c "import re;s=open('index.html').read();open('/tmp/app.js','w').write(re.findall(r'<script>(.*?)</script>',s,re.S)[-1])" && node --check /tmp/app.js
release:
preview: GitHub Pages site after "Deploy to GitHub Pages"; APK on the GitHub release made by "Build Android APK"
