# VELORA — GitHub Pages storefront

A responsive storefront prototype for VELORA, using the finalized Canva wordmark and tagline: [open the logo](https://canva.link/3wdkmf9p3kx21do). It includes desktop/mobile styling, the provided fashion photographs, a 16-piece sample catalogue with product-specific mockup images, size selectors, category filters, search and sorting, a persistent shopping bag, a simulated checkout and starter policy pages.

## Run locally

Open `index.html` in a modern browser. No build step or package installation is needed.

## Deploy to GitHub Pages

1. Create a GitHub repository and upload the **contents** of this folder to its root (or select the folder containing `index.html` in Pages settings).
2. In the repository, open **Settings → Pages**.
3. Under build and deployment, choose **Deploy from a branch**, select the main branch and `/ (root)`, then save.
4. Wait for the Pages URL shown in Settings → Pages. All assets use relative paths, so a project site under `username.github.io/repository/` works.

## Before a public launch

- In `config.js`, set the real customer service email. Replace every bracketed placeholder in `privacy.html`, `terms.html` and `shipping-returns.html` with the legal business details and policies.
- Confirm all product names, product photography, size availability and GBP prices. Catalogue values are illustrative placeholders, not an inventory feed or live offers.
- Confirm image rights and any attribution requirements. The included photos are the four files supplied with the project; their original filenames identify the user-provided source labels.
- Connect a real fulfilment/inventory system and a payment provider before accepting orders. The sample checkout validates fields and calculates an example total, then shows a simulated confirmation. It does not transmit or save checkout details, create an order, check stock or collect payment.
- The contact form similarly prepares an email in the visitor's email app. For direct form submission, connect a backend or a form service and update the privacy notice.
- Review the privacy, returns and terms pages with a qualified adviser for the actual business and customer territories. The policy text is starter content and does not replace legal advice.

## Included interactions

- Men/Women navigation, mobile menu, collection filters, category chips, search, sorting and reset.
- Product size selection required before adding an item.
- Shopping bag with quantity controls, remove action, GBP subtotal, sample delivery calculation and persistent browser storage. The checkout form validates fields and shows a demo confirmation without transmitting customer details.
- Contact form validation, required privacy acknowledgement and email enquiry draft.
- Cookie/local-storage notice with a remembered dismissal; no analytics or advertising scripts are included.
- Responsive product grid, navigation, hero, contact section and footer links.

## Project files

- `index.html` — storefront
- `styles.css` — responsive design system and layout
- `app.js` — catalogue and client-side interactions
- `config.js` — contact email and basic site configuration
- `privacy.html`, `terms.html`, `shipping-returns.html` — editable starter policy pages
- `assets/` — the original supplied VELORA logo used unchanged in the site header, footer and favicon, plus local photos
