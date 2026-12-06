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
