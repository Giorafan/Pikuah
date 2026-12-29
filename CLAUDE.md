# Pikuah – field supervision report app (פיקוח עליון בשטח)

## Working with the owner
- The owner is a landscape architect who does **site supervision (פיקוח עליון)** on projects his office designed. He is not a developer.
- **Talk to him in Hebrew.** Keep explanations plain and step by step; he often works from his phone.
- He tests on iPhone, Android and Windows/Mac browsers. Say clearly what you tested and what you could not test on a real device.
- He prefers one finished file he can upload over many partial uploads.
- This repo is **public** (GitHub Pages on a free account). Never commit secrets, user data, or details about real projects or people.

## What the app does
A single-page, installable web app (PWA-style) for writing a supervision report on site and exporting it as a Hebrew RTL letter in **Word (.docx)** and **PDF**, on the office letterhead.

Flow: **project → supervision rounds (סבבים) → one report per round → remarks (הערות) with photos, sketches, voice dictation and attached documents → export / email.**

Main features (all in `index.html`):
- **First-run setup (ברוכים הבאים):** each user enters full name, role, office name (default "קו בנוף"), sign-off title, and a signature (drawn on screen or uploaded image; PNG transparency kept). Saved on the device; editable in Settings.
- **Projects and rounds:** home screen lists projects (name, project no., location, number of rounds, last date). "סבב פיקוח חדש" copies subject, location, project number, attendees (with emails) and cc list from the previous round. Remarks start empty in each round. Old reports without `projectId` are grouped into projects on startup (by project no. + subject).
- **Report details:** project number in `NN/YY` format (e.g. `34/26`), auto-suggested as next number of the current year from reports on this device and editable; subject, location, letter date, visit date, attendees (name, role, company, email) and cc recipients (same form, plus "all participants" toggle). The writer is pre-filled as the first attendee.
- **People memory:** typing a name (attendee or cc) suggests people from all other saved reports; picking one replaces name, role, company and email. A full name typed by hand auto-fills only if the details are empty and there is one match. Derived from the reports via `summarize().people` / `peopleBook()` (no separate store), so it syncs with them and deleting a report removes its people.
- **Remarks:** optional title (if empty only the number shows), text, photos (camera or gallery), attached documents (PDF/Office/DWG/etc., up to 25MB). Reorder with up/down arrows; numbering updates everywhere. Closing a remark returns to the list scrolled to the next remark.
- **Voice dictation:** big "הקלט הערה" button using the browser Web Speech API (`he-IL`). Text is rebuilt from cumulative results each time (fixes Android duplicate-sentence bug); on Android `continuous=false` and it restarts per sentence. A status line under the button shows listening state and error reasons.
- **Sketch editor on photos (WhatsApp-like):** opens automatically after taking a photo; pen, straight line, arrow, ellipse, rectangle, multi-line text (Enter = new line; drag to move, tap to edit), select tool + trash button to delete any single object, colours, sizes, undo (also restores a deleted object), clear. Crop tool (stored as fractions in `photo.crop`, reversible). Original photo kept; flattened (drawn + cropped) copy used in the report.
- **Photo size in the document:** large / medium / small for all photos (`report.photoSize`) or for one (`photo.size`), set in the export tab by tapping a photo in the preview. `photoRows()`/`photoK()` drive both PDF and Word.
- **Export tab:** live page preview (canvas), download Word and PDF, and "שלח PDF לכל הנמענים" (share sheet on phones; on desktop downloads the PDF and opens a `mailto:` with all emails – the PDF must be attached by hand; a static page cannot send mail).
- **Microsoft 365 sign-in + OneDrive sync (optional, no server):** see below.

## Report (document) format – decided with the owner
- Built on the office letterhead (header and footer images embedded as `DEFAULT_HEADER` / `DEFAULT_FOOTER` data URIs). Users can replace them in Settings.
- Design "Alternative A – clean modern" was chosen:
  - Letter date at the left, project number under it (in a green circle in PDF, green text in Word).
  - Subject block with a light-green background and side bar, "דו"ח פיקוח עליון" above it.
  - Three info cards: visit date, location, writer (רשם).
  - Sub-headings "משתתפים", "הערות והוראות" with a thin rule; numbered remarks with green number circles (PDF), photos under each remark (one large, several side by side), attached document names listed under the remark.
  - "העתק:" (cc) block, then **"רשם: <name>"** (not "בברכה"), title line, and the signature image.
  - Participants with the same role and company are merged into one line.
- **Font: Arial everywhere** in the document (Word and PDF). Sizes: main title 18pt, sub-headings 15pt, everything else 12pt.
- **Green = the logo green `#788850`** (light tint for the subject background).
- The app UI uses **Heebo** for everything (unified, including the welcome screen).
- File names: `דו"ח פיקוח עליון - <project subject> - DD.MM.YYYY.docx/.pdf`.
- PDF pages are rendered as JPEG images (text not selectable); the Word file is fully editable. Word layout is slightly simpler (no rounded cards, numbers not in circles).

