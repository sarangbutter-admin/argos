# Royal Sarbut platform (demo)

A clickable demo of the multi-store loyalty card platform. **Everything is pretend data kept in the browser** (localStorage): no real logins, WhatsApp codes, API keys or server.

What you can try:
- **Store owner:** sign up (waits for approval), log in, add branches (website, GoFood, GrabFood, ShopeeFood, till, or **your own type** with "Other…"), each with a web address and its own example API key; edit branches.
- **Cards:** name, icon, style, colours, size, quarter stamps; rewards with a **type** (free item, discount % or Rp, gift, blind box, free delivery), minimum purchase, valid days, "at" or "every N"; **how stamps are earned** (per order, per amount, per item, minimum order, max per order and per day, and an own rule per branch type); ticket messages and the expiry reminder; tap animations; scan sheet colours; whether customers may change the look; apply the card to all branches or chosen ones (a branch belongs to one card).
- **Sarang's earning rules (v3):** a **stamp card** or a **points balance** card (rewards cost points; the customer taps Use and gets a code); a **product list** with each product's value and its other names (how GoFood / GrabFood / ShopeeFood spell it); a value for items not in the list; per amount counts the order **after discounts, without the delivery fee**; **reward items earn nothing**; delivery-app orders with the member code **add by themselves, wait for Claim, or give nothing** (per card); website and till orders **wait for the customer to tap Claim** within N hours (or add by themselves); the customer can switch off "add delivery-app stamps automatically". The ticket preview shows every line and why.
- **Connections:** each branch shows ON with its card or OFF; a pretend kitchen display (Rhea) sync adds its stores as branches.
- **Give a stamp** with the items ("2 Salt Bread", "1 Free Dip (reward)"), subtotal, discount and delivery fee (shows what the ticket would print), or **make a QR slip** code; members; **login codes on WhatsApp**: the platform number, your own number (pretend QR link) or your official API (demo).
- **Platform owner:** password `demo`; approve or reject stores, see every store, reset the demo data.
- **Customer:** log in with a name, a WhatsApp number and any 6 digits; cards with a switcher, full screen or framed, member code and rewards to copy, expiry countdown, **Scan QR** (type a slip code), **Alerts**, **History**, **Settings** (your name, the card's style and colours when the store allows), log out with two taps; join a store.

The card look (6 styles, palettes, stamps, flip) is copied from the Sarang shop. The real platform will reuse these screens with a real server (Netlify) and the loyalty engine from the Sarang shop.

## Publish on GitHub Pages
Settings > Pages > Source: Deploy from a branch > `main`, folder `/ (root)` > Save. The site appears at `https://sarangbutter-admin.github.io/argos/`.
