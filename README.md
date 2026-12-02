# QYNO MART — Marketplace Demo

A responsive front-end prototype for a multi-vendor marketplace, published with GitHub Pages.

## Included
- Product catalogue, category filters, search, sorting and price filters
- Shopping cart, quantity changes and wishlist
- Demo customer profile and simulated checkout/order history
- Seller dashboard to add and remove demo listings
- Admin overview of demo products, sellers and orders
- Responsive desktop and mobile layouts

## Run locally
1. Download or clone this repository.
2. Open the folder in Visual Studio Code.
3. Open `index.html` in a browser, or use the VS Code Live Server extension.

## Publish
GitHub Pages can serve this static project from the repository's `main` branch and root folder. After committing changes, allow a few minutes for deployment.

## Important limitations
This is a **front-end learning demo**, not a production marketplace:
- Data is stored in the current browser's localStorage and does not sync between users or devices.
- Demo sign-in is not secure authentication.
- Seller/admin screens are not protected by server-side roles.
- Checkout does not collect payment or create a real shipment.
- No real order processing, refunds, tax calculation, seller payouts, moderation or customer support backend is connected.

## Next stage for a real marketplace
Add a backend and database (for example Supabase), secure authentication and role-based access, image storage, server-side inventory/order logic, and a payment gateway with verified webhooks. Configure Row Level Security and validate all prices and permissions on the server. Complete legal, tax, privacy, security and operational reviews before accepting real customers or payments.
