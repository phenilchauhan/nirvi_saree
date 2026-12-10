# How We Made It

1. **Brand idea** — Built **Nirvi**, a Kanchipuram silk saree store for **PRSMC Digital Technologies**, with a divine heritage-showroom feel: deep maroon, temple gold and ivory white.
2. **References** — Used the reference reel and its section screenshots (hero, six moods, the rack, try the look, pick a silk, reels, bridal). Kept the layout ideas, then added our own 3D motion and WhatsApp ordering.
3. **Prompting section by section** — Wrote one plain-sentence prompt per section (see `PROMPTS.md`) and built the page one section at a time.
4. **House style** — One serif and one sans font, one maroon pill button, gold small caps for labels, and white or ivory sections so every part feels like the same store.
5. **Images** — AI images for the hero, the rack pieces and the mannequin photos. Real photos cropped from the reference screenshots for the six moods, the looks, the bridal card, the gold hanger and the blouse.
6. **Interactions** — A 3D coverflow with drag and arrow keys, cards that tilt toward the cursor, an arch-topped bridal carousel, a live three.js silk weave, a pausing gold ticker and a floating WhatsApp button. A scroll pass adds a gold progress line, a small 3D tilt on the rack, bridal and weave stages, and a drift on the look and mood rows.
7. **Bag and invoice** — Added an add-to-bag button on every piece, a drawer with quantity and stitching options, and billing fields. The invoice copies the usual Indian tax format: HSN, taxable value, CGST and SGST inside Tamil Nadu, IGST outside, round off, total and amount in words. The bag is kept in `localStorage`, the invoice prints through the browser print dialog, and the same numbers go to WhatsApp 8108789081 as one text. After the send, the bag empties and a short confirmation shows the invoice number, the total and a copy-again link, while the invoice stays ready for print.
8. **Check and polish** — Took screenshots of every section and the bag and invoice at 1440 px, checked the invoice maths by hand, then fixed spacing, colour, crop and motion until it felt right. Reviewed the bag and invoice on a 390 px view too.

9. **Saree pages** — Built one page for every saree with a hash address, a four-crop gallery, spec table, size price, sticky order bar and related pieces. A router swaps the home view and the saree view, so the Back button and direct links work without a server.
10. **Scroll pass two** — Added a wave on the six moods, a slide inside the look photos, a hero lift, a fade-in for the big stages, and scroll motion on the saree page. One `onScroll` loop sets a `--s3` value from -1 to 1 on each marked element; the CSS turns that value into a tilt, a slide or a crop move. The page is still one HTML file, so `index.html#/saree/temple-maroon` opens a saree page directly.

**Tools:** Freebuff, HTML, CSS, JavaScript, three.js, AI image generation, headless Chrome.
