# Source Paths — loyalty-to-locs-website

Every file in this repository, where it came from, and what was changed.

- **Source repository:** `Loyaltytolocs/LoyaltyToLocs` ("Ecommerce site", public)
- **Source branch:** `Loyaltytolocs-patch-1` (the repository default)
- **Source HEAD:** `0307552aa304a21bf8c0d21a4ad2febf266b3513`
  ("Add files via upload", 2023-11-01)
- **How the files were obtained:** read through the GitHub API
  (`get_file_contents`; large binaries via the raw URL the API returned
  for the same commit). The original repository was not modified, and
  its local backup mirror was not used as the copy source.
- **Blob SHA** below is the GitHub blob SHA of the source file. Files
  marked "unchanged" are byte-identical to the source (blob SHA matches).
  The three fixed files differ only by the bug fixes listed in the README.

## Website pages (repo root in source → repo root here)

| File in this repo | Source path (repo / branch / path) | Size (bytes) | Source blob SHA | Notes |
|---|---|---|---|---|
| `Home.html` | LoyaltyToLocs / Loyaltytolocs-patch-1 / `Home.html` | 10459 | `d02a9779c8dca0c1dc3a158109e740fe74489092` | Unchanged |
| `FrontPage.html` | LoyaltyToLocs / Loyaltytolocs-patch-1 / `FrontPage.html` | 3396 | `7893cfcb40fdfee756f8cc7e30d82b106dabf55b` | Unchanged |
| `Shopping Cart.html` | LoyaltyToLocs / Loyaltytolocs-patch-1 / `Shopping Cart.html` | 7546 (source) → 13433 (here) | source `65ae5d7ad4799023390f26df6b1858dcdea5cb88` | **Fixed:** empty-cart-message bug, Dec 6, 2026 placeholder-crash bug, and Dec 6, 2026 label fix (see README). A demo checkout (order summary + confirmation, front-end only) was added December 6, 2026 — see README. Note: this file now uses LF line endings (the source used CRLF), so a diff against the original shows every line changed. Complete copy — NOT the broken/truncated `main`-branch copy. Identical complete copies also exist on `Loyaltytolocs-patch-2` and on PR branch `Loylaty-To-Locs-Ecommerce-Project` (`looplab/Shopping Cart.html`, SHA `65ae5d7a…`). |
| `registrationPage.html` | LoyaltyToLocs / Loyaltytolocs-patch-1 / `registrationPage.html` | 4229 (source) → 4253 (here) | source `a75119c60296359369dc80a705ce8dd23b1334ab` | **Fixed:** form given `name="registrationForm"` |
| `signInPage.html` | LoyaltyToLocs / Loyaltytolocs-patch-1 / `signInPage.html` | 2451 (source) → 2439 (here) | source `7374af61f4449ea6944cf5961ac2002e5ac3d3cd` | **Fixed:** script now reads `document.forms["SignInForm"]` |
| `API.html` | LoyaltyToLocs / Loyaltytolocs-patch-1 / `API.html` | 3491 | `6615d43fc0001ad9335a0b8e13bc65ad31b54213` | Unchanged. Spring-form JSP "Save Customer", not a REST API. |
| `ShoppingCart.js` | LoyaltyToLocs / Loyaltytolocs-patch-1 / `ShoppingCart.js` | 0 | `e69de29bb2d1d6434b8b29ae775ad8c2e48c5391` | Unchanged, 0 bytes, unused (working cart JS is inline in `Shopping Cart.html`). |

Why the root copies: the root pages link to `css/…` and `img/…`
relative paths, which resolve correctly in this flat layout. The
`looplab/` copies of the same pages (e.g. `looplab/Home.html`,
12,292 bytes) are a different variant and were **not** used; they remain
in the original repository.

## Stylesheets (`looplab/css/` in source → `css/` here)

| File in this repo | Source path | Size | Source blob SHA | Notes |
|---|---|---|---|---|
| `css/FrontPage.css` | LoyaltyToLocs / Loyaltytolocs-patch-1 / `looplab/css/FrontPage.css` | 1367 | `77580e5ab6d13ce22c32d77d7ab7f60aa039e3a7` | Unchanged |
| `css/Home.css` | LoyaltyToLocs / Loyaltytolocs-patch-1 / `looplab/css/Home.css` | 1196 | `f9663433c7d9ae1e816892ecc178a6fade3fc6e2` | Unchanged |
| `css/ShoppingCart.css` | LoyaltyToLocs / Loyaltytolocs-patch-1 / `looplab/css/ShoppingCart.css` | 1054 | `d1d0a2aa690c763f12eb3d3578576a49229a226c` | Unchanged |
| `css/signInPage.css` | LoyaltyToLocs / Loyaltytolocs-patch-1 / `looplab/css/signInPage.css` | 820 | `36f6278c8c6f4dc2dd6792d6508f107c6b8a0b8b` | Unchanged |

