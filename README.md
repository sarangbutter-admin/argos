# Royal Sarbut platform (demo)

A clickable demo of the multi-store loyalty card platform. **Everything is pretend data kept in the browser** (localStorage): no real logins, WhatsApp codes, API keys or server.

What you can try:
- **Store owner:** sign up (waits for approval), log in, add branches (website, GoFood, GrabFood, ShopeeFood, till, or **your own type** with "Other…"), each with a web address and its own example API key; edit branches.
- **Cards:** name, icon, style, colours, size, quarter stamps; rewards with a **type** (free item, discount % or Rp, gift, blind box, free delivery), minimum purchase, valid days, "at" or "every N"; **how stamps are earned** (per order, per amount, per item, minimum order, max per order and per day, and an own rule per branch type); ticket messages and the expiry reminder; tap animations; scan sheet colours; whether customers may change the look; apply the card to all branches or chosen ones (a branch belongs to one card).
- **Give a stamp** with order amount and items (shows what the ticket would print), or **make a QR slip** code; members; **login codes on WhatsApp**: the platform number, your own number (pretend QR link) or your official API (demo).
- **Platform owner:** password `demo`; approve or reject stores, see every store, reset the demo data.
- **Customer:** log in with a name, a WhatsApp number and any 6 digits; cards with a switcher, full screen or framed, member code and rewards to copy, expiry countdown, **Scan QR** (type a slip code), **Alerts**, **History**, **Settings** (your name, the card's style and colours when the store allows), log out with two taps; join a store.

The card look (6 styles, palettes, stamps, flip) is copied from the Sarang shop. The real platform will reuse these screens with a real server (Netlify) and the loyalty engine from the Sarang shop.

## Publish on GitHub Pages
Settings > Pages > Source: Deploy from a branch > `main`, folder `/ (root)` > Save. The site appears at `https://sarangbutter-admin.github.io/argos/`.
