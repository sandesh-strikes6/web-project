# Sajilo

A responsive e-commerce storefront for the Nepali market, built with HTML, CSS and vanilla JavaScript. No frameworks, no build step, no dependencies.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Getting Started](#getting-started)
- [Project Structure](#project-structure)
- [Customization](#customization)
- [Limitations](#limitations)
- [Contributing](#contributing)
- [License](#license)
- [Acknowledgements](#acknowledgements)

## Overview

Sajilo (Nepali for "easy") is a front-end marketplace demo covering the core shopping experience: browsing by category, searching, sorting, saving favourites and a quick checkout flow. Prices are displayed in Nepalese Rupees (Rs.).

## Features

**Shopping**
- Product catalogue across six categories: Fashion, Electronics, Home & living, Beauty, Sports & outdoors and Groceries
- Live search by product name, brand or description
- Category filtering from the navigation bar, category cards, brand banners and hero promotions
- Sorting by featured, price (low to high) and price (high to low)
- Wishlist with a dedicated filtered view
- Cart counter and quick-checkout dialog

**Interface**
- Hero carousel with three rotating promotions
- Limited-time offer countdown
- Newsletter sign-up form with inline confirmation
- Toast notifications for user actions
- Fully responsive layout with breakpoints at 900px and 640px

**Accessibility and persistence**
- Semantic landmarks, ARIA labels and live regions for dynamic updates
- Visible keyboard focus styles and screen-reader-only form labels
- Respects the `prefers-reduced-motion` setting
- Cart count and wishlist are saved in the browser using `localStorage`

## Getting Started

### Prerequisites

- A current version of Chrome, Edge, Firefox or Safari
- An internet connection (fonts and product images are loaded from external services)

### Installation

```bash
git clone https://github.com/<your-username>/sajilo.git
cd sajilo
```

### Running locally

Open `product.html` directly in your browser, or serve the folder with a local web server:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000/product.html`.

## Project Structure

```
sajilo/
├── product.html   # Page markup and application logic (inline script)
├── style.css      # Stylesheet, including responsive rules
└── README.md
```

## Customization

**Adding a product.** Duplicate an existing `<article class="product-card">` inside `#product-grid` and update its content and data attributes:

| Attribute | Description |
| --- | --- |
| `data-category` | One of `fashion`, `electronics`, `home`, `beauty`, `sports`, `groceries` |
| `data-price` | Numeric price in rupees, used for sorting |
| `data-name` | Unique, lowercase product name, also used as the wishlist identifier |

**Editing hero promotions.** Update the `heroSlides` array in the inline script. The slide counter label is fixed at three slides, so adjust it if you add or remove entries.

**Styling.** All styles live in `style.css`. The file is organized in layers, and later rules override earlier ones, so make changes in the final section to ensure they take effect.

**Stored data.** The browser stores two keys, `sajilo-cart-count` and `sajilo-wishlist`. Clear them from your browser's developer tools to reset the demo.

## Limitations

This project is a front-end demonstration and is not connected to a backend.

- The cart is a counter only; items are not listed or itemised
- Checkout is a demonstration and does not collect payment or store orders
- Newsletter sign-ups are not sent or stored
- The countdown timer is illustrative and restarts when it reaches zero

## Contributing

Contributions are welcome.

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m "Add your feature"`
4. Push the branch: `git push origin feature/your-feature`
5. Open a pull request

## License

Distributed under the MIT License. See `LICENSE` for details.

## Acknowledgements

- Photography from [Unsplash](https://unsplash.com)
- Typography: [DM Sans](https://fonts.google.com/specimen/DM+Sans) and [Manrope](https://fonts.google.com/specimen/Manrope) via Google Fonts
