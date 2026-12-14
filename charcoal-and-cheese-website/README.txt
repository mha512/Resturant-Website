Charcoal & Cheese Website - Source Code
========================================

Contents
--------
index.html       Complete website markup, CSS, menu data and JavaScript
assets/          Burger layers, food images and the local Three.js library

Run locally
-----------
Open a terminal inside this folder and run:

    python3 -m http.server 8000

Then open http://localhost:8000 in your browser.

You can also upload index.html and the assets folder together to any static
web host. Keep their relative paths unchanged.

Notes
-----
- Google Fonts are loaded from Google's CDN, so the intended fonts need an
  internet connection.
- This is the approved front-end version with the scroll-driven burger story,
  menu, cart and checkout flow.
- Live kitchen orders still require connecting the restaurant's backend/POS.
  The current checkout prepares/copies the order and links to the branch and
  official ordering site.
- Confirm prices, hours, phone/WhatsApp and delivery terms with the restaurant
  before production launch.
