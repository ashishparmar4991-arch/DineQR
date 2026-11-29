DineQR 🍽️
DineQR is a QR-based restaurant menu and ordering prototype. Customers scan a restaurant QR code to open the menu, browse food, add items to their cart, and place an order.
How it works
A customer scans the restaurant's QR code.
The website opens directly to the customer menu (customer.html).
The customer browses the menu, adds items to the cart, and submits an order.
The restaurant owner uses the separate owner app to manage menu items, tables, and demo orders.
Project files
index.html — redirects visitors to the customer menu.
customer.html — customer-facing menu and ordering interface.
DineQR (2).html — separate owner app prototype/dashboard.
Hosting
Host the files together in the repository root using GitHub Pages or another static hosting service. The QR code should point to the published site URL so customers land on the menu.
Current prototype limitations
Orders and app data are currently demo/local browser data; they are not sent to a shared restaurant server.
Online payment is not connected. Payment options shown are demonstration UI only.
The owner app is a prototype and does not yet have secure, real authentication.
A backend/database is needed for live order delivery to the restaurant, shared menu updates, and real payment integration.
Goal
Keep the customer experience simple: scan QR → view menu → add to cart → place order. The owner dashboard remains separate from the customer menu.
