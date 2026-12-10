# Nirvi — Kanchipuram Silk Saree Website

A saree store for **Nirvi**, made by **PRSMC Digital Technologies**, with one full page for every saree. Add sarees to the bag, make a GST tax invoice, and send the order with the total to WhatsApp **8108789081**.

<p>
<img src="screenshots/01-hero.png" width="49%">
<img src="screenshots/02-six-moods.png" width="49%">
<img src="screenshots/03-the-rack.png" width="49%">
<img src="screenshots/04-try-the-look.png" width="49%">
<img src="screenshots/05-the-weave.png" width="49%">
<img src="screenshots/06-bridal.png" width="49%">
<img src="screenshots/07-visit.png" width="49%">
<img src="screenshots/08-bag.png" width="49%">
<img src="screenshots/09-invoice.png" width="49%">
<img src="screenshots/10-sent.png" width="49%">
<img src="screenshots/12-saree-page.png" width="49%">
<img src="screenshots/13-saree-mobile.png" width="49%">
</p>

Prompts: [PROMPTS.md](PROMPTS.md) · Process: [HOW-WE-MADE.md](HOW-WE-MADE.md)

## Run it

Open `index.html` in any browser. No build step. The page uses Google Fonts and three.js from a CDN, so it needs the internet.

## Put it on Vercel

The site is static. It needs no build step and no server. `index.html` sits at the root, and the saree pages use `#/saree/<slug>`, so no routes or rewrites are needed.

**From the Vercel dashboard (no install):**

1. Open [vercel.com/new](https://vercel.com/new) and log in.
2. Choose **Deploy** without a Git repository, then drag this project folder onto the page. Or upload a zip of `index.html`, `assets/` and `vercel.json`.
3. Press **Deploy**. Vercel gives a URL like `nirvi.vercel.app`.

**From the command line:**

```bash
npm i -g vercel
vercel login
vercel --prod
```

Run the last command in this folder. Set the framework preset to **Other** and leave the build command and output folder empty. Vercel serves the root folder as is.

`vercel.json` sets a one-day cache on `assets/`. `.vercelignore` keeps the docs, the screenshots and the tool folders out of the upload. To use a custom domain, add it in **Project → Settings → Domains**.

## Sections

1. **Hero** — showroom photo, maroon glass nav pill, "Woven for the Divine.", gold ticker.
2. **Six Moods** — six arch windows that tilt in 3D.
3. **The Rack** — eight pieces on a 3D coverflow with an order sheet.
4. **Try the Look** — three styled looks that tilt in 3D.
5. **The Weave** — a live three.js silk weave with colour swatches.
6. **Bridal** — five bridal sarees on an arch-topped 3D carousel.
7. **Visit** — contact rows, WhatsApp button, credits.
8. **Bag** — a drawer with quantity, size option and billing details.
9. **Tax invoice** — a printable GST invoice with the full amount.
10. **Sent** — a short confirmation with the invoice number, the total and a copy-again link, shown after the bag goes to WhatsApp.
11. **Saree pages** — one page for each of the 16 sarees and the blouse, with a crop gallery, size options, price, spec table, weave story, care, delivery rules and three related sarees.

## Scroll motion

A gold progress line sits at the top of the page and fills as you scroll.

- **Hero** — the text lifts and the photo drifts as the first screen goes away.
- **The Rack** — the whole rail leans back up to 7° as it comes up the screen, and settles flat when it is in the middle.
- **Bridal** — each arch card tilts up to 8° with the scroll, and the title block lifts 18 px.
- **Six Moods** — the six arches move up and down in a wave, each at its own step.
- **Try the Look** — the row drifts 34 px and each photo inside its card slides a little against the scroll.
- **The Weave** — the panel tips back up to 9° with a small lift.
- **Visit** — the showroom photo inside the quote card slides 20 px.
- **Reveal** — section heads fade up, and the rack, looks, moods and bridal stages fade in on first view.
- **Saree pages** — the main photo, the three close crops and the weave photo all slide at their own speed, and a price bar rises from the bottom after the first screen.

![Scroll tilt on the rack](screenshots/11-scroll-rack.png)

All of it stops when the browser asks for less motion (`prefers-reduced-motion`).

## Saree pages

Every rack piece, look and bridal saree opens its own page. The page has its own address: `index.html#/saree/temple-maroon`. The browser Back button returns to the last page.

- **Crop gallery** — full drape, pallu close-up, border close-up and bodice close-up. Tap a crop, or use the left and right arrow keys. The crops are zoomed from the same photo, because each piece has one photo.
- **Details** — size options with the price change, add to bag, WhatsApp order, six-row spec table (silk, zari, border, pallu, length, weight), weave story, care and delivery rules.
- **Sticky bar** — after the first screen, a bar at the bottom shows the name, the price and the two order buttons.
- **More silk** — three related sarees, each with its own link.

To add a saree, add an entry to `P`, `L` or `B` in `index.html` and give it a `slug` in `META`. The detail text comes from the `d` or `s` line and the `sp` overrides.

## Bag and GST invoice

- **Add to bag** from a rack piece, a look, a bridal saree or the weave. The bag is saved in the browser, so a refresh keeps it.
- **Size option** — free size, with blouse stitching (+₹1,500) or blouse + fall (+₹2,200). The price in the bag and on the invoice uses the option.
- **Billing details** — name and phone are needed. Address, state and buyer GSTIN are optional.
- **GST** — 5% on silk sarees and blouses, already included in the price. HSN 5007 for silk, 6211 for the blouse. Inside Tamil Nadu the invoice shows CGST 2.5% + SGST 2.5%. Outside Tamil Nadu it shows IGST 5%.
- **Invoice** — number like `NV/26-27/0001`, date, bill-to, item table, taxable value, tax split, round off, total and amount in words. Print / Save PDF uses the browser print dialog. Send on WhatsApp opens chat with the invoice number, items, tax and total.
- **Send on WhatsApp** from the invoice opens the chat with the full invoice text. After it opens, the bag empties and a short confirmation shows the invoice number, the total and a "Copy invoice text again" link. The invoice stays on the page for print and can be opened again from the empty bag with "View last invoice".
- **Send bag on WhatsApp** works without an invoice and sends the bag total.

Change the shop GSTIN in one place: `const SELLER={...gstin:''}` in `index.html`. While it is empty, the invoice prints "GSTIN: To be added". The tax rate is `const GST=5`.

## Ordering

Every order button opens WhatsApp on **+91 81087 89081** with a ready message. Change the number in one place: `const PHONE='918108789081'` in `index.html`.

## Images

`assets/hero.jpg` and the mannequin photos are AI-generated placeholders. `assets/mood*.jpg`, `assets/look-*.jpg`, `assets/bridal-manjal.jpg`, `assets/rack-gold.jpg` and `assets/rack-blouse.jpg` are cropped from the reference screenshots, so they are small. Replace them with the original photos and keep the same file names.
