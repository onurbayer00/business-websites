# Business websites

Two websites I designed and built for car service companies in İzmir, Turkey. Both are in Turkish.

| Site | Company | Status |
|---|---|---|
| [Merkez Servis](https://www.merkezservis.com.tr) | Authorised Fiat service | Online since December 2026 |
| Eren Otomotiv | Tyre, battery and wheel dealer | Built, not online yet |

## Merkez Servis

**[merkezservis.com.tr](https://www.merkezservis.com.tr)**

![Home page with a Fiat model picker](docs/merkez-home.png)

- **Maintenance plan.** Visitors choose their model, engine and mileage and see which parts are changed at that service. The data is generated from the workshop's own maintenance plan, and the choice is kept in the address, so a result can be shared as a link.
- **Online booking.** A one-page form sends the request to the workshop's management software, where staff confirm it. If sending fails, the visitor gets a phone number and a prepared WhatsApp message instead.
- **Campaigns.** Staff publish campaigns from the same software. The site shows only those that are published and still valid.

| Maintenance plan | Booking |
|---|---|
| ![Choice of model on the maintenance page](docs/merkez-maintenance.png) | ![Booking form](docs/merkez-booking.png) |

## Eren Otomotiv

The company's address still shows its previous website, which I did not build. The pictures below are from the new one.

![Tyre page](docs/eren-tyres.png)

- **Tyre size finder.** Visitors pick width, ratio and rim size, and ask for a price with the size already filled in.
- **Tyre age calculator.** It turns the last four digits of the DOT code into the production month and the age of the tyre.
- **Quote and appointment forms** on every page.

![Tyre age calculator](docs/eren-tyre-age.png)

## On a phone

<p>
  <img src="docs/merkez-mobile.png" width="260" alt="Merkez Servis home page on a phone">
  <img src="docs/eren-mobile.png" width="260" alt="Eren Otomotiv tyre page on a phone">
</p>

## How they are built

React 19, Vite and Tailwind CSS 4. Each site is a set of static pages, so it runs on ordinary web hosting. Fonts are served from the site itself, there are no tracking scripts, and animations stop when the visitor's system asks for reduced motion.

## About this repository

The source code belongs to the projects of the two companies and is not public. Brand names and logos in the pictures belong to their owners.
