# AppFolio Listifier Pro — Documentation

**AppFolio Listifier Pro** is a WordPress plugin that displays your **AppFolio** property listings on your own website with a modern grid, filters, detail pages, optional slider, Google Maps, and WhatsApp contact buttons. Listings are loaded from your public AppFolio portal URL—no AppFolio login credentials are stored in WordPress.

**Current Version:** 1.1.13

**Purchase Pro:** AppFolio Listifier Pro

---

## Table of contents

1. Features
2. Free vs Pro
3. How it works
4. Purchase a Pro plan
5. Installation
6. Activate your license
7. Manage your plan and moving sites
8. Configure the plugin (admin)
9. Use on your website
10. WhatsApp integration
11. Google Maps
12. SEO and listings
13. Security
14. FAQ
15. Troubleshooting
16. LiteSpeed Cache compatibility
17. Changelog
18. Support

---

## Features

Aligned with the official product page at products.asiandevs.com/appfolio-listifier:

| **Feature**          | **Description**                                                            |
| -------------------- | -------------------------------------------------------------------------- |
| **Modern UI**        | Responsive card layout, listing detail view, image gallery with thumbnails |
| **Homepage slider**  | Carousel shortcode for featured properties *(Pro)*                         |
| **Advanced filters** | Min/max rent, bedrooms, bathrooms, pet policy                              |
| **SEO-friendly**     | Listings live on your domain with your theme and URLs visitors can share   |
| **WhatsApp**         | One-click inquiry on listing detail pages with a pre-filled message        |
| **Google Maps**      | Interactive map on detail pages when API key is configured *(Pro)*         |
| **Iframe fallback**  | Embed AppFolio’s official iframe if Modern mode is unavailable             |
| **Customization**    | Primary/secondary colors, custom CSS, pagination or infinite scroll        |
| **Easy embed**       | Shortcodes work in pages, posts, and most page builders                    |

Listings are fetched **when visitors load the page** (live data from your AppFolio URL).

---

## Free vs Pro

| **Capability**                    | **Free (no license)** | **Pro (active `AL-…` license)**      |
| --------------------------------- | --------------------- | ------------------------------------ |
| Listings shown                    | Up to **6**           | **Unlimited** (settings + shortcode) |
| Modern grid + filters             | Yes                   | Yes                                  |
| Listing detail + gallery          | Yes                   | Yes                                  |
| Slider / carousel `[afsc_slider]` | No                    | Yes                                  |
| Google Maps on detail pages       | No                    | Yes (with API key)                   |
| Priority support                  | —                     | Yes                                  |
| Plugin updates                    | Yes                   | Included with plan                   |

Until you activate Pro, the plugin shows an upgrade notice on locked features and caps listing count at 6.

---

## How it works

1. **Buy your plan** — Choose a plan on the product page, complete checkout, and receive your **`AL-`** license key and plugin download details by email.
2. **Install the plugin** — Upload and activate on WordPress, enter your **AppFolio portal URL**, and adjust settings under **AppFolio** in the admin menu.
3. **Embed on your site** — Copy a shortcode from **AppFolio → Shortcode** (or below) and paste it into any page or post where listings should appear.

---

## Purchase a Pro plan

1. Open AppFolio Listifier Pro — Choose Your Plan.
2. Pick the option that fits your business (e.g. trial, annual, or one-time/lifetime access—whatever is currently offered on that page).
3. Complete checkout on products.asiandevs.com.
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

| **Message**                            | **What to do**                                                                                                                |
| -------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| **Not valid for this product**         | Use a key from an AppFolio Listifier **Pro** purchase on the product site. Contact support if you bought the correct product. |
| **License key not found**              | Check for typos; copy the key again from your purchase email.                                                                 |
| **Site limit reached**                 | Deactivate on the old site, or ask support to adjust activations.                                                             |
| **Could not reach the license server** | Firewall/SSL/hosting block; ensure `products.asiandevs.com` is reachable.                                                     |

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

