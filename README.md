# AppFolio Listifier Pro — Documentation

**AppFolio Listifier Pro** is a WordPress plugin that displays your **AppFolio** property listings on your own website with a modern grid, filters, detail pages, optional slider, Google Maps, and WhatsApp contact buttons. Listings are loaded from your public AppFolio portal URL—no AppFolio login credentials are stored in WordPress.

**Current Version:** 1.0.11

**Purchase Pro:** [AppFolio Listifier Pro](https://products.asiandevs.com/appfolio-listifier/)

---

## Table of contents

1. [Features](#features)
2. [Free vs Pro](#free-vs-pro)
3. [How it works](#how-it-works)
4. [Purchase a Pro plan](#purchase-a-pro-plan)
5. [Installation](#installation)
6. [Activate your license](#activate-your-license)
7. [Manage your plan and moving sites](#manage-your-plan-and-moving-sites)
8. [Configure the plugin (admin)](#configure-the-plugin-admin)
9. [Use on your website](#use-on-your-website)
10. [WhatsApp integration](#whatsapp-integration)
11. [Google Maps](#google-maps)
12. [SEO and listings](#seo-and-listings)
13. [Security](#security)
14. [FAQ](#faq)
15. [Troubleshooting](#troubleshooting)
16. [Changelog](#changelog)
17. [Support](#support)

---

## Features

Aligned with the official product page at [products.asiandevs.com/appfolio-listifier](https://products.asiandevs.com/appfolio-listifier/):

| Feature | Description |
|--------|-------------|
| **Modern UI** | Responsive card layout, listing detail view, image gallery with thumbnails |
| **Homepage slider** | Carousel shortcode for featured properties *(Pro)* |
| **Advanced filters** | Min/max rent, bedrooms, bathrooms, pet policy |
| **SEO-friendly** | Listings live on your domain with your theme and URLs visitors can share |
| **WhatsApp** | One-click inquiry on listing detail pages with a pre-filled message |
| **Google Maps** | Interactive map on detail pages when API key is configured *(Pro)* |
| **Iframe fallback** | Embed AppFolio’s official iframe if Modern mode is unavailable |
| **Customization** | Primary/secondary colors, custom CSS, pagination or infinite scroll |
| **Easy embed** | Shortcodes work in pages, posts, and most page builders |

Listings are fetched **when visitors load the page** (live data from your AppFolio URL).

---

## Free vs Pro

| Capability | Free (no license) | Pro (active `AL-…` license) |
|------------|-------------------|-------------------------------|
| Listings shown | Up to **6** | **Unlimited** (settings + shortcode) |
| Modern grid + filters | Yes | Yes |
| Listing detail + gallery | Yes | Yes |
| Slider / carousel `[afsc_slider]` | No | Yes |
| Google Maps on detail pages | No | Yes (with API key) |
| Priority support | — | Yes |
| Plugin updates | Yes | Included with plan |

Until you activate Pro, the plugin shows an upgrade notice on locked features and caps listing count at 6.

---

## How it works

1. **Buy your plan** — Choose a plan on [the product page](https://products.asiandevs.com/appfolio-listifier/), complete checkout, and receive your **`AL-`** license key and plugin download details by email.
2. **Install the plugin** — Upload and activate on WordPress, enter your **AppFolio portal URL**, and adjust settings under **AppFolio** in the admin menu.
3. **Embed on your site** — Copy a shortcode from **AppFolio → Shortcode** (or below) and paste it into any page or post where listings should appear.

---

## Purchase a Pro plan

1. Open [AppFolio Listifier Pro — Choose Your Plan](https://products.asiandevs.com/appfolio-listifier/).
2. Pick the option that fits your business (e.g. trial, annual, or one-time/lifetime access—whatever is currently offered on that page).
3. Complete checkout on [products.asiandevs.com](https://products.asiandevs.com/appfolio-listifier/).
4. Check your email for:
   - License key starting with **`AL-`**
   - Instructions and/or download for the Pro plugin ZIP

**Keep your license key private.** Each key is valid for the number of sites allowed on your plan (commonly **one** production domain).

From WordPress you can also open **AppFolio → Pro → Purchase Pro** (same product URL).

---

## Installation

### Requirements

- WordPress **6.0+**
- PHP **7.4+**
- A **public** AppFolio listings URL (e.g. `https://yourcompany.appfolio.com`)
- HTTPS outbound from your server to `products.asiandevs.com` (license activation)

### Steps

1. **Plugins → Add New → Upload Plugin**
2. Upload **`appfolio-listifier-pro.zip`**
3. Ensure the installed folder is **`appfolio-listifier-pro`** under `wp-content/plugins/`
4. **Activate**
5. Go to **AppFolio** in the admin sidebar

---

## Activate your license

1. Open **AppFolio → Pro**
2. Under **Activate Your License**, paste the key from your purchase email (`AL-…`)
3. Click **Activate License**

On success you will see **License Active** and Pro features unlock. The plugin stores the key locally and registers this site’s hostname with the license server.

### Activation errors

| Message | What to do |
|--------|------------|
| **Not valid for this product** | Use a key from an AppFolio Listifier **Pro** purchase on the product site. Contact support if you bought the correct product. |
| **License key not found** | Check for typos; copy the key again from your purchase email. |
| **Site limit reached** | Deactivate on the old site, or ask support to adjust activations. |
| **Could not reach the license server** | Firewall/SSL/hosting block; ensure `products.asiandevs.com` is reachable. |

Use **Refresh Status** on the Pro tab to re-sync expiry and revocation state.

---

## Manage your plan and moving sites

### Subscriptions and receipts

With an active license, use **AppFolio → Pro → Manage Billing** to update payment details, view invoices, or manage your subscription (when your plan includes one).

### Move to another domain

1. On the **old** site: **AppFolio → Pro → Deactivate License**
2. On the **new** site: install the plugin and **Activate** with the same `AL-…` key

If you cannot access the old site, email support to clear activations for your license.

---

## Configure the plugin (admin)

All settings are under **AppFolio**. Click **Save Settings** at the bottom after changing options (the **Pro** tab uses separate forms for license actions).

### Settings tab

| Option | Purpose |
|--------|---------|
| **AppFolio URL** | Required. Your public listings portal, e.g. `https://yourcompany.appfolio.com` |
| **Display mode** | **Modern** (recommended) or **Iframe** (AppFolio embed fallback) |
| **Listings limit** | Max listings globally; `0` or empty = all *(Pro only for unlimited)* |
| **View type** | **Infinite scroll** or **Pagination** |
| **Items per page** | Batch size per page/scroll load (6–36) |
| **Loader type** | Skeleton or circular spinner while listings load |

### Customize tab

| Option | Purpose |
|--------|---------|
| **Show filters** | Filter bar above the grid |
| **Visible filters** | Toggle min rent, max rent, beds, baths, pets |
| **Show map** | Map on listing detail pages *(requires Map tab API key + Pro)* |
| **Primary / secondary colors** | Brand colors for buttons and accents |
| **Custom CSS** | Scoped styles (selectors use `.afsc-` prefix) |

### Button tab

| Option | Purpose |
|--------|---------|
| **Button type** | **Custom** (your URL + label) or **WhatsApp** |
| **Custom button** | Link and text for “Contact” on detail pages |
| **WhatsApp number** | E.g. `+1234567890` with country code — see [WhatsApp integration](#whatsapp-integration) |

### Slider tab *(Pro)*

Default options for `[afsc_slider]`: title, subtitle, items visible, arrows, dots, autoplay. Slider requires **Modern** display mode (not iframe).

### Map tab *(Pro)*

Add a **Google Maps JavaScript API** key, then enable **Show map** on the Customize tab. Map appears on **listing detail** views.

### Shortcode tab

Reference for `[afsc_listings]` and `[afsc_slider]` attributes (click shortcodes in admin to copy).

### About tab

Plugin version