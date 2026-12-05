# STUDIO 09 — clothing shop demo v2

Mobile-first clothing storefront with separate catalogue, product detail, cart and checkout pages. Product variants (size/color) are stored per cart line and validated server-side before Telegram delivery.

## Deploy
- Vercel preset: Flask / Python
- Root directory: `./`
- Environment variables: `BOT_TOKEN`, `ADMIN_ID` (numeric Telegram user ID)
- Keep `vercel.json` and `requirements.txt`.

## Files
- `static/index.html` — catalogue
- `static/product.html` — product detail and variant selection
- `static/cart.html` — cart
- `static/checkout.html` — standalone checkout page
- `static/shop.js` — catalogue, cart and order flow
- `static/style-v2.css` — responsive UI
- `app.py` — demo order endpoint and server-side price/variant allowlist

The images and inventory are illustrative demo content. Replace them with the shop's real product photos, names, prices, sizes and colors before presenting it as a live store. Checkout sends a demo order to the configured Telegram admin; it does not process payment or create a real fulfilment order.