## Code structure
Everything is in **one self-contained `index.html`** (~275KB, no build step, no npm dependencies). Three `<script>` blocks:
1. **`SupLib`** – export library with no dependencies: store-only ZIP writer + CRC32, WordprocessingML helpers (RTL runs, paragraphs, tables, images), `buildDocx(model)`, and `buildPdf` (one JPEG per A4 page). Exports `{ buildDocx, buildPdf, crc32 }` (also `module.exports` for Node tests).
2. **Letterhead defaults** – `DEFAULT_HEADER`, `DEFAULT_FOOTER` (large base64 JPEGs; avoid printing them).
3. **App IIFE** – sections marked with `/* ---------- name ---------- */`:
   utils · state (`S`) · storage (IndexedDB `pikuach-elyon` v1, stores `reports` and `meta`, memory fallback) · factories (`newReport`, `normalizeReport`, `nextProjNo`, `participantLines`, `ccLines`, `recipients`) · Microsoft 365 / OneDrive sync (`CLOUD`) · saving · toast & busy · images · navigation (`go`, `render`; screens `list`, `project`, `report` with tabs `details`/`findings`/`export`, `finding`, `settings`, `login`) · views · letter layout engine (canvas pages shared by preview and PDF) · export (`fileBase`, `saveFile`, `sendMail`) · sketch editor (`SK`) · voice note (`REC`, `recJoin`) · photo grid · signature pad · events (one delegated click handler over `data-act` → `ACT` map) · init.
- Rendering is string-template HTML into `#app`; all user text goes through `esc()`.
- `window.claude.use('downloads')` is used when running inside the Claude artifact viewer (`S.dl`); outside it, normal downloads / Web Share are used.

## Data and sync
- Data lives in the browser's IndexedDB per device and per URL (changing the site URL loses access to old data). Photos are stored as data URLs inside each report.
- **Cloud sync is off while `config.json` has empty `clientId`/`tenantId`** – the app then works exactly as before, local only. `config.json` is not loaded on `file:` or inside Claude.
- When configured: MSAL-free OAuth2 auth-code + PKCE against `login.microsoftonline.com/<tenantId>`, scopes `openid profile email offline_access User.Read Files.ReadWrite.AppFolder`. Only accounts in the tenant whose email ends with `@<domain>` (default `kav-banof.co.il`) are accepted.
- Storage: each user's private OneDrive app folder (`/me/drive/special/approot`): `settings.json` and `reports/<id>.json`. Sync after edits (debounced ~6s), on returning to the app, on `online`, and every 90s. Last-writer-wins by `updatedAt`; an open report isn't replaced under the user. Settings → "חשבון המשרד": sync now, sign out, sign out and wipe device.
- Browser refresh tokens expire after about a day of no use → user signs in again.

### One-time Microsoft 365 setup (not done yet as of the last conversation)
Needs a Microsoft 365 admin: Entra → App registrations → New, single tenant, platform **SPA** with redirect URI `https://giorafan.github.io/Pikuah/` (with trailing slash), delegated Graph permissions `Files.ReadWrite.AppFolder` + `User.Read` (grant admin consent if required). Put the Application (client) ID and Directory (tenant) ID in `config.json` (they are not secrets).

## Deployment
- Hosted on **GitHub Pages** from `main` / root: https://giorafan.github.io/Pikuah/
- Any push to `main` redeploys within a minute or two. Users may need to close/reopen the app twice to get the new version (browser cache).
- Voice dictation needs HTTPS (works on the Pages site, not in the Claude viewer and not reliably from `file:`).
- Installed via "Add to Home Screen" (iOS Safari share menu / Android Chrome menu).

## Testing
- No test suite in the repo. Earlier versions were tested in headless Chromium (full flow, sync against a simulated Microsoft endpoint) and Word output opened in LibreOffice. Prefer adding a small Playwright or Node test harness if you change export logic, and say what you could not test on real devices.

## Known issues / limits
- Speech: Chrome/Edge use Google's online service (needs internet); Windows also needs OS microphone privacy permission; Firefox has no speech-to-text; Brave usually blocks it; Safari/Mac need system dictation enabled; on iPhone it may fail when launched from the Home Screen icon (open in Safari instead). A Windows Chrome failure the owner reported was not reproduced; diagnostics were added instead. Android duplicate-text fix not yet confirmed on a real device.
- Emailing: the PDF cannot be attached automatically without a server.
- Google Photos on desktop isn't reachable from the gallery picker (needs Google OAuth); on phones it already appears in the gallery.
- Project number auto-increment counts only reports on the current device (unless synced).
- Real Microsoft sign-in has never been tested against the office tenant; attached-document sync wasn't tested separately; large photo-heavy reports take time to upload.

## Open items
- The owner has more improvements to request (he moved the work here for that) – ask him what they are.
- Microsoft 365 app registration and filling `config.json`.
- A React Router rewrite was proposed and **shelved by the owner** – keep the single-file, no-build architecture unless he asks again.
- Possible later: copy open remarks from the previous round into a new round.

See `docs/conversation-history.md` for the full history of decisions.
