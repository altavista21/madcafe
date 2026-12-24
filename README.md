# MadCafe

**Fresh bakes. Good days.**

MadCafe is a responsive cafe and bakery landing page concept for a neighborhood cafe in SCBD, South Jakarta. It introduces the cafe, showcases its bakery and beverage menu, explains available ordering and payment options, and helps visitors find the store.

The website is designed around a warm butter-yellow and deep coffee-brown visual identity. Its content and interface are written primarily in Indonesian for local customers.

> **Project status:** This repository contains the website source code. Menu items and prices are initial sample content, delivery-platform links have not yet been connected to official MadCafe store pages, and the address/map pin should be confirmed before the site is used as a live business listing.

## What visitors can do

- Discover MadCafe through a welcoming hero section and cafe introduction.
- Browse bakery, cake, coffee, and tea selections.
- Filter menu items by category without reloading the page.
- View sample prices, including bread starting at **IDR 10,000**.
- Learn about dine-in and takeaway service.
- See the available payment methods: cash and QRIS.
- Find the stated cafe address and open directions in Google Maps.
- View the cafe's ordering options: GrabFood, GoFood, and ShopeeFood.

## Features

- **Responsive layout:** designed for mobile phones, tablets, and desktop screens.
- **Interactive menu filters:** switch between All, Bread, Cakes, Coffee, and Tea.
- **Mobile navigation:** collapsible navigation for smaller screens.
- **Cafe-focused visual design:** butter-yellow backgrounds, coffee-brown typography, and warm editorial-style headings.
- **Food and cafe photography:** currently uses external Unsplash stock photographs. These are illustrative images, not verified photographs of the actual MadCafe premises or products.
- **Location section:** includes an embedded Google Maps search and a directions link.
- **Lightweight frontend:** no application backend or database is required for the current landing page.

## Technology stack

| Technology | Purpose |
| --- | --- |
| [Svelte 5](https://svelte.dev/) | UI components and interactive state |
| HTML5 | Page structure and semantic content |
| [Tailwind CSS 4](https://tailwindcss.com/) | Utility-first styling and responsive layouts |
| [Vite](https://vite.dev/) | Development server and production build |
| JavaScript (ES modules) | Frontend behavior |
| [Unsplash](https://unsplash.com/) | Illustrative stock photography |
| Google Fonts | Playfair Display and DM Sans typography |
| Google Maps | Location map and directions |

## Project structure

```text
madcafe/
├── .github/
│   └── workflows/       # No GitHub Pages deployment workflow is used
├── src/
│   ├── App.svelte       # Main landing page and interactive menu
│   ├── app.css          # Tailwind import, theme tokens, and base styles
│   └── main.js          # Svelte application entry point
├── index.html           # HTML document and metadata
├── package.json         # Dependencies and npm scripts
├── vite.config.js       # Vite, Svelte, Tailwind, and deployment base path
└── README.md
```

## Getting started

### Requirements

- Node.js 20 or later
- npm (included with Node.js)

### Install dependencies

Clone the repository and enter the project directory:

```bash
git clone https://github.com/altavista21/madcafe.git
cd madcafe
npm install
```

### Start the development server

```bash
npm run dev
```

Vite will print a local development URL in the terminal. Open that URL in your browser.

### Create a production build

```bash
npm run build
```

The optimized production files are generated in the `dist/` directory.

### Preview the production build locally

```bash
npm run preview
```

## Deployment with Vercel

Vercel is the intended hosting platform for this project. GitHub is used as the source-code repository; GitHub Pages is not the deployment target.

1. Make sure the Vercel GitHub integration has permission to access `altavista21/madcafe`.
2. In Vercel, import the `altavista21/madcafe` repository as a new project.
3. Let Vercel detect the Vite framework, or use the settings below.
4. Deploy the project.

Recommended Vercel build settings:

| Setting | Value |
| --- | --- |
| Framework preset | Vite |
| Install command | `npm install` |
| Build command | `npm run build` |
| Output directory | `dist` |
| Root directory | `./` |

No environment variables are required by the current frontend.

Every deployment should be checked on its generated Vercel URL before connecting a custom domain or sharing it as the official cafe website.

## Cafe information currently shown

| Detail | Current website content |
| --- | --- |
| Business name | MadCafe |
| Business type | Cafe and bakery |
| Address shown | Jl. Jend. Sudirman No. 40, SCBD, South Jakarta, Indonesia |
| Products | Bread, cakes, coffee, and tea |
| Bread starting price | IDR 10,000 |
| Service options | Dine-in and takeaway |
| Payment options | Cash and QRIS |
| Delivery platforms | GrabFood, GoFood, and ShopeeFood |

The menu currently contains illustrative entries and sample prices. They are frontend display content, not a verified or connected point-of-sale menu.

## Before launching publicly

Please review and complete these items with the cafe owner:

- [ ] Confirm the business address, building details, and exact Google Maps pin.
- [ ] Confirm every menu item, description, size, and selling price.
- [ ] Replace illustrative Unsplash images with approved photographs of MadCafe's actual products and premises, if available.
- [ ] Add the official MadCafe store URLs for GrabFood, GoFood, and ShopeeFood.
- [ ] Confirm dine-in, takeaway, cash, and QRIS availability.
- [ ] Review the website on common mobile and desktop screen sizes.
- [ ] Check all navigation, map, and external links.
- [ ] Confirm permission and applicable terms for all photographs, fonts, and third-party assets.
- [ ] Connect a custom domain only after the production deployment has been verified.

## Content and customization

The current menu data, category filters, image references, and map links are defined in `src/App.svelte`.

- Update the `menuItems` array to change product names, categories, descriptions, prices, and image references.
- Update the `filters` array if menu categories change.
- Update the `directions` and `mapEmbed` values when the verified store location is available.
- Replace the delivery-platform information with official store links before presenting those options as actionable ordering links.
- Adjust the color tokens and typography in `src/app.css` to evolve the visual identity.

The main HTML document metadata and font loading are defined in `index.html`. The page title and description are also provided through Svelte's document head.

## Current scope and limitations

This repository currently provides a **frontend marketing website**, not a complete online ordering or restaurant-management system.

It does not currently include:

- Shopping cart, checkout, or online payment processing.
- Live inventory, product availability, or point-of-sale integration.
- Customer accounts, authentication, or an admin dashboard.
- Order tracking or delivery-platform API integration.
- A CMS or database for managing menu content.

Those capabilities would require additional product requirements and backend or third-party service integrations.

## Repository

Source code: [github.com/altavista21/madcafe](https://github.com/altavista21/madcafe)

---

Made for MadCafe. **Fresh bakes. Good days.**