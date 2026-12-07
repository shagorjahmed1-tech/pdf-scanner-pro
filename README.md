# PDF Scanner Pro — v1.0

A full-featured, **fully offline** document scanner for Android
(minSdk 26 / Android 8+, targetSdk 34), built to sell: a generous
free tier with ads + watermark + a daily limit, and a one-payment
**Premium** unlock (offline unlock codes — no server, no account,
no Firebase anywhere in this app).

- Package: `com.shagor.pdfscannerpro`
- Signing: in-project `debug.keystore` (CN=PDF Scanner Pro,
  SHA-256 `47197b85…25a8`) — keep this keystore safe; every future
  update must be signed with it.
- Design: deep teal-emerald glass, its own identity; one crafted
  vector icon family; every state designed (empty, locked,
  premium, limit-reached).
- Language: **full বাংলা + English UI** — every user-facing
  string (screens, dialogs, toasts, Premium/payment instructions,
  updater, ad slots, App Lock) exists in both languages and is
  switchable in Settings; the choice is remembered. Default is
  English (public app).

## Features

**Scanning**
- Camera scan (system camera intent) + gallery import + PDF import
  (pages rendered with Android PdfRenderer).
- Crop screen with draggable corners, perspective straighten
  (homography warp), and an **Auto** button that detects the
  document's four corners in pure Java (Sobel edges + corner scan);
  manual dragging always available when detection fails.
- Filters per page: Original, Gray, B&W (adaptive threshold),
  Magic Enhance. Rotate in the editor.
- Multi-page documents, batch scanning (camera stays open),
  add / delete / reorder pages, **multi-level Undo** of page
  operations (delete / reorder / rotate / annotate / sign).
- **No data loss:** every step auto-saves the document as a draft;
  drafts appear in the library marked "Draft" and survive an app
  kill at any point.

**PDF tools** (per document)
- Create / export PDF (A4 / Letter / Original page size, optional
  page-number footer), share PDF or page images, print, Open PDF.
- Merge (combine two documents), Split (extract pages into a new
  document), Compress (medium / low quality copy), PDF → Images.
- **OCR** — ML Kit on-device text recognition, **Latin/English
  script only** (see Honesty notes). View, copy, share, save .txt.
- **Sign** — draw a signature and place/resize it on a page.
- **Annotate** — add text (type, drag, size, colour) and highlight
  strokes on a page; baked into the page and therefore into the
  exported PDF.
- **ID Card mode** — front + back composed onto one page.
- **QR / Barcode** — decode from a photo (camera or gallery),
  ZXing pure Java. Image-based: there is no live viewfinder.

**Special (BD) tools** — on Home, in their own section
- **Job Application Mode** (Premium): produce an applicant photo
  or signature at an exact pixel size under a KB ceiling —
  presets Photo 300×300 px ≤100 KB and Signature 300×80 px
  ≤60 KB, plus custom width/height/KB. The app centre-crops,
  scales to the exact size and walks JPEG quality down until the
  file fits, then shows the final size and saves the JPG to
  Pictures/PDFScannerPro (shareable from the same screen).
- **Signature Cleanup** (Premium): a photographed signature is
  background-normalised — grey/uneven paper becomes pure white,
  ink stays dark — and saved as a clean PNG, ready for forms.
- **NID Print** (free): front + back composed at **real ID-card
  size (85.6×53.98 mm)** on one A4 page with print margins and
  cut borders, ready for a photocopy shop. (ID scan mode also
  remains, as a Premium tool.)
- **Passport Photo Sheet** (free): one portrait tiled into
  passport-size copies — 40×50 mm or 1.5×2 inch — on an A4 or 4R
  page with dashed cut guides; saved as a document for export /
  print.
- Gating choice (as briefed): Job Mode + Signature Cleanup are
  Premium; NID Print + Passport Sheet are free, and their output
  follows the standard rule — free exports carry the watermark,
  Premium exports don't.

**Library & security**
- Folders, search, rename, star / **Favourites** filter, **Recent**
  row on Home, trash with restore and delete-forever.
- **App Lock** (Premium): PIN (salted SHA-256) + fingerprint
  (BiometricPrompt) gate at launch, toggle in Settings.
- **Private folder** (Premium): documents moved there are hidden
  from Home/Recent/Merge until the App Lock is passed.

## Freemium rules

| | Free | Premium |
|---|---|---|
| Scans | 10/day (local counter, resets at midnight) | Unlimited |
| Exported PDFs | "Scanned with PDF Scanner Pro" footer | No watermark |
| Ads | House ad slots (see below) | None — ad code fully disabled |
| OCR, Sign, Annotate, Merge, Split, ID scan | Locked (gold lock → Premium screen) | Unlocked |
| App Lock, Private folder, Job Mode, Signature Cleanup | Locked | Unlocked |
| NID Print, Passport Sheet, Compress, Print, QR | Free | Free |