## Images (`looplab/img/` in source → `img/` here)

All files from `looplab/img/` on `Loyaltytolocs-patch-1`, **except** the
Photos archives/directories listed under "Excluded" below. Every staged
image was verified byte-identical to its source blob (size + blob SHA
match).

| File in this repo | Source path | Size | Source blob SHA |
|---|---|---|---|
| `img/Booking.html` | `looplab/img/Booking.html` | 132 | `932572119fffee02a5944a3766d7358e2c508791` |
| `img/Hair video.mp4` | `looplab/img/Hair video.mp4` | 9018165 | `80ad6bfbcb2aff8782c8e3bdd2a53a3dd6fd76b8` |
| `img/LOGO.htm` | `looplab/img/LOGO.htm` | 30171 | `a7731a0d5a3121067c827a9a3a821992b789468f` |
| `img/LOGO.png` | `looplab/img/LOGO.png` | 107082 | `c56a2faa3d6bedd56873ffef73e9dfbee6fe9485` |
| `img/Ltl.jpg` | `looplab/img/Ltl.jpg` | 38147 | `b7490e93e7339dab6a576030104ad3d0b0e9f5cc` |
| `img/collage of hair.jpg` | `looplab/img/collage of hair.jpg` | 1931287 | `87e6694ecf0f8df99032c7f1e03cde511cc74658` |
| `img/create-section1.jpg` | `looplab/img/create-section1.jpg` | 360289 | `aa4d1b4af1d2d8a00e100e059971c1bed5bb386c` |
| `img/detox pic.HEIC` | `looplab/img/detox pic.HEIC` | 1791190 | `2893d20db99cd4d8be98d20c93b3846cb28ba1ad` |
| `img/explore-section1.jpg` | `looplab/img/explore-section1.jpg` | 169033 | `eac2be0e54196ae56a726eb4d34fba46ff1b7061` |
| `img/hair pics.jpg` | `looplab/img/hair pics.jpg` | 220612 | `da2261fb614b1934923b9debd5187df145d5e8db` |
| `img/home.jpg` | `looplab/img/home.jpg` | 314474 | `68474cbf957fe0a8ba79d001d767a2062f6deda1` |
| `img/meNchrispic.jpg` | `looplab/img/meNchrispic.jpg` | 311811 | `986a1a4c80822354be0bf8e0b289caa8b16907d6` |
| `img/pics.HEIC` | `looplab/img/pics.HEIC` | 1160541 | `bcc860e8d3ff1ab828ba66bf016b8ff4485f0ec3` |
| `img/share-section1.jpg` | `looplab/img/share-section1.jpg` | 277174 | `504f86959f74c82706986d8db3f9150204bad66b` |

Images actually referenced by the pages in this repo: `img/Ltl.jpg`
(`Shopping Cart.html`); `img/Hair video.mp4`, `img/collage of hair.jpg`,
`img/meNchrispic.jpg` (`Home.html`); `img/hair pics.jpg`
(`FrontPage.html`). The other images (`LOGO.png`, `LOGO.htm`,
`create-section1.jpg`, `explore-section1.jpg`, `share-section1.jpg`,
`home.jpg`, `detox pic.HEIC`, `pics.HEIC`) are in `looplab/img/` in the
source and are kept as site assets; they are not referenced by the
pages included here as far as the materials reviewed show.

## New files (written for this staging copy, no source)

| File | Notes |
|---|---|
| `README.md` | Written for this repo (see README). |
| `.gitignore` | IntelliJ, `.class`/`.jar`, OS files, `node_modules`. |
| `SOURCE-PATHS.md` | This file. |

## Excluded — deliberately not included

- `looplab/img/Photos.zip` (4,927,729 bytes), `looplab/img/Photos (1).zip`
  (7,044,953 bytes), `looplab/img/Photos (2).zip` (5,909,011 bytes) —
  personal iPhone Photos archives (each holding HEIC photo + MOV Live
  Photo material per the inventory). **Not included.**
- `looplab/img/Photos/`, `looplab/img/Photos (1)/`,
  `looplab/img/Photos (2)/` — extracted copies of the same personal
  photos in the source repo. **Not included.**
- Everything else in the original repository (111 Java files, archives,
  `RanaesWork.iml`, `web.xml`, Spring XML, etc.) belongs to other
  staging projects and is **not** in this repo.

## Credentials

No credentials were found in any file included here. The only
credential-like strings in the included pages are the words "password"
as form field names/labels and the password RegEx patterns themselves.
Database credentials flagged in the inventory live in Java
configuration files that are not part of this project and were not
copied here; no credential value is reproduced in this file or in the
README.
