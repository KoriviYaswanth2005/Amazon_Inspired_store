# Amazonia — Amazon-inspired e-commerce frontend

A responsive, animated e-commerce portfolio demo built with HTML5, CSS3, Bootstrap 5, Bootstrap Icons and vanilla JavaScript.

> This is an independent learning project inspired by common e-commerce patterns. It is not affiliated with Amazon. Checkout, sign-in, support forms and payment options are simulated; no real payments are processed.

## Run in VS Code
1. Extract `amazon-inspired-store.zip`.
2. Open the `amazon-inspired-store` folder in VS Code.
3. Open `index.html` directly in a browser, or use the **Live Server** VS Code extension and choose **Open with Live Server**.
4. Internet access is needed for Bootstrap, Bootstrap Icons, Google Fonts and remote sample product images.

## Included features
- Responsive desktop/tablet/mobile header and navigation
- Animated rotating hero carousel and promotional cards
- 56 sample products across Electronics, Fashion, Home, Beauty, Books and Sports
- Product catalog, category routes, deals, best sellers and search results
- Live search suggestions with thumbnails
- Category, price, rating and brand filters; sorting by popularity, rating, price and discount
- Product details with image thumbnails, quantity selection, wishlist and related products
- Persistent cart and wishlist using LocalStorage
- Quantity controls, item removal, coupon `SAVE10`, delivery rule and order totals
- Multi-step demo checkout with delivery form, review, payment method selection and confirmation
- Locally saved demo order history
- Account overview, demo sign-in modal, profile, seller interest, contact, returns, privacy and terms pages
- Toast notifications, category dropdown, mobile navigation, newsletter demo form and back-to-top control
- Reduced-motion support, keyboard-friendly controls and responsive styling

## Routes
Use the top navigation or hash routes such as `#home`, `#products`, `#category/Electronics`, `#deals`, `#bestsellers`, `#product/P001`, `#cart`, `#checkout`, `#orders`, `#wishlist`, `#account`, `#seller`, `#contact`, `#returns`, `#privacy` and `#terms`.

## Important limitations
- This is a frontend-only demo. No server, inventory API, secure authentication, real order fulfillment or real payment gateway is connected.
- Cart, wishlist and demo orders are saved only in the current browser's LocalStorage.
- Product imagery uses remote image URLs and may require internet access; fallback images are provided for product cards.
- Product records and reviews are illustrative sample data.