| **Option**         | **Purpose**                                                                    |
| ------------------ | ------------------------------------------------------------------------------ |
| **AppFolio URL**   | Required. Your public listings portal, e.g. `https://yourcompany.appfolio.com` |
| **Display mode**   | **Modern** (recommended) or **Iframe** (AppFolio embed fallback)               |
| **Listings limit** | Max listings globally; `0` or empty = all *(Pro only for unlimited)*           |
| **View type**      | **Infinite scroll** or **Pagination**                                          |
| **Items per page** | Batch size per page/scroll load (6–36)                                         |
| **Loader type**    | Skeleton or circular spinner while listings load                               |

### Customize tab

| **Option**                     | **Purpose**                                                    |
| ------------------------------ | -------------------------------------------------------------- |
| **Show filters**               | Filter bar above the grid                                      |
| **Visible filters**            | Toggle min rent, max rent, beds, baths, pets                   |
| **Show map**                   | Map on listing detail pages *(requires Map tab API key + Pro)* |
| **Primary / secondary colors** | Brand colors for buttons and accents                           |
| **Custom CSS**                 | Scoped styles (selectors use `.afsc-` prefix)                  |

### Button tab

| **Option**          | **Purpose**                                                     |
| ------------------- | --------------------------------------------------------------- |
| **Button type**     | **Custom** (your URL + label) or **WhatsApp**                   |
| **Custom button**   | Link and text for “Contact” on detail pages                     |
| **WhatsApp number** | E.g. `+1234567890` with country code — see WhatsApp integration |

### Slider tab *(Pro)*

Default options for `[afsc_slider]`: title, subtitle, items visible, arrows, dots, autoplay. Slider requires **Modern** display mode (not iframe).

### Map tab *(Pro)*

Add a **Google Maps JavaScript API** key, then enable **Show map** on the Customize tab. Map appears on **listing detail** views.

### Shortcode tab

Reference for `[afsc_listings]` and `[afsc_slider]` attributes (click shortcodes in admin to copy).

### About tab

Plugin version, feature list, and support links.

### Pro tab

License activation, purchase link, billing, refresh/deactivate.

---

## Use on your website

### Step 1 — Create a listings page

Example structure:

- **Home** — `[afsc_slider]` for featured rentals *(Pro)*
- **Rentals / Properties** — `[afsc_listings]` full catalog
- Optional: separate landing pages with different `limit` or `columns`

### Step 2 — Add shortcodes

**Block editor (Gutenberg):** Add a **Shortcode** block and paste the code.

**Classic editor:** Paste directly into the page content.

**Page builders:** Use a shortcode widget/module (Elementor, Divi, etc.). Multiple shortcodes on one page are supported.

### Listings grid — `[afsc_listings]`

Basic:

text

```
[afsc_listings]

```

Examples:

text

```
[afsc_listings limit="12" columns="3" show_filters="true"]
[afsc_listings columns="2" show_filters="false"]
[afsc_listings mode="iframe"]

```

| **Attribute**  | **Description**                                  | **Default**                          |
| -------------- | ------------------------------------------------ | ------------------------------------ |
| `limit`        | Number of listings; `0` = all *(free caps at 6)* | From **Settings**                    |
| `columns`      | `1`–`4`                                          | `3`                                  |
| `show_filters` | `true` / `false`                                 | `true` (also respects Customize tab) |
| `mode`         | `modern` or `iframe`                             | From **Settings**                    |

### Slider / carousel — `[afsc_slider]` *(Pro)*

Basic:

text

```
[afsc_slider]

```

Examples:

text

```
[afsc_slider title="Featured Properties" subtitle="Browse our latest rentals"]
[afsc_slider items="4" arrows="true" dots="true" autoplay="false" limit="10"]

```

