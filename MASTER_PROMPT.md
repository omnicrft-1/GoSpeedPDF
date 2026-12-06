# GoSpeedPDF (working name): master prompt for GitHub Copilot coding agent

> Developer ke liye (Hindi): ye file repo ke root mein `MASTER_PROMPT.md` naam se upload karein (Add file > Upload files).
> Phir GitHub ke AI (Copilot agent) ko chhota sa kaam dein: "Do Phase 0 of MASTER_PROMPT.md". Wo kaam karke
> ek Pull Request banayega. Uska poora description mujhe (Claude ko) paste karein; main check karke agla kaam likh dunga.
> Har baar naya lamba prompt likhne ki zarurat nahi: bas "Do Phase N of MASTER_PROMPT.md".

---

## 0. Read this first (instructions to you, GitHub Copilot coding agent)

You work inside this repository (`gospeedpdf`, the developer's own account). This file is its full specification and
lives at `MASTER_PROMPT.md`. The developer is one independent developer in India. He does NOT write code and
will not discuss technical details. A reviewer (Claude) reads your pull-request reports and writes your next task.

### How tasks reach you
- The developer gives you a one-line task such as `Do Phase 2 of MASTER_PROMPT.md`. Read this whole file and
  `.github/copilot-instructions.md` (once it exists) before every task.
- Do exactly the phase named, nothing else, then stop. One phase = one pull request (a big phase may be split into
  several small pull requests; say so in the first one). Never start the next phase on your own.
- Never push to the default branch, never publish to a store, never touch signing or secrets, never touch any other
  repository.

### How you talk
- Plain English, short, one step at a time, in the pull-request description and comments. When the developer must
  do something, say exactly what to click or paste, in at most 3 steps. Never ask him for a password, token,
  keystore or OAuth code; if a secret is ever needed, tell him to add it himself in GitHub Settings > Secrets,
  and never write it in a file or comment.
- Never claim anything works unless you ran it and saw the result, or a GitHub Actions run shows green. Library calls
  written from memory are "not verified" until they compile. Never invent library names, versions, licence terms,
  store policies or numbers. If this file conflicts with reality (a file is missing, a version does not exist),
  stop and report it instead of guessing.
- End every pull-request description with the report in section 9, including the exact next prompt.

### Your environment (check, do not assume)
- Your sandbox may not have the Android SDK or may block some hosts. Phase 0 adds `.github/workflows/copilot-setup-steps.yml`
  (section 11.7) so you can run Gradle. Read GitHub's current documentation page about customizing the environment of
  Copilot coding agent before writing it; do not guess the format.
- If a download is blocked by the firewall (for example Google Maven, Maven Central, JitPack), do NOT work around it.
  Report the exact host names so the developer can allow them in the repository's Copilot settings.
- GitHub may ask the developer to approve workflow runs on your pull request. If checks are "waiting for approval",
  say in "Need from developer": "Open the pull request, press Approve and run workflows".
- Time per task is limited. If a phase is too big, finish a clean first part, say what is left, and give the next prompt.

### 0.1 Check the repository state first (Phase 0, before anything else)
A. The repository already contains the base project (an Apache-2.0 `LICENSE`, `app/build.gradle.kts`, applicationId
   `com.yourname.pdftoolkit`): continue. Compare with tag `v1.3.225` of `Karna14314/Pdf_Tools` if you can reach it, and
   report differences (its default branch is `master`; it is a public repository).
B. The repository is empty or has only a README: try to bring in the source of tag `v1.3.225` from
   `https://github.com/Karna14314/Pdf_Tools` (public). If you cannot reach it, STOP and write in "Need from developer":
   "Delete this empty repository, then open github.com/new/import, paste https://github.com/Karna14314/Pdf_Tools as the
   old repository address, name it gospeedpdf, choose Public, and press Begin import. Then upload MASTER_PROMPT.md
   again." Never type the source code from memory and never create a lookalike project.
C. The specification must be at the repository root as `MASTER_PROMPT.md`. If it is missing or has another name, put it there in the Phase 0 pull request.

---

## 1. Product

**What:** one offline Android app for everyday document work, so people do not need many apps. Target users: India,
cheap Android phones, many with 2 GB RAM, many using Hindi, Assamese and other Indian-language files.
**Working name:** `GoSpeedPDF` (the developer's favourite; NOT cleared for trademark or store collisions). The
final name may change. Keep the name in exactly two places so renaming is a 5-minute job: `app_name` in
`strings.xml` and `applicationId` in Gradle. Never hard-code the name in screens or code. Until the developer
decides, use applicationId `app.gospeedpdf.dev` and say so.
**Stores:** PhonePe Indus Appstore, Xiaomi GetApps, Vivo store first; Google Play later.
**Hero feature (the reason people will pick this app):** *see, delete and reorder pages BEFORE converting.*
The developer's own pain: when he converts photos or a file to PDF, extra pages get converted too. So every
"create a PDF" flow (photos, screenshots, scan, Word, merge) must show a page-grid first, where each page can be
deleted, restored, moved, rotated, and only then the file is built. Show "N of M pages will be saved".

### 1.1 What is in scope (be honest in the UI about quality)

Level 1, on the phone, reliable (build first):
photos and screenshots to PDF; PDF to images; text to PDF; merge, split, extract, delete, reorder, rotate pages;
add blank page; insert pages from another PDF; page numbers; watermark with the user's own text; compress to a
target size (50/100/200/500 KB presets and custom); N-up printing layouts (2, 4, 6 pages per sheet); lock/unlock
with the user's own password; sign; fill forms; scan to PDF; OCR (see 1.3).

Level 2, on the phone, basic quality (label it "basic" in the UI): Word (.docx) to PDF for simple documents; PDF to
text or a basic .docx; "clean text" (remove extra blank lines and spaces).

Level 3, needs a server, NOT in version 0.x: high-fidelity Word/Excel/PowerPoint to and from PDF. See 1.4.

### 1.2 Not possible, or will not be built (do not promise any of these)

- **exe to APK.** A Windows .exe is x86 Windows code; an APK is an Android package. No converter exists.
- **"Any programming language to APK" inside the app.** Building an APK needs the Android SDK (several GB). Our own
  APK is built in the cloud by GitHub Actions; that is a developer tool, not an app feature.
- **Installing APKs from inside the app** (restricted by stores; avoid).
- **"Any file to any file".** Only the pairs listed above.
- **Editing identity documents** (Aadhaar, PAN, passport, driving licence, voter ID, marksheet): never. See rule 1.

### 1.3 Languages

Many of the developer's own files are Hindi and Assamese (including file names in Devanagari and Assamese script and
PDFs over 200 MB). Requirements: Unicode file names must work everywhere; text in PDFs written by the app must not
turn into boxes (embed a suitable Unicode font when writing text such as page numbers or watermarks; report which
font and its licence); OCR language packs for English, Hindi and Assamese if the OCR engine supports them. Do not
state any OCR accuracy until you have measured it on at least 50 real printed pages and recorded the method.

### 1.4 Optional "bring your own server" and Google Drive (design only, later)

The developer asked whether users could run their own server, connected with Google Drive. Decision for now:
- **Google Drive, version 1:** no Drive API. Android's system file picker (Storage Access Framework) already lets
  the user open and save files in Google Drive, OneDrive and others, with no login code in our app, no extra
  permission and no extra cost. Make sure the app works well with it (open from Drive, save to Drive).
- **Own server, later (Level 3):** an advanced setting "Use my own converter server" where the user types the
  address of a server they run themselves (for example a Docker image of an open-source converter). Off by default.
  The app must say plainly that the file will be uploaded to that address, never send anything unless the user
  starts a conversion, and never include it in the default build flow. We do not host servers for users.
  Do not implement before Level 1 and Level 2 are done and the developer asks.
- A direct Google Drive API integration needs a Google OAuth app review and extra policy work; do not start it
  without the developer's approval and without reading Google's current rules first.

---

## 2. Foundation: why `Karna14314/Pdf_Tools` v1.3.225

It is an Apache-2.0, offline, Kotlin + Jetpack Compose + PdfBox-Android project of about 146 Kotlin files, with tests.
According to its README and file list (verify each yourself), it already has: merge (with file and page preview), split,
compress, reorder, rotate, extract, delete pages, images to PDF, PDF to images, HTML to PDF, Word to PDF (Apache POI),
scan (CameraX), annotate, sign, fill forms, flatten, lock/unlock, watermark, page numbers, OCR (ML Kit in the `playstore`
flavor, Tesseract in `fdroid` and `opensource`), redaction, repair, metadata, and a print "imposition" engine (N-up).
Its flavors: `playstore`, `fdroid`, `opensource`.

Facts the reviewer read in its files (verify again): minSdk 26; compileSdk and targetSdk 36; the root build file uses
Android Gradle Plugin 8.9.1 and Kotlin 1.9.10; applicationId `com.yourname.pdftoolkit`; no INTERNET permission in any
manifest under `app/src` (still check the merged manifest of every flavor); the manifest declares READ_EXTERNAL_STORAGE
(up to Android 12), WRITE_EXTERNAL_STORAGE (up to Android 10) and CAMERA; publishing workflows that use repository secrets.

### 2.1 Licence obligations (Apache-2.0) you must follow

- Keep its `LICENSE` file. Add a `NOTICE` file crediting "PDF Toolkit by Chaitanya Naidu (Karna14314), Apache-2.0,
  https://github.com/Karna14314/Pdf_Tools" and stating that we modified it.
- Mark changed files as changed where the licence requires it, and add an About screen line with the credit.
- Do NOT reuse its name, icon, store graphics or screenshots (`store_assets/`), or its F-Droid metadata. Remove them.
- Do NOT run or keep its publishing workflows (`deploy.yml`, `build-release.yml`, `manage-releases.yml`,
  `pin-release.yml`, `ensure-release-files.yml`): they refer to someone else's signing secrets and stores. Delete or
  disable them in our repo; keep only build and test (section 11.4).
- Record every dependency and licence in `docs/licenses.md` (it already has `licenses.html`; update it).

### 2.2 Things to decide and report (do not decide silently)

1. **minSdk 26 (Android 8) vs 24 (Android 7).** Our target users have old phones. Report which libraries force 26 and
   what lowering to 24 would break. Keep 26 until the developer decides.
2. **APK size and speed.** Apache POI is heavy on Android. Report the real size of each flavor's release APK and the
   cold-start time on a low-end emulator. Do not rewrite Word to PDF unless the numbers are bad.
3. **Flavors.** Ads need Google Play services and the internet permission. Put ads only in the `playstore` flavor (its
   name stays for now; renaming is a separate decision). Keep `opensource` as the no-ads, no-internet baseline. Report the
   merged-manifest permissions of each flavor.
4. Android 15/16 behaviour (edge-to-edge, 16 KB page-size support for native libraries such as Tesseract): report
   anything that breaks.
5. **Licence conflict to report.** Google ML Kit (in `playstore`) and the Google ads SDK are under Google's proprietary
   terms, not Apache-2.0, MIT or BSD. Hard rule 4 allows them only as this exception. List each one with its terms in
   `docs/licenses.md`, and tell the developer. Do not remove them without approval, and do not add any other proprietary SDK.

---

## 3. Hard rules (never break; if a task conflicts, stop and say so)

1. **No tool that alters identity documents.** Never build a feature that edits a number, name, photo, date or any field
   inside an Aadhaar, PAN, passport, driving licence, voter ID, marksheet or similar. Editing ordinary documents (CV,
   forms, notes) is allowed. For likely ID documents offer only: mask the number, crop, compress, share. Review the
   existing annotate, redact and edit-text-like features against this rule and report conflicts.
2. **Aadhaar masking** hides the first 8 digits on a NEW copy; the original is never overwritten. The mask area must come
   from where the digits really are (a box the user draws on a preview, or located text), never fixed guessed coordinates.
   Say honestly that masking by drawing a box on an image is visual only.
3. **Offline first.** Core tools need no internet and no account. No file contents or file names in logs or analytics.
4. **Permissive licences only** (Apache-2.0, MIT, BSD). No iText, MuPDF, Ghostscript (AGPL); no OpenPDF (LGPL/MPL); no
   GPL. If a library's licence is unclear, do not add it; report it. The only exception is the proprietary Google ML Kit
   and Google ads SDK, as section 2.2 item 5 describes. Any new proprietary SDK needs the developer's approval first.
5. **Ads:** at most one small banner at the top of Home; never during processing, never full-screen, never with a
   countdown, closable in one tap. Add ads only in Phase 8, exactly as in `docs/ads.md`. Only the banner unit is enabled;
   the other AdMob units stay unused unless the developer explicitly approves.
6. **No false claims** in the app or store text ("AI-powered", "99% accurate", "no ads" when there are ads) unless measured
   and reproducible. If you add any AI feature, say what runs on the phone and what runs online.
7. **Low-end phones:** 2 GB RAM. Hold at most one full-page bitmap at a time, recycle bitmaps, catch OutOfMemoryError,
   stream large files (200 MB+ PDFs must not crash; report the largest file you tested).
8. **File access** through system pickers (Storage Access Framework); no broad storage permission. Report the legacy
   storage and camera permissions listed in section 2 in Phase 1; removing them is the developer's decision.
9. **Small changes:** one task per pull request; never push to the default branch; never publish to any store; never change
   signing configuration.

---

## 4. Look and feel: the UI master plan (our own design, do not copy anyone else's)

The developer wants the UI to be much better than the base project's default look (the base uses the stock Material
purple theme and Material You dynamic colour). The intended look was designed as a clickable preview; section 13
describes its screens in words. Build it as a small design system in code, then apply it screen by screen.

