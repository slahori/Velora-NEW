# VELORA — GitHub Pages storefront

A responsive storefront prototype for VELORA. It includes desktop and mobile navigation, separate women’s and men’s collections, a new-in collection, product detail pages, an about page, a contact page, FAQs, a 16-piece sample catalogue, product photos, size selectors, collection search and sorting, a persistent browser bag, a simulated checkout, and starter policy pages.

## Run locally

Open `index.html` in a modern browser. No build step or package installation is needed.

## Deploy to GitHub Pages

In the repository, open **Settings → Pages**. Choose **Deploy from a branch**, select the main branch and `/ (root)`, then save. The site uses relative asset paths and works under a project URL.

## Before accepting real orders

The catalogue, names, photos, sizes, prices, delivery rates, contact address and policy pages contain sample or starter content. Confirm those details and image rights before launch. The checkout is a demo: it does not create an order, check inventory, transmit customer details or take payment. Connect a payment provider and fulfilment/inventory system before accepting orders. The contact form opens the visitor’s email app and does not send directly from the site. Update the privacy notice if a backend or form service is added.

## Pages and files

- `index.html` — homepage and complete sample catalogue
- `women.html`, `men.html`, `new-in.html` — browsable collection pages
- `product.html?id=...` — product detail pages for the sample catalogue
- `about.html`, `contact.html`, `faq.html` — supporting pages
- `products.js`, `pages.js`, `site-shell.js` — shared catalogue and page behavior
- `styles.css` — shared responsive design
- `privacy.html`, `terms.html`, `shipping-returns.html` — starter policy pages
- `assets/` — VELORA logo and provided photography
