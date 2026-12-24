# Design Spec: PUBG Mobile Viewer Donation Page — 『ACE』C A T

**Date:** 2026-12-24  
**Repository:** `https://github.com/ChongChi-hub/qr_ace_cat.git`  
**Workspace:** `/Users/trongtri/Documents/ma_anh_dai_ace`  
**Language:** Vietnamese (`vi`)  
**Site Kind:** `gaming` (static HTML/CSS/JS for GitHub Pages)

---

## 1. Intent & Why

Create a fast, focused static HTML/CSS/JS donation landing page themed around **PUBG Mobile** so livestream/channel viewers can donate directly to **`『ACE』C A T`** using the owner's uploaded **VietQR (MB Bank)** code, hosted free on **GitHub Pages**.

## 2. Goals, Non-Goals & Anti-Goals

### Goals
- Immediately present **`『ACE』C A T`** and the **PUBG Mobile** theme on the first screen (`100svh`).
- Keep donating friction-free: display the VietQR code clearly above the fold with a pure white quiet zone so banking apps scan reliably on dark surfaces, plus a one-click **Tải mã QR** (`download`) action for viewers browsing on phones.
- Provide concise, plain Vietnamese instructions for both **PC/TV viewers** (scan camera directly) and **mobile viewers** (save QR image → scan from gallery inside banking app).
- Maintain visual craft and responsive integrity across `1440x900`, `1024x768`, `820x1180`, `768x1024`, `390x844`, and `320px` (no horizontal overflow, no overlapping text, crisp contrast).
- Deploy cleanly via GitHub Pages from `main` branch root (`index.html`, `.nojekyll`, `assets/`).

### Non-Goals
- No backend server, database, payment verification webhook, or livestream alert overlay.
- No e-commerce cart, UC/item shop, tournament bracket, clan recruitment application, or contact form.
- No multi-page app or build toolchain (no bundler required for GitHub Pages).

### Anti-Goals
- Do **not** invent a plain-text bank account number, account holder name, PUBG Mobile ID, social media handles/links, donor leaderboards, or donation milestone numbers that the user did not provide.
- Do **not** obscure, crop, tint, filter, or overlay badges/text on the VietQR image itself (would break QR scanning).
- Do **not** add popups, modal overlays on load, auto-playing audio, or violet/lavender accents.

---

## 3. Constraints & User-Provided Assets

- **Display Name:** `『ACE』C A T`
- **QR Asset:** `/Users/trongtri/.gemini/antigravity/brain/0efab4fe-e97b-4869-b3ce-504bf977075d/.user_uploaded/media_1798118548967_6167ea72.jpg`  
  - Decoded payload: VietQR (`970422` = MB Bank, open amount — viewer chooses amount in their banking app).  
  - Destination in repo: `assets/img/qr-ace-cat.jpg` (copied verbatim without altering QR modules).
- **GitHub Remote:** `https://github.com/ChongChi-hub/qr_ace_cat.git` (currently empty; default branch `main`).
- **Frontend Craft Rules:** Follows `design-taste-frontend` (`site-kind: gaming`, `page-type: software` for tech/gaming system tokens, dealt palette/type/hero/close/footer/moments, 1-section-per-screen height rhythm, no modals/popups, automated `copy-lint`, `consistency`, `layout/check`, `perf`, and `gate` verification).

---

## 4. Approaches Considered

1. **Tactical Landing Page (Selected by User — Option 1):**  
   A focused 3–4 screen PUBG Mobile-themed static page (`index.html` + `assets/`) placing `『ACE』C A T` and the VietQR code prominently on screen 1, followed by scan instructions for PC/Mobile, channel/donation transparency notes, and a clean closing footer.  
   *Trade-off:* Slightly taller than a single-card widget, but delivers genuine PUBG Mobile atmosphere and clear mobile scan instructions without burying the QR.
2. **Single-Screen QR Card (Rejected):**  
   One non-scrolling viewport card with name, QR, and download button.  
   *Trade-off:* Fastest possible build, but too thin to convey PUBG Mobile theme or guide mobile gallery scanning.
3. **Streamer Showcase + Donate Tiers (Rejected):**  
   Full creator bio, highlight gallery, and suggested donation tiers before reaching the QR.  
   *Trade-off:* Requires inventing bio/social/photo content not provided by the user and adds scroll friction before donating.

---

## 5. Architecture & Section Design

### Page Structure (1 Section per Screen at Desktop)
1. **Fixed Top Navigation (`header.nav`)**
   - Left: Brand mark + `『ACE』C A T` linking to `#top`.
   - Center/Right links: `Quét QR` (`#top`), `Cách chuyển` (`#huong-dan`), `Thông tin` (`#thong-tin`).
   - Primary action button: `Tải mã QR` (triggers download of `assets/img/qr-ace-cat.jpg`, consistent wording across nav, hero, close, and phone bar).