### 4.1 Design tokens (put them in `ui/theme/`; no colour literals inside screens)

Light theme:

| Token | Value | Use |
|---|---|---|
| background | `#F4F5FB` | screen background |
| surface | `#FFFFFF` | cards, bars |
| outline | `#E3E6F3` | card borders, dividers |
| onBackground | `#161B3A` | main text (contrast 15.4:1 on background) |
| onSurfaceVariant | `#5B628F` | secondary text (5.4:1 on background) |
| primary | `#5B3FD1` | buttons, links, selected state (white on it 6.8:1) |
| primaryDeep | `#2B3A8C` | start of the main gradient (white on it 10.1:1) |
| primaryContainer / onPrimaryContainer | `#EFEAFF` / `#3B1FA3` | selected chips (9.4:1) |
| accent | `#FFB066` | small accents on dark gradients only |
| success / successContainer / onSuccess | `#1F9D62` / `#E4F6EC` / `#136C43` | done states (5.7:1) |
| error / errorContainer / onError | `#E5484D` / `#FDE8E8` / `#A31D22` | delete, errors (6.5:1) |
| warningContainer / warningBorder / onWarning | `#FFF6E5` / `#F3DCA6` / `#6B4A00` | notes such as "text will no longer be selectable" (7.5:1) |
| info / infoContainer | `#2F5BEA` / `#E6ECFF` | informational tiles (use `#1F4FD8` for small text, 5.6:1) |

