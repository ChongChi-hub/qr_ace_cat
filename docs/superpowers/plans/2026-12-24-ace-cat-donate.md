# 『ACE』C A T PUBG Mobile Donation Page Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build and deploy a PUBG Mobile-themed static HTML/CSS/JS viewer donation website for `『ACE』C A T` featuring the provided MB Bank VietQR code on GitHub Pages (`ChongChi-hub/qr_ace_cat`).

**Architecture:** A 4-screen static landing page (`index.html` at repository root using relative `assets/...` paths) built on the `design-taste-frontend` system (`site-kind: gaming`, `page-type: software`). Screen 1 presents `『ACE』C A T` and the scannable VietQR card immediately above the fold with direct download (`download="VietQR-ACE-CAT.jpg"`) and full-res open links; Screen 2 provides PC and mobile scanning steps; Screen 3 presents verified donation facts and the dealt visual moment; Screen 4 holds the closing band and minimal footer with photo credits.

**Tech Stack:** Static HTML5, CSS3 (`assets/system.css`, `assets/layout/layout.css`, `assets/motion/motion.css`, `assets/backgrounds/backgrounds.css`, minimal scoped page CSS), Vanilla ES Modules (`assets/system.js`, `assets/layout/layout.js`, `assets/moments/moments.js`), Node 22+ (`design-taste-frontend` CLI & headless Chrome verification scripts), Git & GitHub Pages.

