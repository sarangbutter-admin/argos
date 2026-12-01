# Royal Sarbut platform (demo)

A clickable demo of the multi-store loyalty card platform. **Everything is pretend data kept in the browser** (localStorage): no real logins, WhatsApp codes, API keys or server.

What you can try:
- **Store owner:** sign up (waits for approval), log in, add branches (website, GoFood, GrabFood, ShopeeFood, till), create cards with their own name, style, colours, size and rewards, and apply each card to all branches or chosen ones (a branch belongs to one card). Give a stamp to a customer number, see members, make example API keys.
- **Platform owner:** password `demo`; approve or reject stores, see every store, reset the demo data.
- **Customer:** log in with a name, a WhatsApp number and any 6 digits; see your cards with a switcher, member code per card, rewards to copy; join a store; "pretend an order" adds a stamp.

The card look (6 styles, palettes, stamps, flip) is copied from the Sarang shop. The real platform will reuse these screens with a real server (Netlify) and the loyalty engine from the Sarang shop.

## Publish on GitHub Pages
Settings > Pages > Source: Deploy from a branch > `main`, folder `/ (root)` > Save. The site appears at `https://sarangbutter-admin.github.io/argos/`.