Tool tile tints (icon colour on tile colour): red `#E5484D` on `#FFE9E6`, green `#1F9D62` on `#E4F6EC`, blue `#2F5BEA` on
`#E6ECFF`, orange `#B45309` on `#FFF1DE` (4.5:1). These are icon colours only. For red text on a light tint use `#B3262B`
(5.9:1), because `#E5484D` on light red is only about 3.4:1.

Dark theme (required; many users use dark mode): background `#111426`, surface `#1A1E38`, outline `#2A2F55`,
onBackground `#EEF0FF` (16.1:1), onSurfaceVariant `#A9AFD6` (8.5:1 on background), primary `#B8A8FF` with dark text
`#111426` on it (8.8:1), success text `#8FD9B0`, error text `#FF9A9D` (8.1:1 on surface).
The contrast numbers above were computed by the reviewer with the WCAG formula; re-check any value you change and
record your check in `docs/design.md`.

Rules: Material You dynamic colour OFF by default (brand consistency); offer it later as a setting only if the
developer asks. Radii: cards 16dp, hero card 22dp, tool tile 18dp, buttons 14-16dp, chips 14dp. Page padding 16-20dp.
Touch targets at least 48dp. Typography: the system default font (do NOT bundle a UI font; the system fallback shows
Devanagari and Assamese correctly and keeps the APK small); weights: screen title ExtraBold 20-26sp, card title Bold
15-16sp, body 14sp, caption 12sp in onSurfaceVariant. Text must survive system font scale 1.3 without clipping.

### 4.2 Shared components (build once in `ui/components/`, then reuse everywhere)

`GsToolCard`, `GsToolTile` (rounded square icon + label), `GsFileRow` (type badge, name, size, date, menu), `GsPageCard`
(thumbnail, number badge, Delete/Restore, move earlier/later: used by the page check in Phase 4), `GsPrimaryButton`
(gradient `primaryDeep` to `primary`, 54dp high), `GsNote` (warning/info box), `GsSectionTitle`, `GsEmptyState`,
`GsResultScreen` (green check, "saved as a new file, the original is untouched", Open and Share), and `GsAdSlot` (empty
and zero height until Phase 8). Reuse the base's existing components and screens where they already work; restyle,
do not rewrite their logic.

