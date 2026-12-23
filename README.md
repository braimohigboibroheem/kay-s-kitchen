# Kay's Kitchen

A responsive, interactive website for Kay's Kitchen, a Lagos-based homemade Nigerian food business.

## Features

- Weekly menu with the current special selected using the Africa/Lagos timezone.
- Meal browsing, search and category filters.
- Customisable sides, proteins, quantity, preferred date and special notes.
- Browser-persistent order basket and structured WhatsApp order requests.
- Special order enquiries, original brand artwork and contact links.

## Run locally

This is a static HTML, CSS and vanilla JavaScript project. No dependencies, build command, API key or environment variable is required.

```sh
python3 -m http.server 8000
```

Open http://localhost:8000.

## Deploy

Deploy the repository root as a static site. The entry point is `index.html`; retain `style.css`, `app.js` and the `assets/` directory together. Use a static hosting provider of your choice. On a provider requiring a framework selection, choose Other or Static HTML and leave the build command empty.

## Business configuration

The weekly menu and WhatsApp request templates are defined in `app.js`; the business contact links, landing page content and gallery are in `index.html`. The visual system is defined in `style.css`.

Meal prices, delivery coverage, business hours and payment methods are not yet configured. The website submits order enquiries, not confirmed payments or bookings. The basket is stored locally in the customer's browser. A centralised admin dashboard and online payment integration are future enhancements.

## Brand assets

The `assets/` directory contains the five supplied Kay's Kitchen brand designs. Some photography is presented as crops of those original designs.

