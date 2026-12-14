# Kaalora – online watch store

A single-page watch shop: search, Flipkart-style filters and sorting, quick view, case colours, wishlist, compare, cart with coupons, checkout, order tracking, stock labels and a seller panel.

## Run locally
Open `index.html` in a browser. No build step needed.

## Host on GitHub Pages
Repository **Settings → Pages → Build and deployment → Deploy from a branch → `main` / `(root)`**.
The site will be live at `https://<your-username>.github.io/kaalora/`.

## Use your own product photos
Put photos in `images/` and map product ids in `PHOTOS` near the top of the script in `index.html`, e.g. `const PHOTOS={1:'images/classic-40.jpg'};`

## Note
Products, brands, ratings and prices are sample data. Cart, orders and seller listings are stored in each visitor's browser; payments are not collected.