### 4.3 Order of work (Phase 3)

1. `docs/ui-audit.md`: list every screen of the base app and what is wrong with it for our look: hard-coded colours or
   strings, touch targets below 48dp, icon buttons without a content description, missing empty and error states,
   anything that breaks in dark mode or at font scale 1.3. Facts only, from the code.
2. `docs/design.md`: the tokens above as the single source of truth, plus the component list.
3. Theme code: `Color.kt`, `Type.kt`, `Theme.kt` in the base's `ui/theme/` (keep its package names; do not rename
   packages), light and dark. Move user-visible strings you touch into `strings.xml`.
4. Components (4.2), each with a small `@Preview`.
5. Restyle screens, one small pull request each, in this order: Tools (home), Files, Compress, Merge, Organize/Reorder,
   result screen, Settings, then the rest. Behaviour must not change in a styling pull request; unit tests that passed
   before must still pass.

### 4.4 Rules for the look

- Do not copy another app's name, logo, mascot, icon set, screenshots or pixel-for-pixel layout. Screenshots of
  other apps that the developer collected are for ideas about structure only.
- Some AI-generated mockups the developer saw show features we do not have or have not decided on (an "AI Assistant",
  "Cloud Backup", "Premium", "No Ads" claims). Do not build, show or promise them. Unfinished tools must not appear as
  working buttons.
- No emoji in the UI. Icons: the Material icons already in the base (Apache-2.0). No heavy animation. Lists must stay
  smooth on a 2 GB phone (lazy lists, cached thumbnails).
- Bottom bar: keep the base's tabs (Tools, Files). "Recent files" is a section inside Files and Tools home.
- The logo is a plain placeholder until the developer provides one; the name always comes from `app_name`.
- Translations: keep all strings in `strings.xml`; add Hindi (`values-hi`) and Assamese (`values-as`) only in Phase 9,
  marked as machine-drafted until the developer, a native speaker, reviews them.

---

## 5. Architecture rules

- Keep the existing layering of the base project. Where it has a different structure from ours, follow the base
  and note it in `docs/architecture.md`; do not reorganise 146 files for taste.
- Screens must not call PDF libraries directly: they call a domain-level operation (the base's
  `domain/operations/*`). Where a new operation is added, give it a small testable function with plain inputs and
  outputs (no Android classes in the signature when avoidable), so it can be unit-tested and later reused by a
  server or an automation interface.
- Operations that create a PDF take an explicit list of pages (source, index, rotation, included yes/no); this is
  how the hero feature stays correct. The page grid builds that list; the operation only follows it.
