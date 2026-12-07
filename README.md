# Loyalty To Locs — Website

A website with a working shopping cart for **Loyalty To Locs**, Ranae Michelle
Gaffin's hair business: natural hair products (growth oil, loc gel/cream, oil
spray, pure silk night accessories) for sale, plus stylist booking through a
Picktime link. Checkout is a front-end demo (see below); real payment is not implemented.

This is a **staging copy**, organised out of the original mixed repository
`Loyaltytolocs/LoyaltyToLocs` (public, "Ecommerce site"), where the website
lived alongside Java coursework. The original repository was **not modified**
in any way. See [SOURCE-PATHS.md](SOURCE-PATHS.md) for the exact source of
every file.

> **Status: front-end prototype.** The pages, product listings, cart, and
> client-side validation work in the browser. There is no server, no
> database, no real payment, and no deployment in this repository.

## What it is

- **Home page** (`Home.html`) — business home page: service selection by
  radio button (full service, wash-retwist-style, loc repair, home spa
  treatment / detox, starter locs), a Contact Us modal, a hair video, and
  links to Picktime booking and Google Maps. Product selection by checkbox
  and Add to Cart buttons are on `Shopping Cart.html` only, not on
  `Home.html`.
- **Front page** (`FrontPage.html`) — landing page with Sign In / Sign Up
  entry points.
- **Shopping cart** (`Shopping Cart.html`) — working in-memory cart (see
  below).
- **Registration / sign-in** (`registrationPage.html`, `signInPage.html`) —
  account forms with RegEx validation.
- **`API.html`** — despite the name, this is a Spring-form JSP titled
  "Save Customer" from the nested customer-CRUD coursework, not a REST API.
  It is kept here for completeness because it was part of the website
  files; the REST demo itself lives in a separate staging project.
- **`img/Booking.html`** — a 132-byte empty shell. Real booking is a
  Picktime link only (see Limitations).

## Technologies

- HTML, CSS, vanilla JavaScript (no build step, no framework in this project)
- Bootstrap 4.1.1, FontAwesome 5.0.13, jQuery 3.3.1, Popper 1.14.3 — all
  loaded from CDNs (see the `<link>` / `<script>` tags in `Home.html` and
  `FrontPage.html`)
- Custom styles in `css/` (`Home.css`, `FrontPage.css`, `ShoppingCart.css`,
  `signInPage.css`)

## Implemented features

- **Product listings** — hair products and pure silk accessories with
  prices: Growth Oil $30, Loc Gel $25, Loc Cream $25, Oil Spray $20,
  Pure Silk Bonnets $15, Pure Silk Durags $15, Pure Silk Loc Caps $20,
  Pure Silk Pillow Cases $45.
- **Working cart** (inline JavaScript in `Shopping Cart.html`):
  - a `products` price map and a `cart` object mapping product to quantity;
  - `calculateTotal()` sums price × quantity;
  - `updateCartDisplay()` rebuilds the cart `<li>` items in the DOM and
    appends a `Total: $xx.xx` line;
  - add-to-cart buttons for hair products (dropdown) and silk products
    (checkboxes) increment quantities and refresh the display.
  - Demonstrated in the capstone video (Video 12 / Slide 16): Growth Oil
    × 1 shows **Total: $30.00**, then adding Pure Silk Bonnets × 2 and
    Pure Silk Durags × 1 shows **Total: $75.00**
    ($30 + $15×2 + $15 = $75). Verified again in this staging copy — see
    "Verification" below.
- **RegEx validation** — email, username, and strong-password patterns
  (password requires a digit, a lowercase and an uppercase letter, minimum
  8 characters) plus a confirm-password match, with `alert()` messages
  blocking submission on failure.
- **Service selection and contact modal** on `Home.html`; **Picktime
  booking link** (`https://www.picktime.com/4f84c21f-d585-4c67-9385-8db5afe59524`)
  and a Google Maps link for the business.

## Setup — run it locally

No build, no install, no server is required. The pages are static files.

```bash
# from this directory
python3 -m http.server 8000
# then open http://localhost:8000/FrontPage.html
# (there is no index.html in the source, so open a page by name)
```

Or simply open `FrontPage.html` (or `Home.html`) directly in a browser
with `file://`. An internet connection is needed for the Bootstrap /
FontAwesome / jQuery / Popper CDNs; without it the pages still load but
lose their styling and Bootstrap behaviour. The `localhost:8097` links in
the navigation (Admin / Rest / JDBC) point at the separate Java projects
running locally and will not resolve from this repository alone.