## How the owner sells Premium (offline unlock codes)

1. The buyer opens the Premium screen and reads their **Device
   code** (e.g. `ABCDE-FGHIJ`) — a hash of a per-install ID; it
   survives restarts but changes if the app is reinstalled.
2. The buyer pays (bKash/Nagad Send Money) and sends the seller
   their Device code + the number they paid from.
3. The seller generates the matching unlock code:
   `python3 tools/gen_unlock_code.py ABCDE-FGHIJ`
   → prints a code like `QDWUY-3ZYIW-C3Y2G`.
4. The buyer types it into the Premium screen → Premium unlocks
   permanently on that phone. Verification is 100% offline
   (HMAC-SHA256, base32). The shared secret lives in
   `tools/gen_unlock_code.py` and obfuscated (split strings) in
   `License.java` — keep both private.
5. Proof it works: `bash tools/test_license.sh` runs a JVM test
   mirroring the app's verifier against the Python generator —
   sample device code `ABCDEFGHIJ` → `QDWUY3ZYIWC3Y2G`, accepted;
   wrong codes rejected.

## Owner-editable constants

- **Prices & payment numbers:**
  `app/src/main/java/com/shagor/pdfscannerpro/PremiumConfig.java`
  — `PRICE_BDT` (৳300), `PRICE_USD` ($5), `BKASH_NUMBER`,
  `NAGAD_NUMBER` (both currently the placeholder `01XXXXXXXXX` —
  **replace before selling**). The payment instructions text
  itself is in `Lang.java` (`pay_steps`) in both languages.
- **AdMob IDs:** `app/src/main/java/com/shagor/pdfscannerpro/AdsConfig.java`
  holds Google's TEST ad unit IDs in one place. See the Honesty
  notes: the AdMob SDK is **not** vendored in v1.0, so these IDs
  are not yet used by a real SDK.
- **Free scans/day:** `License.FREE_SCANS_PER_DAY` (10).
- **Update feed:** `hosting/update.json` (versionCode 1) is ready
  to publish at
  `https://raw.githubusercontent.com/shagorjahmed1-tech/pdf-scanner-pro/main/update.json`
  (repo creation/release is a separate publishing step). The app
  checks on launch, on foreground return after 5+ minutes, and via
  the Settings Refresh button; the dialog offers both **Update
  now** (in-app download + install) and **GitHub** (release page).

## Building

`./build-apk.sh` — no Gradle: aapt2 + javac + d8 via
`tools/build_apk.py`, dependencies vendored under `deps/`
(ML Kit text-recognition 16.0.1 with the bundled Latin model,
ZXing core 3.5.3, and their transitive jars — see
`deps/manifest.json`). Output: `pdf-scanner-pro-v1.0.apk`.

## Honesty notes — stubs, limits, unverified

- **AdMob SDK is NOT integrated.** Google's ads SDK could not be
  vendored reliably through this AAR pipeline, so v1.0 ships a
  clean ad-slot layer instead: a designed banner slot and
  interstitial points that show the app's own Premium promo
  (clearly part of the app, labelled like an ad slot). No fake ad
  network calls are made. Premium disables the slots completely.
  Wiring the real AdMob SDK (Gradle build or a vendored AAR set)
  is the top next-stage item — `AdsConfig` already centralises
  the IDs.
- **OCR is compiled in but NOT device-tested** (no device was
  available to the builder). The ML Kit Latin model + native
  pipeline for arm64-v8a and armeabi-v7a are inside the APK; the
  engine call is wrapped so any failure shows an honest error
  instead of fake text. OCR is advertised as **English/Latin
  only** — Bengali OCR is not claimed anywhere.
- **QR is image-based** (photograph or pick an image). No live
  viewfinder scanning.
- **Nothing in this app was device-tested by the builder** —
  camera/gallery flows, BiometricPrompt, printing, and the
  updater's install flow all need an on-device pass before
  selling. The code follows the same proven patterns as the
  owner's other apps, but that is not a substitute for a device
  check.
- x86/x86_64 devices: the ML Kit native pipeline is ARM-only, so
  OCR will report its honest error there; everything else works.

## Next-stage plan (not in v1.0)

1. Real AdMob SDK integration (banner + interstitial), IDs via
   `AdsConfig`.
2. On-device verification pass of every flow above; fix what it
   finds before any store/marketplace listing.
3. Optional: live-viewfinder QR scanning if ZXing camera capture
   proves stable on target devices.