- Add a tiny "job result" model: output file, size, warnings. Show warnings in the UI (for example "text is no
  longer selectable after compression").

---

## 6. Things the base project does NOT have that we need

| Need | Phase | Notes |
|---|---|---|
| Our own look (tokens, components, restyled screens) | 3 | Section 4. |
| Page-grid check before every create/convert flow | 4 | Hero feature (section 1). The base has page preview in Merge and Reorder/Organize; reuse, do not rebuild. |
| Compress to a target KB with honest warnings and presets 50/100/200/500 KB | 4 | Check what the base does first. |
| ID-document guard and Aadhaar masking | 5 | Code skeleton in section 11.6. |
| Registry of every source, library, font, dataset and store rule we rely on, with its licence | 6 | Section 12. Research only. |
| Privacy policy, licences screen, honest store text | 7 | The base's privacy policy says no internet; ours must match our build. |
| Our own ad banner (AdMob) | 8 | `docs/ads.md`. |
| Hindi/Assamese correctness (file names, fonts, OCR, UI strings) | 9 | Section 1.3. |

---

## 7. Quality bar

- `./gradlew` unit tests pass; add tests for every new operation. CI builds a debug APK on every pull request.
- Test on a low-end emulator profile (Android 8, 2 GB RAM) and report. Real-device tests are done by the developer;
  tell him what to try, in 5 short steps.
- Accessibility: touch targets at least 48dp, labels on icon buttons, readable contrast.
- No crash on cancel of any picker, on missing document apps, on screen rotation or on a corrupted PDF: show a
  message instead.

---

## 8. Roadmap (one phase per task; one pull request per task; report after each)

The developer starts each task with: `Do Phase N of MASTER_PROMPT.md`.

| Phase | Task | Done when |
|---|---|---|
| 0 | Repository check (0.1); licence compliance (2.1); remove their branding, store assets and publishing workflows; add `NOTICE`; create the files of section 11 (rules, ads spec, scope, build workflow, copilot-setup-steps); keep this file at `MASTER_PROMPT.md` | Repo has LICENSE, NOTICE, our rules and workflows; nothing of the old project publishes anywhere |
| 1 | **First green build:** debug APKs of both flavors build in GitHub Actions; unit tests run; answer the questions in 2.2 | Workflow green, APK artifacts downloadable, report lists exactly what was run |
| 2 | Rename: `app_name`, `applicationId`, placeholder icon, About and credits. Packages stay as they are | App installs beside the original without clash |
| 3 | **UI master plan** (section 4): audit, tokens, components, restyled screens in small pull requests | `docs/ui-audit.md` and `docs/design.md` exist; Tools, Files, Compress and result screens use the tokens; dark mode and font scale 1.3 checked; no behaviour change |
| 4 | **Hero feature**: page check before every create/convert flow (photos, screenshots, scan, Word, merge); compress presets 50/100/200/500 KB if missing | A 5-photo job with 2 deleted gives a 3-page PDF; order and rotation correct; tests added |
| 5 | ID guard and Aadhaar masking (11.6); review of rule 1 against the base's annotate, redact and edit features | Synthetic fake test cards handled as described; the mask provably covers the chosen region in the exported file |
| 6 | **Sources and open-data registry** (section 12); research only, no app code | `docs/sources.md` complete; every row has a licence read from the licence text itself or is marked "not verified" |
| 7 | Privacy policy, licences screen, store text drafts (honest), screenshots plan | Policy matches the merged manifest of each flavor |
| 8 | Ads, exactly `docs/ads.md`: banner only, debug demo IDs, release real IDs, consent flow, merged manifest check | Banner shows in debug with the demo ID; absent while processing; takes no space offline |
| 9 | Performance and languages (1.3): 200 MB PDF, Hindi and Assamese names and text, OCR packs, Hindi and Assamese UI strings (draft) | Numbers recorded in `docs/measurements.md` |
| 10 | Level 2 additions and N-up polish; "clean text" | Each has a test and a documented limit |
| 11 | Store readiness: what each store (Indus, Xiaomi, Vivo, Google Play) requires (APK or AAB, signing, ad policy, data form), from pages you actually read. The developer signs and uploads himself | A checklist per store with links and the date you read them |
| later | Own-server setting (1.4), accessibility audit, more tools | Only when the developer asks |

Phases 0 and 1 are separate tasks: do Phase 0, report, and wait. Phase 6 may be done at any time after Phase 1 because
it changes no app code.

---

## 9. How to work, and the report format

1. At the start of every task: read this file, `README.md`, `AGENTS.md` (the base's), `docs/scope.md`, `docs/ads.md`,
   `.github/copilot-instructions.md`.
2. Work on a branch; open one pull request per task; build and run unit tests before and after (or rely on the Actions run).
3. Put this at the end of every pull-request description AND in your final comment:

```
Done: what changed, two lines
Verified: commands run and results, or "not run" with the reason
Not verified / assumptions: ...
Problems: ...
Need from developer: one exact action (at most 3 steps), or "nothing"
Next prompt to paste: Do Phase N of MASTER_PROMPT.md
```

4. If a build fails, fix the smallest thing, re-run, and report the first and last error honestly. After three failed
   attempts at the same error, stop and report it instead of trying random changes.
5. The developer will paste your whole report to a reviewer. Make it complete and self-contained.
6. Do not merge your own pull request. The developer merges after the reviewer says the report is acceptable.

---

## 10. Advertising (summary; full rules in `docs/ads.md`, section 11.2)

The developer has a Google AdMob account and has given the IDs; they are in `docs/ads.md`. Only the **banner** is
used in version 1, small, at the top of Home, closable, no timer, hidden while processing, no space offline.
Debug builds use Google's demo IDs; release builds use the real ones. Never click real ads during testing.

---

## 11. Files to create in the new repo (copy exactly, then adapt only as stated)

### 11.1 `.github/copilot-instructions.md`

~~~~markdown
# Instructions for AI coding agents working on GoSpeedPDF

GoSpeedPDF (working name) is an offline all-in-one document app for Android (Kotlin, Jetpack Compose), built by one
independent developer in India on top of the Apache-2.0 project Karna14314/Pdf_Tools v1.3.225. It ships first to the
PhonePe Indus Appstore, Xiaomi GetApps and Vivo's store, later to Google Play. Target users have cheap phones.

## Hard rules (never break; if a task conflicts, stop and say so)

1. No tool that alters identity documents (Aadhaar, PAN, passport, driving licence, voter ID, marksheet). For
   likely ID documents offer only: mask the number on a new copy, crop, compress, share.
2. Aadhaar masking hides the first 8 digits on a NEW copy, never overwrites the original, and the mask area comes
   from where the digits really are (user-drawn box or located text), never fixed guessed coordinates.
3. Offline first. Core tools need no internet and no account. No file contents or file names in logs or analytics.
4. Permissive licences only (Apache-2.0, MIT, BSD). No iText, MuPDF, Ghostscript, OpenPDF, GPL. Record every
   dependency in docs/licenses.md. Keep LICENSE and NOTICE of the base project.
5. Ads: one small banner at the top of Home only; never during processing, never full-screen, never with a
   countdown. Add ads only in the ads phase, exactly as in docs/ads.md. Only the banner unit is enabled.
6. No false claims ("AI-powered", "99% accurate", "no ads") unless true, measured and reproducible.
7. Low-end phones (2 GB RAM): one full-page bitmap at a time, recycle bitmaps, catch OutOfMemoryError, stream large files.
8. Screens never call PDF libraries directly; they call domain operations. Page-creating operations take an explicit
   page list (source, index, rotation, included) built by the page grid.
9. Do not use the base project's name, icon, store assets or publishing workflows.

## How to work

- Small pull requests, one task each. Never push to main. Never publish to any store or touch signing secrets.
- Build and run unit tests before and after your change.
- Never claim something works unless you ran it. Library calls from memory are "not verified" until they compile.
  Never invent library names, versions, licence terms, store policies or accuracy numbers.
- Put this in every PR description:

```
Done: what changed, two lines
Verified: commands run and results, or "not run" with the reason
Not verified / assumptions: ...
Problems: ...
Need from developer: one exact action, or "nothing"
Next: ...
```
~~~~

### 11.2 `docs/ads.md`

~~~~markdown
# Advertising (Google AdMob)

**Status: OFF until the ads phase.** Do not add the Ads SDK, ad code or network permission before the first build is
green and the developer asks for the ads phase.

## The developer's AdMob IDs

These identifiers are not secrets: they are embedded in every APK that shows ads.

- Publisher ID: `pub-5123274512720236`
- App ID: `ca-app-pub-5123274512720236~1799568570`

| Unit (name in AdMob) | Format | Reward | Ad unit ID | Plan |
|---|---|---|---|---|
| (no name) | Banner | none | `ca-app-pub-5123274512720236/4154209171` | **ENABLED** at the top of Home |
| Interstitial ads 2 | Interstitial | none | `ca-app-pub-5123274512720236/8287166975` | not used |
| Rewarded ads | Rewarded interstitial | 2 x "Reward" | `ca-app-pub-5123274512720236/6551271755` | not used |
| Rewarded ads 2.0 | Rewarded | 1 x "Reward" | `ca-app-pub-5123274512720236/4176160243` | optional later, only if the user chooses to watch; needs the developer's approval |
| Native ads | Native advanced | none | `ca-app-pub-5123274512720236/1261019553` | not used in v1 |
| App open ad | App open | none | `ca-app-pub-5123274512720236/4182695367` | not used |

The developer's stated wish: one small, polite, non-disturbing top banner, no timers, closable in one tap, only
while the app is open. Full-screen formats (interstitial, app open, rewarded interstitial) contradict that and
hard rule 5, so they stay unused unless the developer explicitly changes the decision.

## Rules for implementing the ads phase

1. One `AdConfig` object holds a flag per ad format. Default: only the banner is true (see AdConfig.kt skeleton).
2. Debug builds use Google's demo IDs; release builds use the real IDs, wired with Gradle `manifestPlaceholders`
   (App ID) and `buildConfigField` (unit IDs) per build type. Do not scatter real IDs through the source.
   Clicking real ads outside test mode risks the account being flagged for invalid activity.
3. Google's demo IDs (from developers.google.com/admob/android/test-ads and the quick-start page):
   - App ID: `ca-app-pub-3940256099942544~3347511713`
   - Banner, anchored adaptive: `ca-app-pub-3940256099942544/9214589741`
   - Banner, fixed size: `ca-app-pub-3940256099942544/6300978111`
   - Interstitial: `ca-app-pub-3940256099942544/1033173712`
   - Rewarded: `ca-app-pub-3940256099942544/5224354917`
   - Rewarded interstitial: `ca-app-pub-3940256099942544/5354046379`
   - Native: `ca-app-pub-3940256099942544/2247696110`
   - App open: `ca-app-pub-3940256099942544/9257395921`
4. Which SDK: Google's quick-start page said the legacy Google Mobile Ads SDK
   (`com.google.android.gms:play-services-ads`) is in maintenance mode and recommends the GMA Next-Gen SDK. Read the
   current next-gen quick start at developers.google.com/admob/android/next-gen and use the dependency line it
   gives. Do not guess a version. If it cannot do the job, say why before choosing the legacy one. Re-check the
   manifest meta-data name and the init call against that page.
5. Manifest: the AdMob App ID `<meta-data>` is mandatory; omitting it crashes the app at start. After building,
   check the merged manifest for permissions the SDK adds (network, advertising ID) and list them in the README and
   the privacy policy. Ads only in the flavor that is allowed to have them.
6. Placement: banner at the top of Home only. Hide it while a job is running. No ad on page-grid or processing
   screens. If the ad cannot load (no network), it takes up no space. Label it "Ad". Provide a close (X) button of at
   least 48dp, if Google's current policy allows a publisher-side close control (read it first; if it does not,
   say so and use a settings switch instead).
7. Offline: core tools must still work with no network. Ads are the only network use.
8. Consent and privacy: use Google's User Messaging Platform (UMP) consent flow where required (for example EEA and
   UK) before loading ads; follow developers.google.com/admob/android/privacy. The privacy policy must mention ads and
   the advertising ID; each store's data form must match.
