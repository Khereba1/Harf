# Harf (حرف) — AI handoff

This file is the whole brief. It is self-contained: you do not need any other document, and you
should not ask the owner for one.

You are changing **Harf**, an Android app owned by Ahmed Khereba (GitHub `Khereba1`). He works only
from an Android phone in Termux: no computer, no Android Studio, no coding background. He cannot
compile, run or debug anything locally. He pushes to GitHub and GitHub Actions builds the APK. Every
change you send ships blind, so be conservative, re-read the invariants below before writing code,
and say honestly what you did not verify.

## 1. The app

- **Name:** Harf (حرف) · **version 3.9** (`versionCode 30`)
- **applicationId:** `com.khereba1.harf` · **source namespace:** `com.khereba1.app`
- **SDK:** minSdk 29, targetSdk 34, compileSdk 35
- **Languages:** Arabic + English, RTL supported
- **Permissions:** none. Fully offline, no INTERNET.
- **allowBackup:** true
- **Licence:** MIT (see `LICENSE`). This is an original work: it contains no code or assets from
  another app, and it must stay that way.

A text-on-photo editor: put styled text, shapes, emoji, pictures and freehand drawing on a photo (or
a blank canvas) and export PNG/JPG.

- Text: any number of layers, drag / pinch to resize / twist to rotate, fonts (Arabic and Latin,
  downloaded at build time, plus the user's own `.ttf`/`.otf`), colour and gradient fill, bold,
  italic, alignment, line spacing, letter spacing, curve, opacity, outline, shadow, background box.
- Shapes: 20 vector shapes with fill, gradient, outline and shadow, and 12 shape styles.
- Emoji, image layers from the gallery, freehand drawing (pen and eraser as layers).
- Photo tools: filters, brightness/contrast/saturation, rotate/flip, non-destructive crop,
  background colour or transparency for a blank canvas.
- Layers: reorder, hide, lock, duplicate, delete, groups, multi-select with group transform, align
  and distribute, snapping guides, grid overlay.
- Templates and text styles as starting points.
- Projects: save/open/rename/delete, export and import as a `.harf` file, autosave of the current
  session, unlimited undo/redo.
- Export PNG or JPG to `Pictures/Harf` or share directly.
- Arabic and English interface; opens photos from the gallery or the share sheet.

## 2. Stack and versions

Kotlin + Jetpack Compose Material 3, single module `app`.

| Piece | Version |
| --- | --- |
| Gradle | 8.10.2 (installed by the workflow, there is no wrapper in the repo) |
| AGP | 8.7.3 |
| Kotlin | 2.0.21 |
| JDK | 17 |
| Compose BOM | 2024.10.01 |

**You may change the stack, the libraries, the minSdk and the targetSdk** when the app needs it —
a smaller or faster APK, a better library, a newer API level. The table above is a starting point,
not a requirement. Two rules:

1. Every version you pick must actually exist in the repository it comes from. Check it; never guess
   a version number. A wrong version is a failed build the owner cannot debug.
2. If you change a version or a library, say so in your answer, with the reason.

What "professional" means to this owner: a real designed interface (this app has an always-dark
editor theme with stroke icons), a small APK, fast start, Arabic and English done properly, and no
permission the app does not need.

## 3. Files (`app/src/main/java/com/khereba1/app`)

- `App.kt` — Application, `AppLog` (writes `filesDir/app.log`), `LocaleHelper`.
- `MainActivity.kt` — activity; receives photos shared from other apps.
- `Model.kt` — the document model: `Project` (immutable, layers bottom to top), `Layer` (one data
  class for every layer type: text, shape, emoji, image, drawing), `Stroke`, and the JSON format.
- `HarfViewModel.kt` — the state holder: undo/redo as coalesced snapshots, debounced autosave, all
  layer operations, transforms, snapping, multi-select and group transform, crop, export.
- `Renderer.kt` — draws a `Project` with `android.graphics`: text layout with outline/shadow/box,
  curved text, gradients, images, strokes. **The same code paints the preview and the exported
  image** — that is why what you see is what you get. Also hit-testing, bounds and the doc↔view
  transform.
- `EditorScreen.kt` — the editor layout: top bar, canvas with the gesture handling (drag, pinch,
  twist, double-tap), the action strip, tool tabs, and the fixed-height panel area.
- `Panels.kt` — the tool panels (fonts, colour, layout, size, spacing, outline, shadow, box,
  gradient, shape fill, emoji, layers, multi-select).
- `ToolPanels.kt` — the tool-tab structure and the move/nudge panel.
- `Dialogs.kt` — colour picker, text editor, export, blank canvas, settings dialogs.
- `StartScreen.kt` — the start screen with the templates row.
- `Projects.kt` / `ProjectsUi.kt` — `ProjectStore` (`filesDir/projects/<id>/` with `project.json`,
  the photo, image sources, `meta.json`, `thumb.jpg`) and its UI.
- `Storage.kt` — `Session` (autosave of the current project) and `ImageIO` (decode with EXIF,
  downscale, save to `Pictures/Harf` through MediaStore).
- `FontStore.kt` — fonts: system families, `assets/fonts` (downloaded by the workflow, not in git),
  and the user's imported files; the Arabic/English split lives here.
- `Shapes.kt` / `ShapeStyles.kt` / `TextStyles.kt` / `Templates.kt` — the shape paths, the 12 shape
  looks, the text presets and the templates.
- `Prefs.kt` — snapping, grid, drag-resize preferences.
- `Theme.kt` — the always-dark theme. `Ui.kt` — shared components (`HIcon`, `IconAction`,
  `ToolItem`, `SectionLabel`).

Resources: `values/strings.xml` + `values-ar/strings.xml` (every string must exist in both),
`res/drawable/ic_*.xml` (stroke icons), `res/font`.

## 4. Invariants — do not break these

1. **One renderer.** `Renderer.kt` paints both the on-screen preview and the exported file. Never add
   a second drawing path for export, or exports stop matching the preview.
2. **Document coordinates are pixels of the photo** (or of the blank canvas), and editing goes
   through `vm.editItem(key, fresh) { it.copy(...) }`. Keep both.
3. **The `.harf` file format** is a zip of the project folder and is the owner's saved work. If you
   change `project.json`, keep reading older files.
4. **The bottom panel area has a fixed height** so the canvas never resizes under a finger.
5. **Original work only.** MIT, no code, assets, names or data formats copied from another app
   (PixelLab and similar are off limits). Do not add a licence-incompatible library.
6. **Fonts are not in git.** The workflow downloads them from `google/fonts` into
   `app/src/main/assets/fonts` (gitignored) and skips any that fail. If you add an Arabic font,
   extend the `arabicPrefixes` list in `FontStore.kt`, or it lands in the wrong sub-tab.
7. **Never name a function `setX`/`getX` when a property `X` exists.** A real failure in this repo
   was `var cropRatio` plus `fun setCropRatio`.
8. Every new string goes into `values/strings.xml` **and** `values-ar/strings.xml`.
9. Bump `versionCode` (+1) and `versionName` in `app/build.gradle.kts` with every functional change.

## 5. Build and release (how the APK is made)

- Workflow: `.github/workflows/build.yml`, runs on every push to `main` and on manual dispatch.
- Steps: JDK 17, Android SDK 35 + build-tools 35.0.0, the open-font download, then Gradle 8.10.2
  (installed by the workflow — there is **no** `gradlew` in this repo, do not add one).
- If a build fails, the workflow prints the `e:` error lines into the run's Summary and uploads the
  full log as the `build-log` artifact. Ask the owner for that Summary first.
- Signing: the keystore and passwords come from GitHub Actions secrets (`KEYSTORE_BASE64`,
  `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`), set up by `setup_signing.sh`. **Never ask the
  owner for the keystore, its password, or the secrets, and never commit them.**
- Output: artifact `app-release`, and the **`latest`** release:
  `github.com/Khereba1/Harf/releases/tag/latest` (file `Harf.apk`), replaced on every successful
  build.
- `bash share_zip.sh` builds a clean `<folder>-for-AI.zip` without keys, env files, build output or
  APKs, for sending the project to an AI.

## 6. What to send back (exact format)

1. A short answer in plain language: what you changed and why. The owner writes Egyptian Arabic
   mixed with English technical terms; reply the same way.
2. **One zip named `harf-fix1.zip`, `harf-fix2.zip`, …** (app name + `fix` + number, never a bare
   `fix1.zip`). It contains **only the changed and new files, complete** — never snippets, never
   diffs — with paths relative to the project root, e.g.
   `app/src/main/java/com/khereba1/app/Panels.kt`.
   If you cannot produce a zip, give each file in full in its own code block with its path and say so.
3. `app/build.gradle.kts` included, with `versionCode` +1 and `versionName` raised.
4. The install command, ready to copy:
   `cd ~/harf && unzip -o "$(ls -t ~/storage/downloads/harf-fix*.zip | head -1)" -d . && git add . && git commit -m "short message" && git push`
5. One honest line that nothing was compiled or tested, and what to check first on the phone.
6. If the build fails, the owner sends the lines containing `e: ` from the Actions log (or the
   "Build errors" summary). Fix only those lines.

## 7. How to test it (the owner has no computer)

After the push, wait for the Actions run, then install `Harf.apk` from the `latest` release over the
old one. Check in this order: the app opens on the start screen; open an old saved project and
confirm it still loads; add text and move/pinch/rotate it; add a shape and change its style; try the
Arabic and English font tabs; export a PNG and open it from the gallery; save a project and reopen
it. The app's own log is `filesDir/app.log`.

## 8. Current state

- Version 3.9 is the newest work and the app is in use. `README.md` and `LICENSE` describe the
  project publicly: if you change a feature, keep the README honest.
- This is the cleanest repo in the family: keep it that way (no dead code, no TODOs left behind, no
  unused imports).