**Spec:** [2026-12-24-ace-cat-donate-design.md](file:///Users/trongtri/Documents/ma_anh_dai_ace/docs/superpowers/specs/2026-12-24-ace-cat-donate-design.md)

## Global Constraints

- Display name verbatim: `『ACE』C A T`
- Language: Vietnamese (`<html lang="vi">`)
- Source QR image: `/Users/trongtri/.gemini/antigravity/brain/0efab4fe-e97b-4869-b3ce-504bf977075d/.user_uploaded/media_1798118548967_6167ea72.jpg` copied to `assets/img/qr-ace-cat.jpg` with zero module distortion, rendered inside a pure `#ffffff` quiet zone (`>= 12px` padding), no text/gradient/overlay on the QR.
- Zero invented data: no fabricated plain-text bank account number, account holder name, PUBG Mobile ID, social handles/links, donor leaderboards, or suggested donation tiers.
- No modals, popups, auto-playing audio, or violet/lavender hues (`OKLCH` 270°–330°).
- All asset and page links must use relative paths (`assets/...`, `credits.html`, `#...`) so GitHub Pages subpath hosting (`/qr_ace_cat/`) resolves every resource cleanly.
- Every section at `1440x900` fits cleanly in 1 or 2 screens (`--h: 1` or `2`), passes `copy-lint.mjs`, `consistency.mjs`, `assets/layout/check.mjs`, `perf.mjs`, and `gate.mjs`.
- GitHub remote: `https://github.com/ChongChi-hub/qr_ace_cat.git` (`main` branch root with `.nojekyll`).

## Review Focus

1. **QR scannability on dark tactical UI:** The VietQR image loses its white quiet zone, gets darkened/tinted by CSS, or shrinks below readable size on `390px`/`320px` phones.
   - *Pinned by:* Task 1 (CoreImage QR payload verification on copied asset) & Task 4 (headless Chrome render + computed `backgroundColor` `#ffffff`, padding `>= 12px`, and QR bounding width checks at `1440`, `390`, `320`).
2. **Mobile gallery-scan workflow broken:** The `Tải mã QR` button points to a broken relative path, lacks `download="VietQR-ACE-CAT.jpg"`, or `nav.actionbar` obscures content/QR at `390px`/`320px`.
   - *Pinned by:* Task 3 (explicit attributes on primary CTA and `nav.actionbar`) & Task 4 (`consistency.mjs` `links`, `collide`, `tap-size`, `off-viewport` checks at `390` and `320`).
3. **Typography overflow with `『ACE』C A T`:** The full-width brackets `『ACE』` and spaced `C A T` wrap awkwardly or clip in the hero `<h1>`, nav logo, or `320px` viewport.
   - *Pinned by:* Task 4 (`layout/check.mjs` `hero-fold`, `hero-lines`, `overflow-x` + visual screenshot inspection at `1440`, `1024`, `820`, `768`, `390`).
4. **Copy integrity & `copy-lint` failures:** Missing hard fact on screen 1, inconsistent CTA wording between nav/hero/close/phone-bar, or banned phrasing.
   - *Pinned by:* Task 2 (`copy-lint.mjs index.html --kind gaming` exit 0) & Task 4 (`gate.mjs index.html` passing `copy-headline`, `copy-fact`, `action-repeat`).
5. **GitHub Pages subpath breakage:** Root-leading URLs (`/assets/...`) or Jekyll ignoring dotfiles/assets break CSS/JS/images after pushing to `https://github.com/ChongChi-hub/qr_ace_cat.git`.
   - *Pinned by:* Task 1 (`.nojekyll` creation) & Task 3 (relative-path audit grep check returning zero `/assets/` leading-slash URLs).

---

### Task 1: Workspace Setup, Git Init & QR Asset Preparation

**Files:**
- Create: `.gitignore`
- Create: `.nojekyll`
- Create: `assets/` (copied from `/Users/trongtri/.gemini/config/skills/design-taste-frontend/assets`)
- Create: `assets/img/qr-ace-cat.jpg` (copied from user upload)
- Create: `.taste-skill/` (arm gate state; gitignored)

**Interfaces:**
- Produces: Git repo on `main` with `origin` `https://github.com/ChongChi-hub/qr_ace_cat.git`; `assets/` runtime kit; verified `assets/img/qr-ace-cat.jpg`.

- [ ] **Step 1: Initialize git repository and configure remote + `.gitignore` + `.nojekyll`**

Run:
```bash
git init -b main
git remote add origin https://github.com/ChongChi-hub/qr_ace_cat.git
```
Write `.gitignore` excluding `.taste-skill/` and `shots/`, and create empty `.nojekyll`.

- [ ] **Step 2: Copy `design-taste-frontend` kit assets and the VietQR image**

Run:
```bash
cp -R /Users/trongtri/.gemini/config/skills/design-taste-frontend/assets ./assets
mkdir -p ./assets/img
cp /Users/trongtri/.gemini/antigravity/brain/0efab4fe-e97b-4869-b3ce-504bf977075d/.user_uploaded/media_1798118548967_6167ea72.jpg ./assets/img/qr-ace-cat.jpg
```

- [ ] **Step 3: Verify `assets/img/qr-ace-cat.jpg` decodes cleanly to the original VietQR payload**

Run:
```bash
swift -e '
import CoreImage, Foundation
let url = URL(fileURLWithPath: "./assets/img/qr-ace-cat.jpg")
let ci = CIImage(contentsOf: url)!
let det = CIDetector(ofType: CIDetectorTypeQRCode, context: nil, options: [CIDetectorAccuracy: CIDetectorAccuracyHigh])!
let msgs = det.features(in: ci).compactMap { ($0 as? CIQRCodeFeature)?.messageString }
print(msgs)
precondition(msgs == ["00020101021138570010A000000727012700069704220113VQRQAENTS35400208QRIBFTTA53037045802VN62150107NPS686908006304F1C8"])
'
```
Expected: Command exits `0` and prints the exact VietQR payload string.

- [ ] **Step 4: Arm the finish gate**

Run:
```bash
node /Users/trongtri/.gemini/config/skills/design-taste-frontend/scripts/gate.mjs \
  --start index.html \
  --kind gaming \
  --category "Trang nhận ủng hộ VietQR PUBG Mobile" \
  --primary "Tải mã QR"
```
Expected: `.taste-skill/build.json` created without error.

- [ ] **Step 5: Commit spec, plan, ignore rules, and base assets**

Run:
```bash
git add .gitignore .nojekyll docs/ assets/
git commit -m "chore: initialize repo, design docs, and base frontend assets"
```

---

### Task 2: Deal Visual System, Fetch Stand-in Setting Photos & Write Copy

**Files:**
- Create: `.taste-skill/deal-output.txt` (scratch log of dealt values)
- Create: `assets/img/photo-*.webp` (fetched stand-in tactical setting photos)
- Create: `copy-draft.md` (temporary Vietnamese copy draft in `.taste-skill/copy-draft.md` for `copy-lint` before HTML assembly)

**Interfaces:**
- Produces: Dealt palette CSS block (`:root`), typography link & tokens, dealt hero ID, dealt nav/footer/close/rhythm/buttons/mark/moment IDs, fetched `<img>` tags in `assets/img/`, and lint-clean Vietnamese copy.

- [ ] **Step 1: Run `design-taste-frontend` dealers from project root**

Run:
```bash
SKILL=/Users/trongtri/.gemini/config/skills/design-taste-frontend
node "$SKILL/assets/layout/deal.mjs" --type software --kind gaming --has setting --history .taste-skill/layout-history.json
node "$SKILL/scripts/start.mjs" deal --page gaming --trade gaming --history .taste-skill/history.json
node "$SKILL/scripts/moments.mjs" pick --page gaming --count 1 --fits section,statement --photo --history .taste-skill/history.json
node -e "for(const l of process.argv.slice(1)){const o=l.split('|');console.log(o[Math.floor(Math.random()*o.length)])}" \
  "nav-mega|nav-centre|nav-cards" \
  "footer-dark|footer-statement" \
  "close-word|close-type" \
  "dark-band|media-band|space" \
  "solid|pill|block" \
  "wordmark|initial|arc|ring|stack|dots"
```
Record the first non-violet palette & first typography pairing (re-dealing only if violet appears), then generate the exact `:root` CSS block with:
```bash
node "$SKILL/scripts/start.mjs" css --page gaming --palette <palette-id> --type <type-id> --radius soft --history .taste-skill/history.json
```

- [ ] **Step 2: Search and inspect stand-in PUBG Mobile setting photographs**

Run:
```bash
SKILL=/Users/trongtri/.gemini/config/skills/design-taste-frontend
node "$SKILL/scripts/photos.mjs" search "abandoned industrial building dusk" --count 6 --out .
node "$SKILL/scripts/photos.mjs" search "desert ruins landscape" --count 6 --out .
```
Inspect selected candidate images visually via `read_file` or verify dimensions/subjects have no readable brand logos or close-up faces; select 2–3 cohesive dark/moody setting photos (1 hero setting layer, 1–2 section/moment frames).

- [ ] **Step 3: Fetch chosen stand-in photos into `assets/img/`**

Run:
```bash
node "$SKILL/scripts/photos.mjs" fetch <id1> <id2> --hero <id1> --out . --lqip
```
Verify generated files exist under `assets/img/` and preserve relative `assets/img/...` paths.

- [ ] **Step 4: Draft Vietnamese copy in `.taste-skill/copy-draft.md` and run `copy-lint.mjs`**

Write the voice card + exact copy for:
- Nav: `『ACE』C A T`, links (`Quét QR`, `Cách chuyển`, `Thông tin`), primary CTA `Tải mã QR`.
- Hero `<h1>`: `『ACE』C A T · Ủng hộ PUBG Mobile` (within hero `maxChars`), `.hero__lead`: clear 1-sentence explanation + hard fact `VietQR MB Bank · Mức ủng hộ tùy chọn`, primary CTA `Tải mã QR`, secondary link `Mở ảnh QR`.
- Section 2 (`#huong-dan`): `<h2>Cách quét mã VietQR</h2>` + 2 concise cards (`Trên màn hình máy tính` and `Trên điện thoại đang xem`).
- Section 3 (`#thong-tin`): `<h2>Thông tin nhận ủng hộ</h2>` + factual spec rows (`Tên kênh: 『ACE』C A T`, `Ngân hàng: VietQR · MB Bank`, `Số tiền: Tùy chọn trong app ngân hàng`, `Dữ liệu: Trang tĩnh, không lưu giao dịch`).
- Close & Footer (`footer.closing`): Closing heading + `Tải mã QR` + anchor links + `© 2026 『ACE』C A T` + credits slot.

Run:
```bash
node /Users/trongtri/.gemini/config/skills/design-taste-frontend/scripts/copy-lint.mjs .taste-skill/copy-draft.md --kind gaming
```
Expected: `0` FAILs (fix any FAIL or unintended WARN before moving to Task 3).

---

### Task 3: Build `index.html`, Page Styles, Favicon & Photo Credits

**Files:**
- Create: `index.html`
- Create: `favicon.svg`
- Create: `credits.html` (generated via `photos.mjs credits --out . --write`)
- Modify: `assets/` only if adding a site-specific `assets/site.css` (do **not** modify kit files `system.css`, `system.js`, `layout.css`, `motion.css`, `cards.css`).

**Interfaces:**
- Consumes: Dealt tokens/IDs, `assets/img/qr-ace-cat.jpg`, fetched `assets/img/photo-*.webp`, lint-clean copy from Task 2.
- Produces: Complete `index.html` + `assets/site.css` + `favicon.svg` + `credits.html`.

- [ ] **Step 1: Create `favicon.svg` from the dealt mark (or `『ACE』C A T` initial `A` / tactical mark using `--p-ink`)**

Create `favicon.svg` matching `system.md` Head rules.

- [ ] **Step 2: Build `index.html` from `assets/starter.html` and dealt hero/moment templates**

Key implementation details:
- Copy structure from `assets/starter.html`; paste dealt `:root` tokens and Google Fonts `<link>` in `<head>`; include `assets/system.css`, `assets/ui/cards.css`, `assets/motion/motion.css`, `assets/backgrounds/backgrounds.css`, `assets/layout/layout.css`, and `assets/site.css`.
- Set `<html lang="vi" data-type="software" data-radius="soft" data-buttons="<dealt>" data-motion="on" data-ground="<dealt>">` and `<meta name="page-type" content="software">`, `<meta name="site-kind" content="gaming">`, `<meta name="theme-color" content="<--p-bg>">`.
- Include the `m-enter` and `mo-js` `<head>` inline scripts plus `modulepreload` tags for `assets/moments/moments.js`, `assets/moments/lib.js`, and the dealt moment.
- Include top `<body>` comment recording the deal line (kind, palette, type pairing, hero, close, footer, rhythm, buttons, mark, moment).
- Mount `<header class="nav ...">`, `<main id="top">` containing Screen 1 Hero (`#top`, `--h: 1` with `『ACE』C A T`, VietQR card in `.qr-frame` with `#ffffff` quiet zone, `Tải mã QR` download button, `Mở ảnh QR` link), Screen 2 (`#huong-dan`, `--h: 1`), Screen 3 (`#thong-tin`, `--h: 1` with dealt moment), `<footer class="closing ...">` (`footer.closing`), and `<nav class="actionbar">`.
- Use **only relative paths** (`assets/...`, `favicon.svg`, `credits.html`, `share.jpg`) — zero leading slashes `/assets/...`.

- [ ] **Step 3: Write minimal scoped `assets/site.css` for `.qr-frame`**

Keep `assets/site.css` strictly scoped to the QR presentation inside the visual slot:
- `.qr-card`: crisp dark container aligned to grid/panel tokens (`--g-alt`, `--r-lg`), no nested box bloat.
- `.qr-quiet`: `background: #ffffff; padding: 14px; border-radius: var(--r-md); display: inline-block;` ensuring a high-contrast `#ffffff` quiet zone around `assets/img/qr-ace-cat.jpg` at all widths.
- `.qr-img`: `display: block; width: 100%; max-width: 280px; height: auto; aspect-ratio: 1 / 1; image-rendering: pixelated;` (or `crisp-edges`) so QR modules stay sharp without distortion.

- [ ] **Step 4: Generate `credits.html` and verify relative paths**

Run:
```bash
node /Users/trongtri/.gemini/config/skills/design-taste-frontend/scripts/photos.mjs credits --out . --write
! grep -rnE '(src|href)="/(assets|credits|share|favicon)' index.html credits.html
```
Ensure the one-line credit summary printed by `photos.mjs credits` is pasted inside `<details class="credits">` in `footer.closing`.

---

### Task 4: Automated Browser Verification, Visual Inspection & Gate Pass

**Files:**
- Create (gitignored): `shots/` screenshots
- Create: `share.jpg` (copied from `shots/1440-tiles/desktop-sec-01-a.jpg` or hero shoot output)
- Modify (if needed): `index.html`, `assets/site.css`

**Interfaces:**
- Consumes: `index.html`, `assets/site.css`, `credits.html`.
- Produces: Zero-FAIL `copy-lint`, `consistency`, `layout/check`, `perf`, `gate` results and verified `share.jpg`.

- [ ] **Step 1: Run `copy-lint.mjs` and `moments.mjs check`**

Run:
```bash
SKILL=/Users/trongtri/.gemini/config/skills/design-taste-frontend
node "$SKILL/scripts/copy-lint.mjs" index.html --kind gaming
node "$SKILL/scripts/moments.mjs" check index.html --page gaming
```
Expected: Both exit `0`.

- [ ] **Step 2: Run `consistency.mjs` and `assets/layout/check.mjs` across desktop, tablet, and phone**

Run sequentially in foreground:
```bash
SKILL=/Users/trongtri/.gemini/config/skills/design-taste-frontend
node "$SKILL/scripts/consistency.mjs" index.html --widths 1440,1024,820,768,390 --rhythm-widths 1440,820,768,390 --profile .taste-skill/chrome-check --page gaming --category "Trang nhận ủng hộ VietQR PUBG Mobile" --primary "Tải mã QR"
node "$SKILL/assets/layout/check.mjs" --url index.html --profile .taste-skill/chrome-check --sizes 1440x900,1024x768,820x1180,768x1024,390x844 --shots shots/layout
```
Expected: Zero FAIL findings (including `hero-fold`, `hero-lines`, `section-height`, `overflow-x`, `text-contrast`, `links`).

- [ ] **Step 3: Capture screenshots via `shoot.mjs`, copy `share.jpg`, and run `perf.mjs`**

Run:
```bash
SKILL=/Users/trongtri/.gemini/config/skills/design-taste-frontend
node "$SKILL/scripts/shoot.mjs" --url index.html --w 1440 --out shots/1440.png --profile .taste-skill/chrome-check
node "$SKILL/scripts/shoot.mjs" --url index.html --w 1024 --out shots/1024.png --profile .taste-skill/chrome-check
node "$SKILL/scripts/shoot.mjs" --url index.html --w 768x1024 --out shots/768.png --profile .taste-skill/chrome-check
node "$SKILL/scripts/shoot.mjs" --url index.html --w 390 --out shots/390.png --profile .taste-skill/chrome-check
node "$SKILL/scripts/perf.mjs" index.html --profile .taste-skill/chrome-check
```
Copy hero tile from `shoot.mjs` output to `./share.jpg`.
Inspect `shots/1440.png`, `shots/768.png`, `shots/390.png` and `shots/layout/` via `read_file` to visually verify:
- `『ACE』C A T` headline and VietQR card fit cleanly above the fold.
- VietQR white quiet zone (`#ffffff`) is intact with crisp black modules and no text/badge overlay.
- Equal left/right edges, readable contrast, and zero overlap at `390` and `768`.

- [ ] **Step 4: Verify QR quiet-zone & `320px` + download attributes via `gate.mjs`**

Run:
```bash
node /Users/trongtri/.gemini/config/skills/design-taste-frontend/scripts/gate.mjs index.html
```
Fix any reported FAILs (and re-run `consistency.mjs` / `gate.mjs` if edits were made) until output ends with `GATE: PASS` or `GATE: OPEN`.

---

### Task 5: Commit Final Build & Deploy to GitHub Pages

**Files:**
- Modify/Stage: `index.html`, `assets/site.css`, `assets/img/...`, `favicon.svg`, `credits.html`, `share.jpg`

**Interfaces:**
- Consumes: Gate-passing site files.
- Produces: Pushed `main` branch on `https://github.com/ChongChi-hub/qr_ace_cat.git` and GitHub Pages deployment status.

- [ ] **Step 1: Verify git status excludes `.taste-skill/` and `shots/`, then commit**

Run:
```bash
git status --short
git add index.html favicon.svg credits.html share.jpg assets/
git commit -m "feat: build PUBG Mobile VietQR donation page for 『ACE』C A T"
```

- [ ] **Step 2: Push `main` to `origin`**

Run:
```bash
git push -u origin main
```
Expected: `main -> main` pushed cleanly to `https://github.com/ChongChi-hub/qr_ace_cat.git`.

- [ ] **Step 3: Check or enable GitHub Pages deployment**

Check `gh` CLI availability and auth; if authenticated, enable GitHub Pages on `ChongChi-hub/qr_ace_cat` (`source: { branch: "main", path: "/" }`) via `gh api` and verify `gh api repos/ChongChi-hub/qr_ace_cat/pages` reports `https://chongchi-hub.github.io/qr_ace_cat/`. If `gh` is not authenticated/permitted, document the exact 2-click GitHub Settings step (`Settings -> Pages -> Deploy from a branch -> main / (root)`) in the final report without bypassing any access control.