9. Store policies: the ad policies of the PhonePe Indus Appstore, Xiaomi GetApps and Vivo's store have not been
   checked. Write down what each says before the first upload.
10. "Remove ads" as a one-time purchase needs each store's billing system; decide per store later.
~~~~

### 11.3 `docs/scope.md`

~~~~markdown
# Scope: what the app converts, and what it will not

One app for everyday document work. "Any file to any file" is not possible; this file says what is in scope.

## Level 1: on the phone, reliable
- Photos and screenshots to PDF; PDF pages to images; text file to PDF.
- Merge, split, extract, delete, reorder, rotate pages; blank page; insert pages from another PDF.
- Page numbers, watermark with the user's own text, compress to a target size, N-up layouts.
- Every create flow shows a page grid first (delete / restore / move / rotate), then builds the file.

## Level 2: on the phone, basic quality (say so in the UI)
- Word (.docx) to PDF for simple documents; complex layouts may change.
- PDF to text or a basic .docx (text only). Scanned PDFs need OCR first.
- "Clean text": remove extra blank lines and spaces.

## Level 3: needs a server (not in version 0.x)
- High-fidelity Word, Excel and PowerPoint to and from PDF; large-scale OCR.
- If ever built it is opt-in, the user types the address of THEIR OWN server, the app says plainly that the file
  will be uploaded there, nothing is sent unless the user starts a conversion, and the privacy policy covers it.

## Cloud storage
- Version 1: Android's system file picker (Storage Access Framework) already reaches Google Drive and others; no Drive API.

## Not possible, or will not be built
- exe to APK; any programming language to APK inside the app; installing APKs from inside the app;
  any file to any file; editing identity documents (hard rule 1).
~~~~

### 11.4 `.github/workflows/build-apk.yml`

