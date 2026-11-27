# Eseller Frontend Applications

Enterprise Multi-Vendor E-Commerce Platform Client Applications built with Angular 22, TypeScript, Tailwind CSS, and Signals.

## Overview

Eseller Frontend is an Angular multi-project workspace housing the user-facing web applications that interface with the Eseller Backend API. The architecture provides tailored portals for shoppers, merchants, operations partners, affiliates, and platform administrators.

## Project Structure

The workspace contains four distinct client applications configured under the `projects/` directory:

1. **eseller-customer** (`projects/eseller-customer`)
   - Public customer marketplace storefront (`esellerglobal.com`).
   - Catalog browsing, multi-category search, product details, customer reviews.
   - Shopping cart, multi-vendor checkout flow, order status tracking.
   - Customer account dashboard, saved delivery addresses, wishlist, and profile management.
   - Real-time customer support chat and order update notifications.

2. **eseller-seller** (`projects/eseller-seller`)
   - Merchant control center (`seller.esellerglobal.com`).
   - Product catalog management, variants, inventory counts, pricing.
   - Order fulfillment workflow: accept, pack, mark shipped, upload tracking details.
   - Financial ledger: sales revenue, platform fees, wallet balance, withdrawal requests.
   - Store settings, merchant profile, working hours, and shop banners.

3. **eseller-admin** (`projects/eseller-admin`)
   - Platform administration and partner portal (`admin.esellerglobal.com`).
   - Dual interface serving Super Administrators and Operations / Channel Partners.
   - Partner view: Scoped visibility strictly limited to partner-referred shops and referral orders.
   - SuperAdmin view: Global platform metrics, user management, shop approvals, categories, financial controls.

4. **eseller-affiliate** (`projects/eseller-affiliate`)
   - Marketing affiliate portal (`affiliate.esellerglobal.com`).
   - Campaign generation, custom tracking links, conversion analytics.
   - Commission rates, referral rewards, and payout history.

## Tech Stack

- Framework: Angular 22 (Standalone Components Architecture)
- Language: TypeScript 5.x
- Styling: Tailwind CSS 4.x
- Reactive State: Angular Signals and RxJS 7.x
- Real-Time Communication: Microsoft SignalR Client
- Slider and Carousels: Swiper
- Loading and Progress: ngx-loading-bar
- Build System: Angular CLI / Angular Build (Vite/esbuild backend)
- Hosting and CDN: Cloudflare Pages

## Getting Started

### Prerequisites

- Node.js version 22.0.0 or higher
- npm version 10.9.0 or higher
- Git

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/shahid08569/EsellerFrontend.git
   cd EsellerFrontend
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

### Development Servers

Run any of the applications independently on local development servers:

- Customer Marketplace:
  ```bash
  npm run start:customer
  ```
  Runs on `http://localhost:4200` by default.

- Seller Center:
  ```bash
  npm run start:seller
  ```
  Runs on `http://localhost:4201` by default.

- Admin and Partner Portal:
  ```bash
  npm run start:admin
  ```
  Runs on `http://localhost:4202` by default.

- Affiliate Portal:
  ```bash
  npm run start:affiliate
  ```
  Runs on `http://localhost:4203` by default.

### Building for Production

Compile production bundles for individual applications:

- Build Customer Marketplace:
  ```bash
  npm run build:customer
  ```

- Build Seller Center:
  ```bash
  npm run build:seller
  ```

- Build Admin and Partner Portal:
  ```bash
  npm run build:admin
  ```

- Build Affiliate Portal:
  ```bash
  npm run build:affiliate
  ```

- Build All Applications:
  ```bash
  npm run build:all
  ```

Output artifacts are generated in the `dist/` directory.

### Cloudflare Pages Deployment Builds

Specialized build scripts for Cloudflare Pages continuous integration:

- `npm run build:customer:cf`
- `npm run build:seller:cf`
- `npm run build:admin:cf`
- `npm run build:affiliate:cf`

## Shared Features and Modules

- Global Country and State dataset: Comprehensive support for 250 countries and 5,200+ first-level administrative divisions (states, provinces, territories, governorates, regions).
- Searchable dropdown components with keyboard navigation and instant autocomplete filtering.
- Auth interceptors and secure token management.
- Standardized UI error handling and toast notifications.

## License

Proprietary. All rights reserved.
