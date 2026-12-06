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
