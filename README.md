# Shanti Spices — Achaar Masala Website (Repository 3)

A responsive, single-page product website for Shanti Spices, established in Jabalpur in 1972.

## Files

- `index.html` — website content and structure
- `styles.css` — layout, visual styling, responsive behaviour and animation styling
- `script.js` — product selection, ingredient details, WhatsApp enquiries, pointer interaction, scroll navigation and scroll-led recipe storytelling
- `assets/shanti-logo.png` — original Shanti logo supplied by the business
- `assets/achaar-masala-front.webp` — original front product photograph supplied by the business
- `assets/achaar-masala-back.webp` — original back-of-pack photograph supplied by the business
- `assets/achaar-packet-isolated.png` — transparent cutout traced from the supplied front product photograph for the hero section
- `IMAGE-CREDITS.html` — attribution and licence information for external fruit and vegetable photography

## What's changed in Repository 3

1. The hero uses a transparent cutout traced from the original Shanti Achaar Masala packet photo. The cutout sits directly over the page background, with a soft ambient halo and floor shadow rather than a dome-shaped image frame. It responds subtly to pointer movement and can be clicked to move to the product section.
2. The numbered `01 / 02 / 03` facts strip is replaced by a single business line: established in Jabalpur in 1972, with a direct wholesale enquiry link.
3. The restrained ivory, sage, forest-green and terracotta colour family is retained, with a slightly glossier finish on the product selector and recipe stage.
4. Ingredient descriptions explain their culinary role in flavour, aroma, colour, seasoning or the pickle mixture. They are not medical or health claims.
5. The preparation section is now scroll-led. As visitors move through mango, lemon, mixed vegetable, jackfruit and chilli chapters, the sticky visual updates and fruit/vegetable imagery animates into the glass vessel. Individual preparation steps highlight automatically as they enter the reading area; no manual step selection is required.
6. The existing logo-shaped loader, core scroll reveals, gradient ambience, navigation, product selector, WhatsApp integration and wholesale enquiry form are retained.
7. The “STRAIGHT FROM THE PACK” callout is removed.

## Product variants

All pack sizes use the same supplied product photograph. Selecting a size updates the weight, MRP and WhatsApp enquiry:

- 100g — MRP ₹32
- 200g — MRP ₹60
- 500g — MRP ₹130

## Preparation information and accuracy

The mango quantities and lemon-specific notes are transcribed from the supplied back-of-pack photograph. The label says to heat 200g mustard oil, remove it from the heat, add 100g Shanti Achaar Masala and 50g salt, stir, allow the mixture to cool and add 1kg cut mango pieces. For lemon pickle, the label says not to add oil and specifies 10g ajwain per kg. The packaging lists mixed vegetable, jackfruit and chilli pickles but does not provide separate quantities for these varieties; the website says to follow the usual household method rather than inventing measurements.

## Ingredient copy

Ingredient descriptions are limited to common culinary roles and flavour contributions. No health, medicinal or nutritional benefits are claimed.

## External fruit/vegetable imagery

The recipe stage loads 4K-class or high-resolution fruit and vegetable images from Wikimedia Commons. A live internet connection is required for these visuals. Please see [`IMAGE-CREDITS.html`](IMAGE-CREDITS.html) for authors, original file links, image dimensions and licences. The supplied Shanti product and logo images remain local assets in the ZIP.

## Publishing on GitHub Pages

1. Create a new public repository, for example `shanti-spices-website-3`.
2. Extract this ZIP and upload its contents directly to the repository root. Do not upload the parent folder as a nested directory.
3. Confirm `index.html`, `styles.css`, `script.js`, `.nojekyll`, `README.md`, `IMAGE-CREDITS.html` and the `assets` directory are at the root.
4. Open repository **Settings → Pages**.
5. Set Source to **Deploy from a branch**, branch `main`, folder `/(root)`, then save.
6. Wait for the GitHub Pages deployment to complete and open the published URL.

## Business contact details

- WhatsApp: +91 9630258055
- Email: shantispicesjabalpur@gmail.com
- Phone: 0761 401 2713
- Address: Shahi Naka, Gada, Jabalpur, Madhya Pradesh, India

## Motion and accessibility

GSAP and ScrollTrigger are loaded from a CDN. A native fallback keeps content visible and core interactions usable if the animation library is unavailable. Reduced-motion preferences are respected. The fruit visuals use high-resolution Wikimedia Commons originals and load remotely; their motion is local CSS/JavaScript.