| **Attribute** | **Description**                                 | **Default**    |
| ------------- | ----------------------------------------------- | -------------- |
| `title`       | Heading                                         | Slider tab     |
| `subtitle`    | Subheading                                      | Slider tab     |
| `limit`       | Max listings in carousel; `0` = all             | Settings limit |
| `items`       | Visible slides at once (`1`–`6`)                | Slider tab     |
| `arrows`      | Navigation arrows                               | Slider tab     |
| `dots`        | Pagination dots                                 | Slider tab     |
| `autoplay`    | Auto-advance                                    | Slider tab     |
| `mode`        | Usually `modern`; iframe shows a notice + embed | Settings       |

### Visitor experience

1. Page loads → plugin fetches listings from your AppFolio URL.
2. Visitors filter the grid or open a listing for photos, details, and map/WhatsApp.
3. URLs and content stay on **your** WordPress site (better for branding and SEO than sending users only to AppFolio).

---

## WhatsApp integration

1. **AppFolio → Button**
2. Choose **WhatsApp Button**
3. Enter **WhatsApp Number** with country code (e.g. `+14155551234`)
4. **Save Settings**

On each listing detail page, visitors see a WhatsApp button. The message is pre-filled with property name, rent, and link. Works on mobile and desktop (opens WhatsApp Web or the app).

No WhatsApp API key is required—only your business number.

---

## Google Maps

*(Pro + Google Cloud setup)*