## Coursework origins vs Ranae's custom business work

- **Ranae's own work:** the Loyalty To Locs branding, business copy,
  product and service lists and prices, the shopping cart logic, the
  registration/sign-in forms and their RegEx validation, and the site
  layout. These were built for her own operating business.
- **Coursework / tutorial-derived, kept only where it was part of the
  website files:** `API.html` is a Spring-form JSP ("Save Customer")
  from the nested customer-tracker coursework (luv2code-style
  spring-mvc-crud-demo); it is not part of the shop itself. The Java
  coursework (Student Management System / Hibernate SBA, Spring MVC
  customer CRUD, REST demo, Spring Boot/Security coursework) is **not**
  in this repository — each is being staged as its own project.
- **Not in this project:** React, Spring Boot, Angular, and PayPal
  checkout are named in the original repository README but have **zero
  code** behind them in the materials reviewed — they are not claimed
  here. No Book API, Personal Trading Workstation, or Python code was
  found in the materials reviewed, and none is included or claimed here.
  Account data is **not** stored as a JSON file: there are no `.json`
  files, and no `localStorage`, `sessionStorage`, `JSON.stringify`,
  `fetch()`, or backend endpoint in the materials reviewed. (JSON does
  appear in the capstone as the REST API *response format* for customer
  records — that is a different project.)

## Known limitations

- **Checkout is a demo, not a real payment flow.** The Checkout button
  (`#checkout-btn` in `Shopping Cart.html`) opens an order summary
  (built December 6, 2026): it lists each item with quantity and line
  total, asks for a name and email, and placing the order shows a
  confirmation screen with a generated order number (for example
  `LTL-20261206-1234`). No payment is taken, nothing is emailed, and no
  order is saved anywhere — it is front-end only, so the site works
  without any payment provider. A real payment step (for example Stripe
  Checkout) can replace the place-order step later without rebuilding
  the cart: the summary and confirmation stay the same.
- **Cart is in-memory only.** It lives in a JavaScript object; refreshing
  the page loses it. No `localStorage`, `fetch()`, or server save.
- **No remove-from-cart.** There is no button or function to remove an item
  once added; unchecking a silk checkbox does not remove it.
- **Form POSTs fail on a static server.** Registration posts to
  `signInPage.html` and sign-in posts to `Home.html`; a static server
  usually returns HTTP 501 for POST, so there is no account storage or
  authentication — client-side validation only.
- **No server-side auth.** Forms POST to other static HTML pages
  (`registrationPage.html` → `signInPage.html` → `Home.html`). There is
  no session, login check, or password storage.
- **No deployment.** No GitHub Pages, Dockerfile, CNAME, or live URL in
  the materials reviewed.
- **Booking is a link only.** `img/Booking.html` is an empty shell;
  booking is the external Picktime link above. No Picktime API or SDK
  is called. The Google Maps entry is a link only, not an embedded map.
- **No `index.html`.** The site has no standard entry point; start at
  `FrontPage.html`.
- **`ShoppingCart.js` is 0 bytes and unused.** The working cart JavaScript
  is inline in `Shopping Cart.html`; no page references
  `ShoppingCart.js`. It is kept as a 0-byte file to record that fact.
- **`main`-branch warning (source only).** The `main` branch copy of
  `Shopping Cart.html` in the original repository is broken/truncated;
  this staging copy uses the complete copy from
  `Loyaltytolocs-patch-1` (see SOURCE-PATHS.md). Do not substitute the
  `main` copy.

## Bug fixes made in this staging copy

Three bugs found in the inventory / code review were fixed here, in the
staging copy only, in December 2026 — the original repository is untouched
and still holds the March 2023 presented version. In staging history each fix is a separate commit; the push will be one fresh
commit per repository, so the pushed history will not show the separate fix
commits.

1. **Form-reference bug** — `registrationPage.html`: the `<form>` had no
   `name`, but `validateForm()` reads `document.forms["registrationForm"]`,
   so it threw a `TypeError` before any RegEx check ran. Fixed by giving
   the form `name="registrationForm"`. `signInPage.html`: the form is
   named `SignInForm`, but its script also read `"registrationForm"`.
   Fixed by making the sign-in script read `document.forms["SignInForm"]`.
2. **Empty-cart-message bug** — `Shopping Cart.html`, `updateCartDisplay()`:
   the Total `<li>` was always appended first, so the check
   `cartList.children.length === 0` could never fire and the
   "Your cart is currently empty." message was unreachable. Fixed by
   checking whether the cart object is empty (`Object.keys(cart).length
   === 0`) *before* appending the Total line, and returning early with
   just the empty message. Behaviour change, intentional: an empty cart
   now shows only the empty message (as the static initial HTML did),
   not a `Total: $0.00` line.
