# How Shopify Theme Detection Works (Technical Guide)

[← Back to Main Overview](../README.md) | 🚀 **[Launch Free Shopify Theme Detector →](https://storegains.com/merchant-tool/shopify-theme-detector/)**

When you visit a store built on Shopify, the storefront renders HTML using Shopify's Liquid templating engine (unless it is a fully headless build). During rendering, Shopify exposes public JavaScript configuration objects in the page document so themes, checkout scripts, and installed apps can function properly.

This guide explains what those public storefront signals mean—and how the **[StoreGains Shopify Theme Detector](https://storegains.com/merchant-tool/shopify-theme-detector/)** translates them into instant, human-readable insights without requiring manual code inspection.

---

## 1. Real Theme Name vs. Renamed Theme Title

One of the biggest points of confusion when inspecting a store manually (`Ctrl+U` / `View Page Source`) is seeing a custom label like `"Summer Sale v4 - Production"` instead of an actual theme name.

Inside a standard Shopify Liquid storefront, the public `Shopify.theme` object typically includes multiple properties:

| Property | Example Value | What It Actually Means |
| :--- | :--- | :--- |
| `name` | `"Gymshark - Holiday Live"` | **Custom Renamed Title:** The editable label chosen by the merchant or agency inside the Shopify Admin. |
| `schema_name` | `"Impulse"` or `"Dawn"` | **Real Theme Name:** The true underlying theme architecture defined in the theme's `settings_schema.json`. |
| `schema_version` | `"15.2.0"` | **Theme Version:** The exact release version of the base theme schema. |
| `theme_store_id` | `887` or `null` | **Theme Store ID:** A unique numeric ID assigned **only** to themes listed in the official Shopify Theme Store. |
| `role` | `"main"` / `"unpublished"` | **Theme Role:** Indicates whether the detected theme is the live published theme (`main`) or a preview build. |

### Why Manual Inspection Often Misleads
Many basic browser extensions only read `Shopify.theme.name`. If a brand renames *Dawn* to *"BrandName Custom 2.0"*, basic tools report it as a custom theme.

The **[StoreGains Shopify Theme Detector](https://storegains.com/merchant-tool/shopify-theme-detector/)** cross-checks `schema_name`, `name`, and `theme_store_id` simultaneously—displaying **both** the **Real Theme Name** and what it was **Renamed To**.

---

## 2. Official Shopify Themes vs. Custom / 3rd-Party Themes

How can you tell whether a brand bought a template from `themes.shopify.com` or commissioned a bespoke theme?

* **Official Shopify Theme (`theme_store_id` Present):** Every theme distributed through the official Shopify Theme Store—whether free (like *Dawn*, *Refresh*, *Sense*, *Horizon*) or paid (like *Impulse*, *Prestige*, *Impact*, *Warehouse*)—carries a registered numeric `theme_store_id`.
* **Custom or 3rd-Party Theme (`theme_store_id` is `null`):** Themes purchased from external marketplaces, built from scratch by an in-house engineering team, or heavily decoupled from Theme Store schemas have a `null` store ID.

Our detector automatically evaluates this identifier and displays a semantic **`Official Shopify Theme`** or **`Custom / 3rd Party Theme`** badge on the Spotlight Hero Card.

---

## 3. Finding a Store's Hidden `.myshopify.com` Domain & `Shop ID`

Every Shopify store has two permanent backend identifiers that remain constant even if the brand changes its primary custom domain (`brand.com`):

1. **Myshopify Domain (`Shopify.shop`):** The permanent internal store handle (e.g., `brand-store.myshopify.com`). Useful for agency audits, app compatibility checks, and verifying multi-region storefronts.
2. **Numeric Shop ID (`shopId` / `x-shopid`):** Shopify's unique database identifier for that specific storefront. Developers and e-commerce analysts frequently need this ID when configuring API integrations, pixel debugging, or auditing Shopify Plus expansion stores.

Instead of hunting through minified JavaScript blocks or HTTP response headers, you can paste any store URL—even a deep `/products/` or `/collections/` link—into the **[StoreGains Shopify Theme Detector](https://storegains.com/merchant-tool/shopify-theme-detector/)** and copy both values in a single click.

---

## 4. Currency, Country Target & Multi-Market Storefronts

Large Direct-to-Consumer (DTC) brands often operate multiple regional Shopify stores (for example, separate US, UK, EU, and AU expansion stores on Shopify Plus) or use **Shopify Markets** to localize currencies.

By inspecting `Shopify.currency` and `Shopify.country`, our detector reveals:
* **Primary Active Currency** (e.g., `USD`, `GBP`, `EUR`, `AUD`)
* **Country Target** (e.g., `US`, `GB`, `CA`)

---

## 5. Edge Cases: Headless Storefronts (Hydrogen, Next.js, Nuxt)

A small percentage of enterprise Shopify brands run **headless commerce** architectures—using Shopify strictly as a backend checkout/inventory engine while building the frontend in React (Shopify Hydrogen, Next.js) or Vue.

* Headless storefronts do **not** use Liquid themes, so `Shopify.theme` does not exist in their HTML.
* If a store still serves assets from Shopify's CDN (`/cdn/shop/` or `cdn.shopify.com`) or exposes Shopify headers, our tool identifies it as a Shopify-powered store running a **Custom / Unknown** frontend build.

---

## Test It Live on Any Store

Ready to inspect a storefront without digging through minified HTML?

👉 **[Analyze Any Shopify Store for Free →](https://storegains.com/merchant-tool/shopify-theme-detector/)**
