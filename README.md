# Miela — Skincare e-commerce prototype

Start by opening index.html in your browser, or open this folder in VS Code/Codex.
For a local web server, run `python3 -m http.server 8000` from this folder and visit http://localhost:8000.

## Structure
- index.html: shared navigation, layout, footer and shopping bag
- style.css: responsive visual system, pastel panels and dimensional buttons
- app.js: client-side page routes, product catalog, filtering, search, product detail, skin quiz, shopping bag and demo checkout
- assets/: original Miela campaign and four product images, optimized to WebP

This is a fictional brand prototype. Prices and descriptions are concept content. No real payment, inventory, fulfillment, medical product claims, newsletter subscription or order processing are connected. The cart is saved locally when browser storage is available.

The initial source is a dependency-free static website. To extend it, edit the product array in app.js, customize style.css and add optimized images in assets/.
