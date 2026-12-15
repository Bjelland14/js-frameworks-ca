# Online Shop – JavaScript Frameworks Course Assignment

An online shop built with React, TypeScript and Vite for the Noroff JavaScript Frameworks course assignment.

**Live site:** https://js-frameworks-ca-lloyd.netlify.app/

![The product list, with search, sorting and discount badges](screenshots/products.webp)

## Description

Users can browse products, search and sort them, view product details, add products to a shopping cart, adjust quantities, complete a checkout flow, and use a validated contact form.

The application uses the Noroff Online Shop API to fetch product data, and React Context to share the cart across the whole app.

## Features

- Product browsing and product details
- Search and sorting
- Shopping cart with item count in the header, adjustable quantities, item removal and a total
- Cart saved in localStorage, so it stays after a page refresh
- Toast notifications
- Checkout success page
- Contact form validation
- Loading and error handling
- Shareable product links that also work after a page refresh
- Responsive design

## Built With

- React
- TypeScript
- Vite
- React Router
- CSS
- Noroff Online Shop API
- Netlify

## Getting Started

Install the dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

## Scripts

```bash
npm run dev       # Start the development server
npm run build     # Build for production
npm run lint      # Run ESLint
npm run preview   # Preview the production build
```

## Improvements (Portfolio 2)

- **Cart saved in localStorage:** The cart used to disappear when the page was refreshed. It is now saved in localStorage, and falls back to an empty cart if the saved data is missing or invalid.
- **Netlify redirect:** Added a `_redirects` file, so refreshing a product page or opening a shared link no longer shows a 404 page.

## AI Usage

See [ai_log.md](ai_log.md) for how I used AI in this project.

## Author

**Lloyd Bjelland**

- [Portfolio](https://lloydbjellandportfolio.netlify.app)
- [GitHub](https://github.com/Bjelland14)