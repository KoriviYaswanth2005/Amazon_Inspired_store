# Amazonia — Amazon-inspired E-commerce Front-end

A responsive, animated e-commerce demo built by **Yaswanth Infotech** with HTML5, CSS3, Bootstrap 5, Bootstrap Icons and vanilla JavaScript.

> This is an independent learning project inspired by common e-commerce patterns. It is not affiliated with Amazon. Checkout, sign-in, support forms and payment options are simulated; no real payments are processed.

## Features

- Responsive header and navigation for desktop, tablet and mobile
- Animated rotating hero carousel and promotional cards
- 56 sample products across Electronics, Fashion, Home, Beauty, Books and Sports
- Product catalog, category pages, deals, best sellers and search results
- Live search suggestions with thumbnails
- Filters by category, price, rating and brand; sorting by popularity, rating, price and discount
- Product pages with image thumbnails, quantity selection, wishlist and related products
- Persistent cart and wishlist using `localStorage`
- Quantity controls, item removal, coupon `SAVE10`, delivery rule and order totals
- Multi-step demo checkout: delivery form, review, payment method and confirmation
- Locally saved demo order history
- Account overview, demo sign-in modal, profile, seller interest, contact, returns, privacy and terms pages
- Toast notifications, mobile navigation, newsletter demo form and back-to-top button
- Reduced-motion support, keyboard-friendly controls and responsive styling

## Project structure

```
.
├── index.html            # Single page app shell
├── css/
│   ├── style.css         # Main styling
│   └── responsive.css    # Breakpoints for tablet and mobile
├── js/
│   ├── app.js            # Routing, cart, wishlist, checkout and UI logic
│   └── products.js       # Sample product data
└── README.md
```

## Running the project

No build step is needed.

1. Clone the repository:
   ```bash
   git clone https://github.com/KoriviYaswanth2005/Amazon_Inspired_store.git
   cd Amazon_Inspired_store
   ```
2. Open `index.html` directly in a browser, or use the **Live Server** extension in VS Code and choose **Open with Live Server**.
3. An internet connection is needed for Bootstrap, Bootstrap Icons, Google Fonts and the sample product images.

## Routes

Use the top navigation or hash routes such as:

`#home`, `#products`, `#category/Electronics`, `#deals`, `#bestsellers`, `#product/P001`, `#cart`, `#checkout`, `#orders`, `#wishlist`, `#account`, `#seller`, `#contact`, `#returns`, `#privacy`, `#terms`

## Limitations

- This is a front-end demo. No server, inventory API, secure authentication, order fulfilment or payment gateway is connected.
- Cart, wishlist and demo orders are saved only in the current browser's `localStorage`.
- Product images are remote URLs. Fallback images are shown on product cards when they fail to load.
- Product records and reviews are illustrative sample data.

## Licence

Created for educational and learning purposes. © Yaswanth Infotech. All rights reserved.