1. Create a [Google Maps Platform](https://developers.google.com/maps) project and enable **Maps JavaScript API**
2. Create an API key (restrict by HTTP referrer to your domain for production)
3. **AppFolio → Map** — paste the API key
4. **AppFolio → Customize** — enable **Show map**
5. **Save Settings**

The map shows on **individual listing** detail views when a location is available in the listing data.

---

## SEO and listings

- Publish listings on **your domain** with your theme, menus, and analytics.
- Use clear page titles and meta descriptions in WordPress (Yoast, Rank Math, etc.) on your rentals page.
- Shareable listing detail views help visitors and search engines find individual properties.
- For broader SEO audits and strategy, see resources linked from the product site.

---

## Security

- The plugin connects to your **public AppFolio portal URL** to read listing data. It does **not** require AppFolio account passwords.
- License keys are validated over HTTPS; do not share `AL-` keys publicly.

---

## FAQ

**What is AppFolio Listifier?**\
A WordPress plugin that embeds AppFolio listings on your site with modern layouts and optional Pro features.

**Do I need AppFolio login credentials?**\
No. Only your public portal URL (e.g. `https://yourcompany.appfolio.com`).

**What URL format should I use?**\
The same URL you use for public rental listings on AppFolio.

**Can I use Google Maps?**\
Yes on **Pro**, after you add a Google Maps API key in **AppFolio → Map**.

**Does WhatsApp work on every listing?**\
The button appears on listing **detail** views when WhatsApp mode is enabled and a number is saved.

**How do I display listings?**\
Configure the plugin, then add `[afsc_listings]` or `[afsc_slider]` to a page.

**What if Modern mode breaks?**\
Switch **Display mode** to **Iframe** in Settings, or use `[afsc_listings mode="iframe"]`.

**Does this work with all AppFolio accounts?**\
It requires a publicly accessible AppFolio listings page.

---

## Troubleshooting

| **Issue**                        | **Check**                                                        |
| -------------------------------- | ---------------------------------------------------------------- |
| “AppFolio URL is not configured” | **Settings → AppFolio URL**                                      |
| Only 6 listings                  | Activate **Pro** or raise limit after activation                 |
| Slider shows upgrade box         | Activate Pro; use **Modern** mode                                |
| Map disabled                     | Pro license + API key on **Map** tab + **Show map** on Customize |
| Empty or broken grid             | URL correct and publicly reachable; try iframe mode              |
| Listing **Details** won’t open; console: `Cannot read properties of undefined (reading 'ajax')` | Not a LiteSpeed issue — fixed in **1.1.13** (see Changelog). Update the plugin, redeploy `js/main.js` if you patch files manually, then **purge LiteSpeed Cache** so an old combined/minified `main.js` is not served. Keep `wp-admin/admin-ajax.php` excluded (see LiteSpeed section). If it still fails, use the browser **Network** tab on the detail request and contact support with that info. |
| License errors                   | See Activate your license                                        |

When contacting support, include site URL, plan type, and a screenshot of **AppFolio → Pro** (mask most of the license key if you prefer).

**Current plugin version: 1.1.13**

---

## LiteSpeed Cache compatibility

If you are using **LiteSpeed Cache**, we recommend configuring cache exclusions to help prevent caching conflicts with dynamically loaded listings and AJAX requests.

Navigate to:

**LiteSpeed Cache → Cache → Excludes**

(Menu wording may vary depending on your LiteSpeed Cache version.)

Add the following exclusions where supported:

| **Setting**                         | **Value**                                |
| ----------------------------------- | ---------------------------------------- |
| Do Not Cache URIs                   | `wp-admin/admin-ajax.php`                |
| Do Not Cache Query Strings          | `action` (if supported by your settings) |
| Additional URI Exclusion (Optional) | `/listings/`                             |

### Additional recommendations

- Exclude the page containing the `[afsc_listings]` shortcode if you experience loading or filtering issues.
- Replace `/listings/` with your actual listings page URI.
- If your LiteSpeed Cache version supports query-string exclusions, consider excluding the `action` parameter.
- Save your settings and purge the LiteSpeed Cache after making changes.
- After any plugin update that changes JavaScript (e.g. **1.1.13** `js/main.js`), **purge LiteSpeed Cache** again. Otherwise LiteSpeed may keep serving an old combined or minified `main.js` and listing **Details** can stay broken even though the fix is installed.

**Note:** These are recommended troubleshooting settings, not mandatory settings for every installation. With **1.1.13** or newer, listing details should work with caching enabled as long as `admin-ajax.php` stays excluded as above. Verify that listings, filters, and AJAX loading work correctly after changing cache settings.

---

## Changelog

### Version 1.1.13 — January 1, 2027

- **Fixed listing details (jQuery):** Opening **Details** could fail with a console error like `Cannot read properties of undefined (reading 'ajax')`. That came from the **1.1.12** front-end change, not from LiteSpeed Cache. WordPress loads jQuery in **noConflict** mode, so `$` is not global. `listings.js` receives `$` inside `jQuery(document).ready(function($) { … })`, but `main.js` runs as a plain IIFE and was calling `$.ajax`, so `$` was undefined. **`afscLoadListingDetail`** now uses **`global.jQuery`** (with a guard if jQuery is missing) before any AJAX calls.
- **Deploy note:** Install plugin **1.1.13** (or redeploy `js/main.js` from that release), then purge LiteSpeed Cache so visitors do not get an outdated combined/minified `main.js`.

### Version 1.1.12 — January 1, 2027

- **Improved loading:** Improved loading performance for a smoother and more reliable listing experience.
- **Front-end updates:** Refinements to listing UI scripts (superseded by **1.1.13** for the jQuery/details fix above).

### Version 1.0.11 — December 31, 2026

- **Improved SEO standards:** Enhanced SEO-related standards and listing structure.
- **Improved UI/UX:** Improved the user interface and overall user experience for smoother navigation and better usability.
- **Optimized data loading:** Improved data-loading performance for a smoother and more efficient listing experience.
- **General improvements:** Additional refinements, optimizations, and stability improvements.

---

## Support

| **Channel**       | **Link**                                                       |
| ----------------- | -------------------------------------------------------------- |
| Product & pricing | products.asiandevs.com/appfolio-listifier                      |
| Email             | contact\@asiandevs.com (or the address in your purchase email) |

---

© AppFolio Listifier Pro — Support