3. **Placeholder crash bug (found by Claude's code review, Dec 6, 2026)**
   — `Shopping Cart.html`: the first dropdown option ("Choose
   Products...") had no value, so its text became a cart key and
   `products[productId].name` crashed the cart script; the total never
   showed again for that page load. Fixed December 6, 2026 by giving the
   placeholder option `value=""`, adding a guard in the Add to Cart
   handler that alerts "Please choose a product first." and returns
   without touching the cart, and skipping any unknown cart key in
   `calculateTotal()` and `updateCartDisplay()` so a bad key can never
   crash the display again. Verified with a headless Node fake-DOM
   check: 7 checks, 7 passed (placeholder add alerts and leaves the
   cart empty; Growth Oil × 1 → `Total: $30.00`; Growth Oil × 1 +
   Bonnets × 2 + Durags × 1 → `Total: $75.00`; a pre-existing bad key
   is skipped and the total stays correct).

## Verification (this staging copy)

- **Headless Node check** (`node`, no browser, minimal DOM shim;
  jsdom was not installed, so a small fake-DOM harness was used):
  the old code was run first to reproduce both bugs
  (`TypeError` on both forms; empty cart rendering `Total: $0.00`
  with no empty message), then the fixed code was run — **15 checks,
  15 passed**, including: registration valid input returns `true`,
  bad email / short username / weak password / mismatched confirm each
  return `false`; sign-in valid returns `true`, bad username / weak
  password return `false`; cart empty → only the empty message;
  Growth Oil × 1 → `Total: $30.00`; Growth Oil × 1 + Bonnets × 2 +
  Durags × 1 → `Total: $75.00`; Growth Oil × 2 → `Total: $60.00`.
- **Local serve check:** `python3 -m http.server` on the staging
  directory; `Home.html`, `FrontPage.html`, `Shopping Cart.html`,
  `registrationPage.html`, `signInPage.html`, `API.html`,
  `css/ShoppingCart.css`, `css/Home.css`, `ShoppingCart.js` (0 bytes),
  and `img/Ltl.jpg` all returned HTTP 200.
- **Still untested:** the pages were not exercised in a real browser
  (no live-browser run was available to this worker); CDN assets were
  not loaded; the Picktime/Google Maps links were not clicked;
  the demo checkout was tested with a headless Node fake-DOM harness:
  18 checks, 18 passed (cart totals, order summary, bad-email block,
  confirmation screen and order-number format, new-order reset, and
  empty-cart checkout alert).

## Working vs planned improvements

**Working now:** product/service listings, working add-to-cart and
totals, cart display, demo checkout (order summary + confirmation, no
payment), RegEx form validation (after the fixes above), static pages
served locally.

**Planned / not yet done:** a real payment flow (Stripe Checkout or
Payment Links — the demo checkout is built so the payment step can be
swapped in later);
cart persistence (`localStorage` first, then a real backend); real
account storage and server-side auth (replacing the static-HTML
form POSTs); a booking page to replace the empty `Booking.html`
shell; an `index.html` entry point; replacing the 0-byte
`ShoppingCart.js` with the inline cart code (or deleting it);
deployment; automated tests (none exist for this project in the
materials reviewed).

## Source and history note

Original files were copied from `Loyaltytolocs/LoyaltyToLocs`, branch
`Loyaltytolocs-patch-1` (default, HEAD `0307552`), except `css/` and
`img/`, which came from `looplab/css/` and `looplab/img/` on the same
branch — see [SOURCE-PATHS.md](SOURCE-PATHS.md) for every file, its
source blob SHA, and what was excluded. **Git history was not
preserved:** the original repository's history is a flat series of
"Add files via upload" commits with no feature history, and this
staging copy was assembled file-by-file through the GitHub API, so
the new history starts with an organised import commit followed by
the two bug-fix commits. The original repository, its branches, and
its default branch were not changed.

## Privacy note

The personal iPhone Photos archives (`Photos.zip`, `Photos (1).zip`,
`Photos (2).zip` and the extracted `Photos`, `Photos (1)`, `Photos (2)`
directories in `looplab/img/`) were **deliberately excluded** from this
repository. The images in `img/` are the business website photos that
were already published in the original public repository. No credentials
were found in any file included here; the database credentials flagged
in the inventory live in Java configuration files that are **not** part
of this project.