2. **Screen 1 — Hero (`#top`, `--h: 1`)**
   - Full-bleed dark tactical PUBG Mobile setting backdrop (licensed stand-in battleground photography via `photos.mjs search` since no client artwork was provided, or dealt gaming hero structure).
   - Left/primary column:
     - `<h1>`: `『ACE』C A T — Ủng hộ PUBG Mobile` (clear category + name within hero `maxChars`).
     - Sub-line (`.hero__lead`): Plain explanation that viewers can scan the VietQR (MB Bank) code to support livestreams and squad sessions directly, with one hard fact (`VietQR MB Bank · Mức ủng hộ tùy chọn`).
     - Primary button: `Tải mã QR` (`download="VietQR-ACE-CAT.jpg"`); optional secondary link/button: `Mở ảnh QR` (opens `assets/img/qr-ace-cat.jpg` full-resolution in a new tab or `#huong-dan` anchor — no modal popup).
   - Visual/QR frame (above the fold on desktop, stacked cleanly below text on mobile):
     - Crisp VietQR card on a solid `#ffffff` inner quiet-zone pad (`12px–16px`) inside a tactical dark container, keeping the QR immediately scannable with zero overlay text or caption underneath.
3. **Screen 2 — Hướng dẫn quét mã (`#huong-dan`, `--h: 1`)**
   - `<h2>`: `Cách quét mã VietQR`
   - Two equal cards (`PC / Màn hình lớn` and `Điện thoại đang xem trực tiếp`):
     - PC: Mở app ngân hàng hoặc ví điện tử hỗ trợ VietQR → chọn Quét QR → hướng camera vào mã trên màn hình và nhập số tiền muốn ủng hộ.
     - Mobile: Nhấn **Tải mã QR** để lưu ảnh về máy → mở app ngân hàng → chọn Quét QR → chọn **Ảnh có sẵn / Thư viện** và chọn ảnh vừa tải.
   - Paired with a dealt gaming/tactical visual or diagram/photography frame per `design-taste-frontend` section rules.
4. **Screen 3 — Thông tin nhận ủng hộ (`#thong-tin`, `--h: 1`)**
   - `<h2>`: `Thông tin mã ủng hộ`
   - Clear factual rows/cards covering only verifiable facts:
     - Tên hiển thị: `『ACE』C A T`
     - Hình thức: `Chuyển khoản VietQR (MB Bank)`
     - Mức ủng hộ: `Tùy chọn trực tiếp trong app ngân hàng`
     - Quyền riêng tư: `Trang tĩnh không lưu thông tin cá nhân hay lịch sử giao dịch`
   - Holds the dealt `design-taste-frontend` moment/background photography (`data-source="stand-in"`).
5. **Screen 4 — Close & Footer (`footer.closing`, `--h: 1`)**
   - Dealt close block reinforcing `『ACE』C A T` + primary `Tải mã QR` action.
   - Minimal footer directory with anchor links (`#top`, `#huong-dan`, `#thong-tin`), copyright year `2026`, and single-line photo attribution (`credits.html`) if stand-in photos are used.
6. **Mobile Action Bar (`nav.actionbar`)**
   - Shown only on viewports `< 640px` once the hero button scrolls out of view, exposing `Tải mã QR`.

### Visual Direction (Builder-Dealt via `design-taste-frontend`)
- Palette, typography pairing, hero structure, close, footer, rhythm, buttons, mark, and interactive moment are dealt via `start.mjs`, `deal.mjs`, and `moments.mjs` (filtering out any violet/lavender hues).
- Tactical dark gaming ground (`site-kind: gaming`) with high-contrast legible typography (`>= 4.5:1` body, `>= 7:1` main text), while keeping the VietQR code itself on pure `#ffffff` background.

### GitHub Pages Deployment
- Root files: `index.html`, `.nojekyll`, `credits.html` (if stand-in photos used), `share.jpg`, `favicon.svg`, `assets/...`.
- Initialize `git init -b main`, add remote `origin https://github.com/ChongChi-hub/qr_ace_cat.git`, commit site files, push `main` to `origin`.
- Configure GitHub Pages (via `gh` CLI if authenticated, or provide exact GitHub Pages activation status / URL `https://chongchi-hub.github.io/qr_ace_cat/`).

---

## 6. Left to the Builder

- Run `design-taste-frontend` dealers (`deal.mjs`, `start.mjs`, `moments.mjs`, `photos.mjs search`) to select exact palette tokens, fonts, stand-in PUBG-style tactical setting photos, and layout variants.
- Verify QR contrast and scannability in headless Chrome screenshots (`1440`, `1024`, `820`, `768`, `390`, `320`).
- Pass `copy-lint.mjs`, `consistency.mjs`, `assets/layout/check.mjs`, `perf.mjs`, and `gate.mjs`.
- Execute git commit + push to `origin/main` and verify/report GitHub Pages deployment status.