(Adapt the flavor names to the real ones. Use the repo's own `./gradlew`. If a step fails, report the first error.)

~~~~yaml
name: Build debug APK
on:
  push:
    branches: [main]
  pull_request:
  workflow_dispatch:
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 17
      - uses: gradle/actions/setup-gradle@v4
      - name: Accept Android SDK licenses
        run: yes | "$ANDROID_HOME"/cmdline-tools/latest/bin/sdkmanager --licenses || true
      - name: Build debug APKs
        run: ./gradlew :app:assembleOpensourceDebug :app:assemblePlaystoreDebug
      - name: Unit tests
        run: ./gradlew :app:testOpensourceDebugUnitTest
        continue-on-error: true
      - uses: actions/upload-artifact@v4
        with:
          name: debug-apks
          path: app/build/outputs/apk/**/*.apk
~~~~

### 11.5 `app/src/main/java/.../ads/AdConfig.kt` (skeleton; no SDK call yet; compile it, do not trust it)

Gradle (inside `android { }`, flavor `playstore` or its renamed version; check the real property names):

~~~~kotlin
buildFeatures { buildConfig = true }

buildTypes {
    debug {
        // Google's demo IDs only
        manifestPlaceholders["admobAppId"] = "ca-app-pub-3940256099942544~3347511713"
        buildConfigField("String", "AD_BANNER_UNIT_ID", "\"ca-app-pub-3940256099942544/9214589741\"")
    }
    release {
        manifestPlaceholders["admobAppId"] = "ca-app-pub-5123274512720236~1799568570"
        buildConfigField("String", "AD_BANNER_UNIT_ID", "\"ca-app-pub-5123274512720236/4154209171\"")
    }
}
~~~~

Manifest, only in the ad flavor's manifest:

~~~~xml
<meta-data
    android:name="com.google.android.gms.ads.APPLICATION_ID"
    android:value="${admobAppId}" />
~~~~

~~~~kotlin
package app.gospeedpdf.ads   // use the real package of the project

object AdConfig {
    // One flag per ad format. Only the banner is on (developer's decision, see docs/ads.md).
    const val BANNER_ENABLED = true
    const val INTERSTITIAL_ENABLED = false
    const val REWARDED_ENABLED = false
    const val REWARDED_INTERSTITIAL_ENABLED = false
    const val NATIVE_ENABLED = false
    const val APP_OPEN_ENABLED = false

    // Filled by Gradle per build type: demo IDs in debug, real IDs in release.
    val bannerUnitId: String get() = BuildConfig.AD_BANNER_UNIT_ID
}
~~~~

### 11.6 ID-document guard (Phase 5): pure Kotlin skeleton and tests

Aadhaar numbers carry a Verhoeff check digit (verify this claim yourself before relying on it). The guard only
reduces false alarms (so a phone or account number is not treated as Aadhaar). It is a heuristic: scanned photos
have no text, so it will miss them. State this in the README. Never describe it as "preventing forgery".

~~~~kotlin
package app.gospeedpdf.guard   // use the real package of the project

object Verhoeff {
    private val d = arrayOf(
        intArrayOf(0,1,2,3,4,5,6,7,8,9), intArrayOf(1,2,3,4,0,6,7,8,9,5),
        intArrayOf(2,3,4,0,1,7,8,9,5,6), intArrayOf(3,4,0,1,2,8,9,5,6,7),
        intArrayOf(4,0,1,2,3,9,5,6,7,8), intArrayOf(5,9,8,7,6,0,4,3,2,1),
        intArrayOf(6,5,9,8,7,1,0,4,3,2), intArrayOf(7,6,5,9,8,2,1,0,4,3),
        intArrayOf(8,7,6,5,9,3,2,1,0,4), intArrayOf(9,8,7,6,5,4,3,2,1,0)
    )
    private val p = arrayOf(
        intArrayOf(0,1,2,3,4,5,6,7,8,9), intArrayOf(1,5,7,6,2,8,3,0,9,4),
        intArrayOf(5,8,0,3,7,9,6,1,4,2), intArrayOf(8,9,1,6,0,4,3,5,2,7),
        intArrayOf(9,4,5,3,1,2,6,8,7,0), intArrayOf(4,2,8,6,5,7,3,9,0,1),
        intArrayOf(2,7,9,3,8,0,6,4,1,5), intArrayOf(7,0,4,6,9,1,3,2,5,8)
    )

    /** True when the digit string passes the Verhoeff check (last digit is the check digit). */
    fun isValid(number: String): Boolean {
        if (number.isEmpty() || number.any { it !in '0'..'9' }) return false
        var c = 0
        number.reversed().forEachIndexed { i, ch -> c = d[c][p[i % 8][ch - '0']] }
        return c == 0
    }
}

object AadhaarGuard {
    private val candidate = Regex("""(?<!\d)(\d{4})[ -]?(\d{4})[ -]?(\d{4})(?!\d)""")

    /** Returns the 12-digit candidates in the text that also pass the Verhoeff check. Does not log them. */
    fun likelyAadhaarNumbers(text: String): List<String> =
        candidate.findAll(text)
            .map { it.groupValues[1] + it.groupValues[2] + it.groupValues[3] }
            .filter { it[0] != '0' && it[0] != '1' && Verhoeff.isValid(it) }  // verify the first-digit rule too
            .toList()
}
~~~~

Tests to add (JUnit 4). These values were checked by hand with the same algorithm in Python by the reviewer, but run them:

~~~~kotlin
class VerhoeffTest {
    @Test fun knownValid() = assertTrue(Verhoeff.isValid("2363"))
    @Test fun knownInvalid() = assertFalse(Verhoeff.isValid("2364"))
    @Test fun twelveDigitValid() = assertTrue(Verhoeff.isValid("123456789010"))
    @Test fun rejectsNonDigits() = assertFalse(Verhoeff.isValid("12a4"))
    @Test fun phoneNumberLikeIsNotFlaggedUsually() =
        assertTrue(AadhaarGuard.likelyAadhaarNumbers("call 9876543210").isEmpty())
}
~~~~

(Note: `123456789010` starts with 1, which the guard's first-digit filter excludes; if you keep that filter, adjust the
test to test `Verhoeff.isValid` only. Real Aadhaar numbers do not start with 0 or 1 according to common descriptions;
verify before keeping that filter. Never put a real person's number in a test or a file; use made-up numbers only.)

Masking flow: the user draws a box on a page preview; the app blacks out (fills) that box on a NEW file at the stored
resolution; the original is untouched. After export, re-open the new file, render the masked region and check it is
solid; for text PDFs also remove the underlying text in that box (a black rectangle alone does not remove the text).
Report how you checked.

---

### 11.7 `.github/workflows/copilot-setup-steps.yml` (starting point; verify against GitHub's current documentation)

GitHub documents a special workflow file that prepares the environment of Copilot coding agent. Read the current page
("Customizing the development environment for GitHub Copilot coding agent") and fix this sketch to match it exactly.
The standard Ubuntu runners include an Android SDK; check `ANDROID_HOME` before installing anything.

~~~~yaml
name: "Copilot Setup Steps"
on:
  workflow_dispatch:
  push:
    paths: [.github/workflows/copilot-setup-steps.yml]
  pull_request:
    paths: [.github/workflows/copilot-setup-steps.yml]
jobs:
  copilot-setup-steps:     # the job name must match what GitHub's documentation requires
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 17
      - uses: gradle/actions/setup-gradle@v4
~~~~

---

## 12. Sources and open-data collection (Phase 6; research only)

The developer wants everything useful and open to be collected in one place, so future work is faster and the legal
position is clear. Deliverable: `docs/sources.md` (one table) plus an update of `docs/licenses.md`.

### 12.1 Columns

Item | Type | URL | Licence (name, read from the licence file or page itself) | Version or date | Used for | Status (in use / candidate / rejected) | How verified and when

### 12.2 What to collect

1. Every library in the base's Gradle files (read `app/build.gradle.kts` and any version catalogue): its licence from
   its own repository or package page. Flag anything that is not Apache-2.0, MIT or BSD.
2. Candidates for our needs, only permissive ones: a lighter Word-to-PDF route than Apache POI if the APK-size
   measurement of Phase 1 says POI is a problem; a better page-thumbnail path for 200 MB PDFs; edge detection for scanning.
3. Fonts for writing Hindi, Assamese and Bengali text into PDFs (for example the Noto Sans family; check the licence
   file, expected SIL OFL 1.1; fonts under OFL or Apache-2.0 are allowed for fonts only). Record the size of each font
   file; do not add any font to the repository in Phase 6.
4. OCR data: Tesseract language data for English, Hindi and Assamese (check that Assamese exists, its licence, its size,
   and whether the Tesseract library the base uses works with Android's 16 KB page-size requirement).
5. Icons and illustrations: the Material icons already in the base; any other set only if its licence file permits our
   use; record attribution requirements.
6. Test material: we generate our own synthetic PDFs and images in tests. Never use a real ID card, a real person's
   number or any copyrighted book. Fake ID-card images for the guard tests are made by us and say "SAMPLE".
7. Platform and store rules (links, the date you read them, and what each requires): Android Storage Access Framework,
   Google AdMob GMA Next-Gen quick start and UMP consent, Google Play app-title and ad policies, and the PhonePe Indus
   Appstore, Xiaomi GetApps and Vivo store developer pages. If a page cannot be reached from your environment, write
   the URL and "not verified". Never guess a store rule.

### 12.3 Rules

- Collect facts and links, not files. Do not copy third-party source code or assets into the repository in this
  phase. The developer approves each addition separately, because every addition changes APK size and legal duties.
- Licence evidence must come from the licence text itself. If it is missing, ambiguous, or "free for non-commercial
  use", the row is `rejected` or `candidate: licence unclear`.
- No scraping of stores or websites, no bypassing blocks, no personal data. Respect robots and the terms of every site.
- Do not use LGPL or MPL code (OpenPDF), GPL, AGPL (iText, MuPDF, Ghostscript) or "source available" code.
- Mark every unverified claim "not verified". Do not invent URLs or version numbers.

---

## 13. The target screens (from the design preview made by the reviewer; a layout guide, not a pixel spec)

1. **Home (Tools tab):** optional ad strip on top (Phase 8 only; slim, labelled "Ad", closable with a 48dp X; nothing
   there before Phase 8). Header: small logo tile, wordmark from `app_name`, search icon. A large gradient hero card
   "Photos to PDF" ("Check pages first. Delete extras. Then save."). A row of four tiles: Merge, Compress, Scan, All
   tools. "Recent files" list (type badge, name, date, size, page count, menu). Bottom bar.
2. **All tools:** sections Convert, Organise, Reduce and protect; two-column cards with a title and a one-line
   description; unfinished tools hidden; Word to PDF labelled "Basic quality".
3. **Check your pages (hero):** top bar "Check your pages" with "N of M pages will be saved"; an amber note "Nothing is
   converted yet. Delete extra pages, change the order, then tap Save."; a two-column grid of page cards, each with a
   number badge, thumbnail, Delete/Restore button and move-earlier/move-later buttons (deleted pages are dimmed and
   marked "Will not be saved"); a bottom button "Save PDF (N pages)".
4. **Compress:** file card (name, size, pages); chips 50 KB, 100 KB, 200 KB, 500 KB (and custom); a before/target bar;
   an amber note that smaller files turn pages into pictures so text cannot be selected, and that if the size cannot
   be reached we say so; button "Compress now".
5. **Saved:** large green check, "PDF saved", pages and size, a file card "Saved as a new file. The original is
   untouched.", buttons Open and Share, link "Back to home".

Real screenshots come only after the first successful build; take them from an emulator and attach them to the pull request.

---

## 14. End of master prompt

Wait for the developer's task. The first task is `Do Phase 0 of MASTER_PROMPT.md`; report in the section 9 format and stop.

